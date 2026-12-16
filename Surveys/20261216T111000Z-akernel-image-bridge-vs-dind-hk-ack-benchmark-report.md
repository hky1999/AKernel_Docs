# Native DinD vs AKernel `akernel-image-bridge` Multi-Container Compose Benchmark Report

**Date**: 2026-12-16  
**Cluster**: HK ACK `ling-akernel-test-1117-hk` (production DaemonSet unmodified)  
**Target Benchmark Node**: `cn-hongkong.192.168.166.202` (`akernel-node-48kml`, `ecs.c9i.8xlarge`, 32 vCPU / 60 GiB RAM, 300 GiB NVMe `/home/akernel`, cgroup v2, Linux `5.10.134-19.8.al8.x86_64`)  
**Isolated Driver Pod**: `default/akernel-paper-bridge-bench` on `cn-hongkong.192.168.206.244` (deleted and verified absent after completion)  
**Runtime Stack**: `sandboxd v0.1.0` (2026-11-25 incremental build), `runsc release-20261012.0-akernel.2-15-g8e3a62430281`, `distill_fs 0.1.4`, `akernel-image-bridge` (`origin/develop@bb98e0e`, `{"discover_schema":2,"docker_images_schema":1}`), `akernel_sdk v0.2.0rc19`

---

## 1. Executive Summary

We evaluate multi-container Docker Compose inside gVisor (`runsc`) sandboxes on a single `ecs.c9i.8xlarge` node across three architectures running the exact same 3-service stack (**PostgreSQL 16 + Redis 7.4 + Nginx 1.27**, 723 MiB total unpacked rootfs):

1. **Arm A-vfs (Baseline: Standard Native DinD)**: Unmodified `docker:28.3.3-dind` inside `runsc` (matching Harbor `AKernelCompose` / `DinDComposeOps`). `overlay2` fails immediately on gVisor's root overlay (`failed to mount overlay: invalid argument`), forcing `--storage-driver=vfs`.
2. **Arm A-ov2-tmpfs (Reviewer Rebuttal Baseline)**: Native DinD with a `tmpfs` mounted on `/var/lib/docker` (`size=1536m`, aligning with OpenSandbox PR `#2719`) so `dockerd --storage-driver=overlay2` succeeds inside `runsc`.
3. **Arm B (`akernel-image-bridge`)**: AKernel `DockerRuntime` (`prepare_compose_images()` + `akernel-image-bridge` `storage-driver: akernel` + host-shared ROFS `/opt/akernel-images/<digest>` + `--pull never`, using `writable_backing="memory"` on the unmodified `checkpoint_mode=incremental` cluster).

### Headline Findings (Same Node, Same 3-Service Stack, Functional Verified)

- **Concurrency Scaling Latency ($N=16$)**:
  - **Arm A-vfs**: **575.89 s** batch wall time (`554.34 s` mean / `566.41 s` P50 / `574.75 s` P95 TTFA).
  - **Arm B (unbaked `docker:28.3.3-dind`, warm node)**: **15.78 s** batch wall time (**36.5× faster**) / **`11.95 s`** mean TTFA (**46.4× faster**). Excluding per-sandbox `apk add` + 24 MiB bridge upload (which disappear with `builder/dind/Dockerfile`), pre-baked Arm B mean TTFA is **`8.11 s`** (**68.4× faster**).
  - **Arm A-ov2-tmpfs** (tested at $N=1, 4, 8$): avoids VFS quadratic disk amplification, yet still suffers $N\times$ network pull & decompression contention — degrading from `16.97 s` ($N=1$) → `41.66 s` ($N=4$) → **`82.60 s`** ($N=8$, **7.7× slower** than Arm B's `10.77 s`).
  - **Arm B Cold-Node First-Pull ($N=1$, untouched sibling stack)**: **`16.77 s`** total (`10.65 s` host OCI pull + mount once, vs `6.80 s` warm) — still **4.1× faster than Arm A-vfs** (`68.39 s` mean) even on a completely cold node.
- **Node-Level Memory & Storage Amplification**:
  - At **$N=16$**, **Arm A-vfs** consumes **31,854.9 MiB (31.11 GiB)** cgroup v2 RAM (`12.64 GiB` anon + `16.94 GiB` file page cache) and **100.62 GiB** of host writable NVMe storage (`6.29 GiB`/sandbox, **8.9×** space amplification over the 723 MiB unpacked images; it crashes with `ENOSPC` at $N=1$ under `storage_mb=4096`).
  - At **$N=8$**, **Arm A-ov2-tmpfs** trades disk for **unreclaimable private RAM**: **7,729.6 MiB** cgroup v2 RAM of which **6,722.9 MiB (`840 MiB`/sandbox)** is pinned `shmem` holding $8\times$ duplicate copies of read-only image layers.
  - At **$N=16$**, **Arm B** consumes only **4,741.1 MiB (4.63 GiB)** cgroup v2 RAM (**6.7× less** than Arm A-vfs; **3.3× less per sandbox** than Arm A-ov2-tmpfs) and **1.87 GiB** of host writable storage (**53.8× less** than Arm A-vfs, `119.8 MiB`/sandbox for Postgres `PGDATA` + Alpine tools + 24 MiB bridge; container overlay upper `/var/lib/akernel-image-snapshots` is only **72 KiB**).
  - **High-Density Extension ($N=24$)**: Arm B runs **24 concurrent 3-service Compose sandboxes (72 live containers)** on the single node in `36.64 s` wall time (`15.65 s` pre-baked mean) using only **7,332.7 MiB (7.16 GiB)** total RAM — less RAM than **8** Arm A-ov2-tmpfs sandboxes or **4** Arm A-vfs sandboxes.
- **Network Traffic, Offline & Credential Boundary**:
  - **Arm A-vfs / Arm A-ov2-tmpfs** pull **~256 MiB per sandbox** ($N\times$ linear scaling: **4,112 MiB** host `eth0` RX at $N=16$).
  - **Arm B** transfers **0 bytes of Docker image layers** over the sandbox network (`9.6 KiB` execd/control delta during `compose up --pull never`; the `43.2 MiB`/sandbox `eth0` RX on warm runs is solely runtime `apk add` + bridge upload from unbaked `docker:28.3.3-dind`).
  - Under strict `NetworkPolicy.block()` (verified outbound HTTPS failure) and with **zero Docker credentials** inside the sandbox (`/root/.docker/config.json` absent), Arm A fails both public pull (timeout/blocked) and private HK ACR pull (`401 denied`), while **Arm B launches the full 3-service Compose stack in `3.15 s` with 100% functional pass** and mounts private HK ACR ROFS via host `sandboxd` credentials without exposing secrets into the sandbox.
- **Live Checkpoint / Restore ($N=1$, Exact JuiceFS Artifact Breakdown)**:
  - All three arms support **live in-place process-tree C/R** (all `dockerd`, `containerd`, `akernel-image-bridge`, `postgres`, `redis`, `nginx` PIDs preserved; pre-checkpoint SQL/Redis/container-upper writes intact; post-restore writes and `docker run` succeed without daemon restart).
  - **Snapshot Latency**: Arm B **`1.27 s`** vs Arm A-ov2-tmpfs `4.50 s` (**3.5× slower**) vs Arm A-vfs `31.37 s` (**24.7× slower**).
  - **Restore Latency**: Arm B **`0.46 s`** vs Arm A-ov2-tmpfs `1.04 s` (**2.2× slower**) vs Arm A-vfs `3.16 s` (**6.8× slower**).
  - **JuiceFS Checkpoint Artifact Sizes (proving zero ROFS seepage in Arm B)**:
    - **Arm A-vfs**: **7,321.97 MiB** logical (`filestores/filestore-0 = 7,168.00 MiB`, `checkpoint.img = 61.59 MiB` due to massive VFS dentry tree, `pages.img = 92.32 MiB`).
    - **Arm A-ov2-tmpfs**: **1,871.37 MiB** logical (**`pages.img = 838.40 MiB`** — **8.8× larger** than Arm B because the entire 753 MiB tmpfs `/var/lib/docker` is serialized into memory pages — plus `1,024.00 MiB` sparse filestore stride and `checkpoint.img = 8.86 MiB`).
    - **Arm B**: **1,123.46 MiB** logical (**`pages.img = 94.82 MiB`**, **`checkpoint.img = 4.59 MiB`**, `filestores/filestore-0 = 1,024.00 MiB` sparse stride containing only `120.1 MiB` actual written RWFS). Non-zero payload is **~219.5 MiB** (**30.0× smaller** than Arm A-vfs, **3.86× smaller** than Arm A-ov2-tmpfs).

---

## 2. Phase 0 Preflight & Cluster Configuration Findings

All preflight diagnostics were executed read-only without modifying any production DaemonSet, Deployment, or ConfigMap:

1. **Runtime Support & `fileBackedTmpfsMounts` Constraint under `checkpoint_mode=incremental`**:
   - Target node `akernel-node-48kml` runs `sandboxd` (2026-11-25 build), `runsc release-20261012.0-akernel.2-15`, and `distill_fs 0.1.4`. Binary inspection and live probes confirmed full support for host-shared ROFS `mounts` (`/opt/akernel-images/<digest>`) and recognition of `fileBackedTmpfsMounts`.
   - **Hard cluster constraint**: `ling-akernel-test-1117-hk` enables `[plugin.runtime.runsc] checkpoint_mode="incremental"`, under which `sandboxd` rejects `fileBackedTmpfsMounts` (`writable_backing="file"`) with:
     ```text
     sandboxd: runtime start (runsc): incremental checkpoint supports a single root filestore
     ```
   - **Approved resolution**: Using `DockerRuntime`'s official built-in `writable_backing="memory"` mounts a sandbox-scoped `tmpfs` at `/var/lib/akernel-image-snapshots` (1 GiB cap) compatible with `checkpoint_mode="incremental"`. Because Postgres `PGDATA` uses a Docker volume under `/var/lib/docker/volumes` (on the root filestore), actual `/var/lib/akernel-image-snapshots` usage in steady state is only **72–76 KiB**, making memory overhead negligible (`+2.5 MiB` `pages.img` vs Arm A-vfs).
2. **Network Mode (`host` vs `bridge`)**:
   - Production `sandboxd/config.toml` omits `extra_args = ["--net-raw=true", "--allow-packet-socket-write=true"]`; consequently `network="bridge"` fails on container veth creation (`failed to advertise addresses: operation not supported`). Both arms therefore use `network="host"` (matching Harbor `AKernelCompose`), where Postgres (`5432`), Redis (`6379`), and Nginx (`80`) bind cleanly without port collision.
3. **Arm A `overlay2` Rejection & 4 GiB `ENOSPC` Evidence**:
   - Native DinD with `--storage-driver=overlay2` on gVisor's root overlay fails immediately:
     ```text
     level=error msg="failed to mount overlay: invalid argument" storage-driver=overlay2
     failed to start daemon: error initializing graphdriver: driver not supported: overlay2
     ```
   - Under `--storage-driver=vfs` with `storage_mb=4096`, even **$N=1$** fails after `46.17 s` during `docker compose pull`:
     ```text
     failed to register layer: no space left on device
     ```
   - Raising the uniform quota to `storage_mb=10240` (10 GiB, matching `overlay_tmpfs_size="10G"`) with `cpu=1500` (1.5 vCPU) and `memory=2048` (2 GiB) allows all arms to run apples-to-apples up to $N=16$.

### Workload Stack & Image Inventory

Fast, rate-limit-free `mirror.gcr.io` digests (verified `73 ms` RTT from HK VPC) were pinned across all arms:

| Stack | Service | Digest-Pinned Image | Unpacked ROFS Size |
|---|---|---|---:|
| Outer DinD | sandbox rootfs | `mirror.gcr.io/library/docker:28.3.3-dind@sha256:a56b3bdde89315ed2cc0e4906e582b5033d93bf20d9cb9510c2cdd4e7f7690b1` | — |
| **Primary Stack** | `db` | `mirror.gcr.io/library/postgres:16-bookworm@sha256:8689d381567b857f523c0ec651a5b9143b352dc8b6c96c6823c566ba54a7458a` | 430 MiB |
| **Primary Stack** | `cache` | `mirror.gcr.io/library/redis:7.4-bookworm@sha256:6b645a37f49b0546582468706b32e71a8b7fbb5ba4583d0f9e27a8004716b738` | 108 MiB |
| **Primary Stack** | `web` | `mirror.gcr.io/library/nginx:1.27-bookworm@sha256:6784fb0834aa7dbbe12e3d7471e69c290df3e6ba810dc38b34ae33d3c1c05f7d` | 185 MiB |
| **Primary Total** | 3 services | — | **723 MiB** (~256 MiB compressed) |
| **Cold-Node Stack** | `db` / `cache` / `web` | `postgres:15-bookworm@sha256:d92c2f84...` + `redis:7.2-bookworm@sha256:8ee762cf...` + `nginx:1.26-bookworm@sha256:41b19446...` | ~565 MiB OCI layers (host cache) |

**Functional Equivalence Acceptance (every sandbox)**:
1. PostgreSQL: `CREATE TABLE` + `INSERT ... ON CONFLICT` + `SELECT` returning `ok`.
2. Redis: `SET bench_key ok` + `GET bench_key` returning `ok`.
3. Nginx: `curl -sf -o /dev/null -w '%{http_code}' http://127.0.0.1:80/` returning `200`.

---

## 3. Cold-Node vs Warm-Node First-Pull Breakdown ($N=1$)

To isolate host-side ROFS cold population from warm node cache hits, we ran Arm B on an untouched sibling stack (`postgres:15-bookworm`, `redis:7.2-bookworm`, `nginx:1.26-bookworm`, verified absent from `/home/akernel/sandboxd/image_manager/oci/mounts` beforehand):

| Mode | Client Plan | `Sandbox.create` | Guest `apk` | Bridge Upload | Bridge Reg | `dockerd` Ready | `compose up` | **Total TTFA** | **Pre-baked Est.** | Host `eth0` RX | Host `sandbox0` TX | Host `/home/akernel` Disk $\Delta$ | Host OCI Cache $\Delta$ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Arm B Cold-Node** | 2.37 s | **10.65 s** | 1.69 s | 0.13 s | 0.84 s | 0.17 s | 3.15 s | **16.77 s** | **14.94 s** | **244.3 MiB** | 43.0 MiB | 795.0 MiB | **+564.7 MiB** ($1\times$ node cache) |
| **Arm B Warm-Node** | 1.95 s | **0.86 s** | 1.53 s | 0.13 s | 0.82 s | 0.17 s | 3.14 s | **6.80 s** | **5.14 s** | **43.2 MiB** | 43.0 MiB | **119.6 MiB** | **0.0 MiB** |

- Even on a **completely cold node**, host `sandboxd` pulls and mounts the 3 images once during `Sandbox.create` (`10.65 s`, `~201 MiB` net OCI fetch on `eth0`), yielding `16.77 s` end-to-end TTFA (**4.1× faster than Arm A-vfs**), with `0` image bytes entering the sandbox (`sandbox0 TX = 43.0 MiB`, solely Alpine `apk` + bridge upload; `compose up` RX delta = `9.5 KiB`).
- On subsequent warm launches, host OCI delta drops to `0.0 MiB` and `Sandbox.create` drops to `0.17–0.86 s`.

---

## 4. Concurrency Scaling Results ($N = 1, 4, 8, 16$ + $N=24$ Density Extension)

All primary runs ($N=1, 4, 8, 16$) used identical per-sandbox limits (`cpu=1500`, `memory=2048`, `storage_mb=10240`) on `cn-hongkong.192.168.166.202` in alternating arm order (`ABBA` at $N=1$, `BA` at $N=4$, `AB` at $N=8$, `BA` at $N=16$), with full node idle verification (`sbox ls == 0`) and `/home/akernel` disk safety guard ($\ge 25$ GiB free margin) before every batch.

### 4.1 End-to-End Latency & Stage Decomposition (TTFA)

| Run ID | Arm | $N$ | Pass | Batch Wall (s) | TTFA P50 (s) | TTFA P95 (s) | TTFA Mean (s) | Pre-baked Mean (s) | Create (s) | `apk`+Upl+Reg (s) | `dockerd` (s) | `pull` (s) | `up --wait` (s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `n1_arm_a_vfs_r1` | Arm A-vfs | 1 | 1/1 | 69.20 | 68.65 | 68.65 | 68.65 | 68.65 | 0.15 | 0.00 | 0.22 | 51.47 | 16.77 |
| `n1_arm_a_vfs_r2` | Arm A-vfs | 1 | 1/1 | 68.64 | 68.13 | 68.13 | 68.13 | 68.13 | 0.15 | 0.00 | 0.22 | 50.78 | 16.95 |
| `n1_arm_a_ov2_tmpfs_r1` | Arm A-ov2-tmpfs | 1 | 1/1 | 17.51 | 16.97 | 16.97 | 16.97 | 16.97 | 0.16 | 0.00 | 0.28 | 13.45 | 3.01 |
| `n1_arm_b_r1` | Arm B (warm) | 1 | 1/1 | 8.70 | 8.16 | 8.16 | 8.16 | 6.50 | 2.23 | 2.49 | 0.16 | **0.00** | 3.12 |
| `n1_arm_b_r2` | Arm B (warm) | 1 | 1/1 | **6.91** | **6.37** | **6.37** | **6.37** | **4.73** | 0.46 | 2.46 | 0.17 | **0.00** | 3.14 |
| `n4_arm_a_vfs` | Arm A-vfs | 4 | 4/4 | 150.65 | 148.74 | 149.93 | 147.20 | 147.20 | 0.15 | 0.00 | 0.27 | 97.90 | 48.86 |
| `n4_arm_a_ov2_tmpfs` | Arm A-ov2-tmpfs | 4 | 4/4 | 45.17 | 42.41 | 44.42 | 41.66 | 41.66 | 0.78 | 0.00 | 0.28 | 37.31 | 3.26 |
| `n4_arm_b` | Arm B (warm) | 4 | 4/4 | **8.53** | **7.26** | **7.63** | **7.21** | **4.85** | 0.17 | 3.24 | 0.19 | **0.00** | 3.45 |
| `n8_arm_a_vfs` | Arm A-vfs | 8 | 8/8 | 298.36 | 295.37 | 297.38 | 293.11 | 293.11 | 0.17 | 0.00 | 0.30 | 196.33 | 96.28 |
| `n8_arm_a_ov2_tmpfs` | Arm A-ov2-tmpfs | 8 | 8/8 | 89.37 | 82.24 | 87.97 | 82.60 | 82.60 | 0.18 | 0.00 | 0.34 | 78.71 | 3.32 |
| `n8_arm_b` | Arm B (warm) | 8 | 8/8 | **11.89** | **10.82** | **11.03** | **10.77** | **8.63** | 2.40 | 3.13 | 0.21 | **0.00** | 4.87 |
| `n16_arm_a_vfs` | Arm A-vfs | 16 | 16/16 | 575.89 | 566.41 | 574.75 | 554.34 | 554.34 | 0.21 | 0.00 | 0.37 | 390.23 | 163.50 |
| `n16_arm_b` *(r1)* | Arm B (warm) | 16 | 14/16* | 16.98 | 13.97 | 15.69 | 13.58 | 8.90 | 0.75 | 6.93 | 0.24 | **0.00** | 5.50 |
| `n16_arm_b_r2` | Arm B (warm) | 16 | **16/16** | **15.78** | **11.90** | **14.67** | **11.95** | **8.11** | 0.24 | 5.97 | 0.47 | **0.00** | 5.10 |
| `n24_arm_b_density`† | Arm B (warm) | 24 | **24/24** | **36.64** | **29.38** | **33.23** | **27.95** | **15.65** | 2.32 | 17.21 | 0.36 | **0.00** | 7.87 |

> \* **Honest failure note on `n16_arm_b` (r1)**: All 16/16 sandboxes completed `compose up -d --pull never --wait` cleanly (`redis` 16/16, `nginx` 16/16), but 2/16 (`idx=1, 5`) hit `psql` exit code `2` during the immediate functional check because the official `postgres:16-bookworm` entrypoint runs a temporary local Unix-socket Postgres during `initdb` that satisfies `pg_isready` right before restarting into production mode (~1 s window). Switching `verify_functional` to TCP `psql -h 127.0.0.1` with brief retries resolved this cleanly (`16/16` in `n16_arm_b_r2`, `24/24` in `n24_arm_b_density`).  
> † **Density Extension (`n24_arm_b_density`)**: Uses `cpu=1000, memory=1536, storage_mb=4096` to pack 24 sandboxes (72 containers) within the 32c/44 GiB allocatable node envelope. Note that `12.12 s` of its `27.95 s` mean TTFA is Alpine `apk add` contention against external repos — absent when using a pre-baked DinD image (`15.65 s` pre-baked mean).  
> ‡ `prepare_compose_images()` runs once per Compose project on the client (`1.75–2.37 s`) before batch fan-out and is reported separately in `raw/summary_batches.csv`.

### 4.2 Node-Level cgroup v2 Memory, Host Storage & Network Traffic

Sampled at peak steady state (all $N$ sandboxes live & healthy) on `cn-hongkong.192.168.166.202`:

| Run ID | Arm | $N$ | Active cgroup `memory.current` | `anon` | `shmem` | `file - shmem` | Host `/home/akernel` Disk $\Delta$ | Host `eth0` RX | Host `sandbox0` TX | In-Sandbox Compose RX ($\Sigma$) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `n1_arm_a_vfs_r1` | Arm A-vfs | 1 | 1,977.9 MiB | 749.0 MiB | 93.6 MiB | 1,130.7 MiB | **6,439.4 MiB** | 265.0 MiB | 264.9 MiB | 255.96 MiB |
| `n1_arm_a_ov2_tmpfs_r1` | Arm A-ov2-tmpfs | 1 | 993.4 MiB | 122.6 MiB | **866.4 MiB** | 0.3 MiB | 0.3 MiB | 258.1 MiB | 258.1 MiB | 255.95 MiB |
| `n1_arm_b_r2` | Arm B (warm) | 1 | **289.8 MiB** | 71.2 MiB | 95.9 MiB | 119.9 MiB | **120.2 MiB** | **43.1 MiB** | 43.0 MiB | **0.01 MiB** |
| `n4_arm_a_vfs` | Arm A-vfs | 4 | 7,983.3 MiB | 3,200.0 MiB | 372.7 MiB | 4,397.0 MiB | **25,757.8 MiB** | 1,013.0 MiB | 1,012.5 MiB | 1,025.36 MiB |
| `n4_arm_a_ov2_tmpfs` | Arm A-ov2-tmpfs | 4 | 3,870.0 MiB | 468.8 MiB | **3,386.9 MiB** | 1.2 MiB | 0.9 MiB | 1,019.6 MiB | 1,019.4 MiB | 1,024.08 MiB |
| `n4_arm_b` | Arm B (warm) | 4 | **1,172.3 MiB** | 295.4 MiB | 385.7 MiB | 477.5 MiB | **479.0 MiB** | **172.6 MiB** | 172.1 MiB | **0.04 MiB** |
| `n8_arm_a_vfs` | Arm A-vfs | 8 | 15,835.2 MiB | 6,384.5 MiB | 766.1 MiB | 8,653.7 MiB | **51,515.8 MiB** | 2,040.2 MiB | 2,038.9 MiB | 2,052.58 MiB |
| `n8_arm_a_ov2_tmpfs` | Arm A-ov2-tmpfs | 8 | 7,729.6 MiB | 971.0 MiB | **6,722.9 MiB** | 8.5 MiB | 1.0 MiB | 2,052.4 MiB | 2,052.1 MiB | 2,051.87 MiB |
| `n8_arm_b` | Arm B (warm) | 8 | **2,396.6 MiB** | 594.1 MiB | 820.5 MiB | 957.5 MiB | **957.8 MiB** | **345.1 MiB** | 344.0 MiB | **0.08 MiB** |
| `n16_arm_a_vfs` | Arm A-vfs | 16 | **31,854.9 MiB** | 12,947.9 MiB | 1,513.5 MiB | 17,342.2 MiB | **103,030.9 MiB** | **4,112.4 MiB** | 4,108.9 MiB | 4,124.07 MiB |
| `n16_arm_b_r2` | Arm B (warm) | 16 | **4,741.1 MiB** | 1,212.4 MiB | 1,560.4 MiB | 1,919.3 MiB | **1,916.3 MiB** | **691.2 MiB** | 689.3 MiB | **0.15 MiB** |
| `n24_arm_b_density` | Arm B (warm) | 24 | **7,332.7 MiB** | 1,874.4 MiB | 2,506.2 MiB | 2,873.1 MiB | **2,873.8 MiB** | **1,041.2 MiB** | 1,037.9 MiB | **0.26 MiB** |

**Key Architectural Takeaways from the 3-Way Comparison**:
1. **Why Arm A-vfs explodes on BOTH memory and disk**: VFS performs $O(L^2)$ full directory tree copies across every OCI layer (`6.29 GiB`/sandbox on disk), bloating gVisor Sentry's Go heap/dentry cache (`anon = 809 MiB`/sandbox at $N=16$) and dirty root filestore page cache (`file - shmem = 1,084 MiB`/sandbox), saturating the entire 2 GiB cgroup limit (`1,991 MiB`/sandbox).
2. **Why Arm A-ov2-tmpfs (OpenSandbox PR #2719) is NOT a substitute for host ROFS projection**: Mounting `tmpfs` at `/var/lib/docker` removes VFS disk amplification (`0.1 MiB` disk delta), but pays **three severe costs**: (i) **840 MiB/sandbox of unreclaimable private `shmem` RAM** (`3.3×` Arm B's total RAM), (ii) **$N\times$ redundant network pull + decompression** (`82.6 s` at $N=8$ vs Arm B's `10.8 s`, `2,052 MiB` RX), and (iii) **8.8× memory checkpoint bloat** (Section 6).
3. **Why Arm B achieves $O(1)$ image footprint**: Host `sandboxd` keeps a single shared OCI ROFS copy per digest on the node (`/home/akernel/sandboxd/image_manager/oci/mounts`, `1.1 GiB` total across all 4 images), projected read-only via 9p directfs into every sandbox. Each sandbox pays only for its true runtime working set (~`296 MiB` total RAM, ~`120 MiB` writable filestore for Postgres `PGDATA` + guest tools, and **72 KiB** container overlay upper).

---

## 5. Offline (`NetworkPolicy.block()`) & Registry Credential Boundary Verification

| Test Case | Configuration | Outcome | Evidence |
|---|---|---|---|
| **Arm A Offline Pull** | `NetworkPolicy.block()` applied at creation | **FAIL** (`rc=130`, 20 s timeout) | `docker compose pull` stalls on `db/cache/web Pulling` with zero egress |
| **Arm B Offline Compose** | `NetworkPolicy.block()` applied before `compose up`; `/root/.docker/config.json` absent | **PASS** (`rc=0`, `3.15 s`) | Outbound `https://mirror.gcr.io/v2/` verified blocked (`URLError: Try again`); `compose up --pull never` succeeds; PG/Redis/Nginx all pass; `rx_delta = 9,644 B` (execd control only) |
| **Arm A Private HK ACR Pull** | No creds inside sandbox; `docker pull ling-swe-acr-registry-vpc.../scaling-controller@...` | **FAIL** (`rc=1`) | `denied: requested access to the resource is denied` |
| **Arm B Private HK ACR ROFS (Offline)** | Same private HK ACR digest mounted via `Mount(image_url=...)` + `NetworkPolicy.block()` + zero sandbox creds | **PASS** (`rc=0`) | `NO_CREDS` verified; host `sandboxd` authenticates using node-only `registry_auths.json` and projects ROFS cleanly into `/opt/akernel-images/<digest>` inside the air-gapped sandbox |

> **Honest boundary note**: Because the public unbaked `docker:28.3.3-dind` image lacks `bash`/`python3`/`findmnt`, `DockerRuntime.start()` runs `apk add` before `NetworkPolicy.block()` was applied in Test 2. For fully air-gapped creation-time `NetworkPolicy.block()`, the outer image must pre-install these tools and `/opt/akernel-image-bridge` (as defined in `builder/dind/Dockerfile`).

---

## 6. Checkpoint / Snapshot Size, Latency & Live Restore Semantics ($N=1$)

For all three arms, we populated pre-checkpoint state into PostgreSQL (`cr_verify(1, 'pre_cr_commit')`), Redis (`cr_key=pre_cr_val`), and Nginx's container writable layer (`/usr/share/nginx/html/cr.txt = 'pre_cr_web'`), captured a reusable incremental snapshot (`create_snapshot`), inspected exact JuiceFS checkpoint files on `akernel-node-48kml`, restored into a new sandbox (`from_snapshot`) on the same node **without restarting `dockerd` or containers**, and verified PID continuity, reads, writes, and spawning a brand-new container post-restore.

| Metric | Arm A-vfs | Arm A-ov2-tmpfs | **Arm B (`akernel-image-bridge`)** | Arm B Advantage |
|---|---:|---:|---:|---|
| **Snapshot Time** | 31.37 s *(r1: 31.79 s)* | 4.50 s *(r1: 4.69 s)* | **1.27 s** *(r1: 1.33 s)* | **24.7×** vs vfs, **3.5×** vs ov2-tmpfs |
| **Restore Time** | 3.16 s *(r1: 3.17 s)* | 1.04 s *(r1: 1.11 s)* | **0.46 s** *(r1: 0.46 s)* | **6.8×** vs vfs, **2.2×** vs ov2-tmpfs |
| **JuiceFS `pages.img` (Memory)** | 92.32 MiB | **838.40 MiB** | **94.82 MiB** | **8.84× smaller** than ov2-tmpfs (0 ROFS seepage) |
| **JuiceFS `checkpoint.img` (Sentry State)** | **61.59 MiB** | 8.86 MiB | **4.59 MiB** | **13.4× smaller** than vfs |
| **JuiceFS `filestores/filestore-0` (RWFS Stride)** | **7,168.00 MiB** *(6.29 GiB real)* | 1,024.00 MiB *(0.3 MiB real)* | **1,024.00 MiB** *(120.1 MiB real)* | **7.0× smaller** logical stride (**53.6×** real RWFS vs vfs) |
| **JuiceFS Total Logical Artifact Size** | **7,321.97 MiB** | 1,871.37 MiB | **1,123.46 MiB** | **6.5×** vs vfs, **1.67×** vs ov2-tmpfs |
| **Non-Zero Payload (`pages + ckpt + real RWFS`)** | **~6,593 MiB** | ~847.6 MiB | **~219.5 MiB** | **30.0×** vs vfs, **3.86×** vs ov2-tmpfs |
| **Live In-Place PID Preservation** | **5/5** (`dockerd`, `containerd`, `pg`, `redis`, `nginx`) | **5/5** | **6/6** (+ `akernel-image-bridge`) | Live process-tree C/R (no daemon/container restart) |
| **Post-Restore Read/Write & `docker run`** | PASS | PASS | **PASS** | Pre-CR SQL/Redis/upper intact; post-CR writes & new container via live bridge succeed |

### Honest C/R Semantic Boundaries
1. **ROFS Mount Re-supply Required on Restore**: `Sandbox.from_snapshot()` for Arm B must be passed the same `mounts` (`DockerRuntime.sandbox_options()` without `runtime=`) so `sandboxd` re-attaches the immutable `/opt/akernel-images/<digest>` 9p ROFS mounts before resuming gVisor Sentry.
2. **JuiceFS 1 GiB Sparse Filestore Stride**: Incremental `filestores/filestore-0` grows in 1,024 MiB logical strides on JuiceFS (`1,024 MiB` for both Arm B's `120 MiB` real RWFS and Arm A-ov2-tmpfs's `0.3 MiB` real RWFS, vs `7,168 MiB` for Arm A-vfs's `6.29 GiB` real RWFS).
3. **Writable Backing Trade-off**: Under `writable_backing="memory"`, any files written into container overlay uppers (`/var/lib/akernel-image-snapshots`) are serialized into `pages.img`. For database workloads using Docker volumes (`/var/lib/docker/volumes`), writes land on the root filestore rather than tmpfs (`pages.img = 94.82 MiB`), whereas heavy writes directly into container overlay uppers (outside volumes) would increase `pages.img` until `incremental` checkpoint supports multi-filestore `fileBackedTmpfsMounts`.
4. **Network Mode**: Because tests ran with `network="host"` on this cluster, Docker bridge/veth reconnection (`ComposeProject.reconnect_network()`) was not exercised here.

---

## 7. Cluster Safety & Cleanup Verification

Executed immediately after the final C/R run (2026-12-16 19:07 CST):

- **Production Workloads**: Zero modifications to `akernel-node` DaemonSet, `akernel-adx-*` Deployments, ConfigMaps, Services, or `cn-hongkong.192.168.166.160` (`SchedulingDisabled`).
- **Isolated Test Pod**: `kubectl delete pod akernel-paper-bridge-bench -n default --wait=true` → verified `kubectl get pods -n default -l app=akernel-paper-bridge-bench` returns **`No resources found in default namespace.`**.
- **AKernel Sandboxes**: `Sandbox.list()` shows only the 1 pre-existing non-test sandbox (`default-environment-a2e7993d-3e06-4348-9d46-b9ce1cb9449e`); target node `akernel-node-48kml` `sbox ls` shows **0 running sandboxes**.
- **AKernel Snapshots**: `Sandbox.list_snapshots()` shows **0 remaining `akernel-paper-*` snapshots**.
- **Target Node Disk**: `/` `76 GiB` avail (20% used), `/home/akernel` `276 GiB` avail (9% used).

---

## 8. Archived Artifacts

All scripts, Compose definitions, raw JSON telemetry, aggregated CSVs, and logs (sanitized, zero secrets) are archived under `/home/keyang/AKernelPaper/experiments/image-bridge-bench/`:

- [report.md](file:///home/keyang/AKernelPaper/experiments/image-bridge-bench/report.md) — This report
- [compose/docker-compose.yaml](file:///home/keyang/AKernelPaper/experiments/image-bridge-bench/compose/docker-compose.yaml) — Primary 3-service stack (`postgres:16-bookworm`, `redis:7.4-bookworm`, `nginx:1.27-bookworm`)
- [compose/docker-compose-cold.yaml](file:///home/keyang/AKernelPaper/experiments/image-bridge-bench/compose/docker-compose-cold.yaml) — Cold-Node sibling stack (`postgres:15-bookworm`, `redis:7.2-bookworm`, `nginx:1.26-bookworm`)
- [scripts/bench_driver.py](file:///home/keyang/AKernelPaper/experiments/image-bridge-bench/scripts/bench_driver.py) — In-Pod benchmark driver (batch concurrency, boundary, C/R)
- [scripts/node_probe.py](file:///home/keyang/AKernelPaper/experiments/image-bridge-bench/scripts/node_probe.py) — Read-only target-node cgroup v2, disk, network, and JuiceFS checkpoint probe
- [scripts/orchestrate.py](file:///home/keyang/AKernelPaper/experiments/image-bridge-bench/scripts/orchestrate.py) — Barrier-synchronized orchestrator with disk safety guard
- [scripts/summarize.py](file:///home/keyang/AKernelPaper/experiments/image-bridge-bench/scripts/summarize.py) — Reproducible CSV aggregator
- [raw/summary_batches.csv](file:///home/keyang/AKernelPaper/experiments/image-bridge-bench/raw/summary_batches.csv) — Aggregated batch latency, cgroup v2 memory, host disk, and network CSV
- [raw/summary_sandboxes.csv](file:///home/keyang/AKernelPaper/experiments/image-bridge-bench/raw/summary_sandboxes.csv) — Per-sandbox raw timing & network CSV
- [raw/summary_cr.csv](file:///home/keyang/AKernelPaper/experiments/image-bridge-bench/raw/summary_cr.csv) — 3-arm C/R latency, JuiceFS artifact breakdown, and verification CSV
- [raw/boundary_offline_creds.json](file:///home/keyang/AKernelPaper/experiments/image-bridge-bench/raw/boundary_offline_creds.json) — Offline & private HK ACR credential boundary evidence
- `raw/combined_*.json` & `logs/*.log` — Complete raw telemetry snapshots and run logs
