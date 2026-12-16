# Bare-Metal Six-Arm Multi-Container Compose Benchmark: Native DinD vs AKernel `akernel-image-bridge` vs AgentENV v0.2.7 (OverlayBD + `ublk`)

**Date**: 2026-12-16  
**Host**: `BareMetal-hk` (`iZj6c3h1pc80e2adu3k3aqZ`, Dual-Socket Intel Xeon Platinum 8369B @ 2.90 GHz, 128 logical CPUs / 64 physical cores, 251 GiB RAM, 1.3 TiB XFS `/mnt/sched-xfs`, Linux `6.8.0-147-generic`, native `/dev/kvm` + `/dev/ublk-control`)  
**Isolation Envelope (Identical Across All Arms)**: Dedicated NUMA Node 1 physical cores **`cpuset 32-63`** (32 physical cores, 0 HT siblings), **`cpuset-mems 1`**, `96 GiB` container memory cap, strictly sequential execution (only one runtime container active at a time), isolated directory `/mnt/sched-xfs/akernel-paper-bridge-ob/` and dedicated bridges `br-akbob-ak` (`10.217.10.0/28`) / `br-akbob-ob` (`10.217.20.0/28`).  
**Runtimes Evaluated**:
- **AKernel Standalone** (`akernel/all-in-one:4e4e789d-20261208201620`, `runsc` gVisor, `sandboxd` + `distill_fs`, `akernel-image-bridge` `origin/develop@bb98e0e`, `akernel_sdk v0.2.0rc19`, 180 GiB sparse XFS filestore)
- **AgentENV v0.2.7** (`ghcr.io/kvcache-ai/aenv-server:v0.2.7` + official `v0.2.7` release `server`, `uvm-ublk-daemon`, `aenv` CLI & `aenv-compose-plan`, KVM Firecracker, guest Linux `6.18.0-agentenv-nestedvirt`, upstream default `default.toml` with **DAMON reclaim + Free Page Reporting `order=6` + `hybridLogStructured` OverlayBD** enabled out of the box)

---

## 1. Executive Summary

To evaluate multi-container Docker Compose execution across container-sandbox and MicroVM-OverlayBD architectures on identical bare-metal hardware, we executed a **five-arm primary matrix plus a sixth bonus arm** (discovered during Phase 0 code audit of AgentENV v0.2.7) running the exact same digest-pinned 3-service stack (**PostgreSQL 16 + Redis 7.4 + Nginx 1.27**, **723 MiB unpacked ROFS**, ~256 MiB compressed) under uniform per-sandbox quotas (**2 vCPU / 2048 MiB RAM**):

1. **Arm A-vfs** — AKernel `runsc` + unmodified `docker:28.3.3-dind` + `--storage-driver=vfs` (standard nested DinD baseline).
2. **Arm A-ov2-tmpfs** — AKernel `runsc` + `tmpfs` (`1536 MiB`) on `/var/lib/docker` + `--storage-driver=overlay2` (OpenSandbox PR `#2719` rebuttal baseline).
3. **Arm B (`akernel-image-bridge`)** — AKernel `runsc` + `DockerRuntime` + `akernel-image-bridge` (`storage-driver: akernel`) + host-shared 9p ROFS (`/opt/akernel-images/<digest>`) + `--pull never` (`writable_backing="memory"`).
4. **Arm OB-Dynamic** — AgentENV v0.2.7 Firecracker MicroVM + OverlayBD `ublk` writable ext4 `/var/lib/docker` + `dockerd --storage-driver=overlay2`, pulling images dynamically at runtime.
5. **Arm OB-Baked (5a Homogeneous + 5b Heterogeneous)** — AgentENV v0.2.7 pre-baked `/var/lib/docker` OverlayBD snapshot fan-out (giving DSec §5.3 + §6.1 `pack_diff` its strongest fair treatment).
6. **Bonus Arm OB-Plain** — AgentENV v0.2.7's built-in native `aenv compose up` (`plain-snapshotter` + per-service attached writable OverlayBD `ublk` drives `/mnt/compose_0..2`).

### Headline Findings at $N = 16$ Concurrent 3-Service Sandboxes (48 Live Service Containers, 100% Functional Pass)

| Arm | Wall (s) | Mean TTFA (s) | Pre-baked Mean (s) | Active Host Mem @15s (MiB) | Unreclaimable Private Mem (MiB) | Duplicated Guest Page Cache @15s (MiB) | Writable Disk $\Delta$ (MiB) | Host `eth0` RX (MiB) | $N=1$ Live C/R Size (MiB) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Arm A-vfs** (`runsc` vfs) | 515.56 | 483.25 | 483.25 | 31,907.8 *(cg)* | 16,051.1 *(anon+sh)* | N/A | **103,031.0** *(100.6 GiB)* | 4,215.4 | 6,568.0 |
| **Arm A-ov2-tmpfs** (`runsc` tmpfs) | 347.36 | 333.27 | 333.27 | 15,654.7 *(cg)* | 15,417.2 *(anon+sh)* | N/A *(13.2 GiB shmem)* | 3.6 | 4,165.8 | 848.2 |
| **Arm OB-Dynamic** (AgentENV DinD pull) | 348.01 | 336.23 | 336.23 | 11,703.3 *(FC PSS)* / 25,990.6 *(cg $\Delta$)* | **11,699.5** *(PrivDirty)* | **2,801.3** *(175 MiB/VM)* | **16,922.4** *(16.5 GiB)* | 4,167.6 | **1,995.4** |
| **Arm OB-Baked 5a** (AgentENV pre-baked) | **2.86** | **2.45** | **2.45** | 8,149.8 *(FC PSS)* / 9,953.1 *(cg $\Delta$)* | **8,053.5** *(PrivDirty)* | **2,406.3** *(150 MiB/VM)* | 977.8 *(+1.95 GiB tmpl)* | **0.0** | 1,954.8 tmpl + 625.4 $\Delta$ |
| **Arm OB-Plain** (`aenv compose up` native) | **4.58** | **3.98** | **3.98** | 9,131.5 *(FC PSS)* / 9,819.7 *(cg $\Delta$)* | **9,127.2** *(PrivDirty)* | **3,592.3** *(225 MiB/VM)* | 1,072.6 *(4 ublk/VM)* | 1.2 | **3,177.7** |
| **Arm B (`akernel-image-bridge`)** | **32.17** | **29.25** | **6.12*** | **6,769.3** *(cg)* | **2,824.1** *(anon+sh)* | **0** *(1× host ROFS)* | 1,913.6 *(PGDATA+tools)* | 325.3 *(0 B imgs)* | **208.6** |

> \* **Pre-baked Arm B (`6.12 s`)**: Unbaked public `docker:28.3.3-dind` lacks `bash`/`python3`/`findmnt` and `/opt/akernel-image-bridge`, so `DockerRuntime.start()` runs `apk add` + 24 MiB bridge upload per sandbox (`23.13 s` mean at $N=16$, `325.3 MiB` `eth0` RX). With `builder/dind/Dockerfile` pre-installing these tools (already merged in `AKernel@660c5a2`), Arm B removes this step entirely (`6.12 s` mean at $N=16$, `0 B` image pull).

### Five Core Paper Conclusions Proven by This Bare-Metal Matrix

1. **Dynamic DinD over OverlayBD (`Arm OB-Dynamic`) is NOT faster than `tmpfs` DinD and suffers severe memory + disk + snapshot bloat**:
   - At $N=16$, `Arm OB-Dynamic` takes **`348.01 s`** (virtually tied with `Arm A-ov2-tmpfs`'s `347.36 s` — both bottlenecked by $16\times$ redundant pull + gzip extraction, **10.8× slower** than Arm B unbaked and **54.9× slower** than Arm B pre-baked).
   - It duplicates **`16.53 GiB`** across 16 OverlayBD `upper.data`/`upper.index` files, consumes **`11,703.3 MiB` Firecracker PSS** (`25,990.6 MiB` container cgroup $\Delta$), and permanently bakes the 723 MiB read-only images into live C/R snapshots (**`1,995.4 MiB`** total: `849.6 MiB` OverlayBD disk diff + `970.6 MiB` memory layer — **9.56× larger than Arm B's `208.6 MiB`**).
2. **Even giving OverlayBD its strongest pre-baked fan-out (`Arm OB-Baked 5a`), writable block storage (`ublk -> virtio-blk -> guest ext4`) cannot avoid $N\times$ guest buffered page cache duplication**:
   - `Arm OB-Baked 5a` achieves impressive `2.86 s` homogeneous fan-out with `0 B` inner pull.
   - Yet **even after 15 s idle with AgentENV's default DAMON reclaim + FPR `order=6`**, 16 VMs still retain **`8,149.8 MiB` Firecracker PSS** (`8,053.5 MiB` `Private_Dirty`) and **`9,953.1 MiB` container cgroup $\Delta$** — **1.47× higher total RAM and 2.85× higher unreclaimable private RAM** than Arm B (`6,769.3 MiB` cgroup, only `2,824.1 MiB` `anon+shmem` with `3,717.9 MiB` immediately reclaimable host VFS file cache).
   - Guest `/proc/meminfo` directly proves why: **`2,406.3 MiB` (`150.4 MiB`/VM × 16)** sits in duplicated guest buffered page cache, of which **`1,720.0 MiB`** is `Active(file)` actively touched by Postgres/Redis/Nginx executables and shared libraries — unreachable by DAMON cold-page reclaim and impossible to share across VMs because writable `/var/lib/docker` cannot use `virtio-pmem` DAX.
3. **Pre-baking `/var/lib/docker` collapses under heterogeneous Compose stacks (Sub-test 5b)**:
   - Across 4 stacks sharing **538 MiB** (`Postgres 16 + Redis 7.4`) and swapping only the 3rd web service (`nginx:1.27`, `nginx:1.26`, `nginx:1.25`, `httpd:2.4`):
     - **Path (i) (4 independent pre-baked snapshots)**: Produces **4/4 unique OverlayBD disk diff digests (`0%` cross-stack deduplication)** due to ext4 LBA layout coupling, consuming **`7,036.0 MiB` (6.87 GiB)** persistent storage (`3,276.5 MiB` disk diff layers + `3,140.7 MiB` memory layers) and `106.7 s` bake time — scaling $O(K)$ with task diversity.
     - **Path (ii) (shared `{PG16, Redis7.4}` base snapshot + runtime 3rd-service pull)**: Still pays **`26.52 s` runtime pull wall**, `274.9 MiB` RX, `1,005.8 MiB` `upper.data`, and **`5,793.5 MiB`** total snapshot storage (`965–1,024 MiB` per child snapshot).
     - **Arm B (`akernel-image-bridge`)**: Stores every OCI image **exactly once** on the host (`1,676.0 MiB` unpacked ROFS across all 7 unique images — **0% Postgres+Redis duplication**), runs all 4 concurrently in `1,718.2 MiB` RAM, and snapshots all 4 in `0.34–0.56 s` at **`210.0–211.2 MiB` each (`841.9 MiB` total, 0 ROFS seepage)**.
4. **AgentENV v0.2.7's own native `aenv compose up` (`Arm OB-Plain`, `plain-snapshotter` + per-service OverlayBD drives) solves 5b heterogeneity on disk, but amplifies memory duplication, `ublk` device proliferation, and snapshot size while restricting Docker semantics**:
   - Attaching 3 separate writable ext4 OverlayBD drives (`/dev/vdc..vde` -> `/mnt/compose_0..2`) yields fast `4.58 s` wall at $N=16$, but increases $N=16$ guest page cache duplication to **`3,592.3 MiB` (`224.5 MiB`/VM)** even after 15 s DAMON+FPR6 reclaim, raising Firecracker PSS to **`9,131.5 MiB`** (`9,127.2 MiB` `Private_Dirty` — **3.23× Arm B's unreclaimable private RAM**).
   - It consumes **4 `ublk` devices per sandbox** (64 active devices at $N=16$), swells a single live C/R snapshot to **`3,177.7 MiB`** across 4 drives + `745.7 MiB` memory, and bind-mounts each service drive directly without overlay isolation (forbidding `scale > 1` / container image reuse without cross-container filesystem corruption).
5. **Arm B (`akernel-image-bridge`) simultaneously wins on memory efficiency, C/R compactness, offline/credential isolation, and standard Docker semantics**:
   - Lowest total memory (`6,769.3 MiB` at $N=16$, only `2,824.1 MiB` private `anon+shmem`), packs **$N=24$ (72 live containers)** in `10,426.5 MiB`, executes offline under `NetworkPolicy.block()` with zero sandbox credentials in `3.00 s` (`9,041 B` control-only RX), and delivers **`0.43 s` snapshot / `0.51 s` restore / `208.6 MiB` total artifact** with 6/6 PID preservation.

---

## 2. Scientific Methodology, Coexistence & Honest Architectural Alignment

### 2.1 Coexistence Protection & Hardware Alignment (`BareMetal-hk`)
- **Phase 0 Read-Only Audit** (`2026-12-16 20:05 CST`, archived in [phase0_coexistence_baseline.log](file:///home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/logs/phase0_coexistence_baseline.log)): Confirmed host was `99.06%` CPU idle (`237 GiB` RAM free, `1.2 TiB` `/mnt/sched-xfs` free); pre-existing `akcr-two-vm` and `akcr-isolated-pod-20261210` services were idle (`~0–1%` CPU); `130` pre-existing `/dev/ublkc*` devices were present from earlier Nov/Dec 11 sessions (left completely untouched; Linux 6.8 dynamically allocates beyond `ublks_max=64`).
- **Strict Sequential Isolation**: Both `akpaper-bob-akernel` and `akpaper-bob-aenv` were pinned identically to `--cpuset-cpus 32-63 --cpuset-mems 1 --memory 96g --memory-swap 96g` and never ran simultaneously.
- **Note on Concurrent Host Activity**: Between `21:19` and `21:25 CST`, an independent directory `/mnt/sched-xfs/fc-restore-final-20261216-211751` began activity on other cores. All 5 primary arms (`Arm A-vfs`, `Arm A-ov2-tmpfs`, `Arm B`, `Arm OB-Dynamic`, `Arm OB-Baked 5a/5b`) completed between `20:15` and `21:19 CST` prior to that activity; only bonus `Arm OB-Plain` (`21:22–21:24`) overlapped temporally while remaining isolated on `cpuset 32-63` and `br-akbob-ob`.

### 2.2 Honest Architectural Alignment (DSec §7 vs AgentENV v0.2.7 & gVisor vs Firecracker)
- **DSec §7 and AgentENV v0.2.7 Commonality & Difference**: AgentENV v0.2.7 and DSec §7 share the same open-source Rust OverlayBD + `ublk` block stack (`kvcache-ai/AgentENV/tree/main/storage/overlaybd`). Differences are stated transparently: DSec deploys proprietary 3FS beneath `ublk` and uses EROFS + `virtio-pmem` DAX for non-DinD read-only layers, whereas AgentENV v0.2.7 here runs on local XFS POSIX storage. Crucially, for **writable `/var/lib/docker` (`OB-Dynamic` / `OB-Baked`) and writable per-service ext4 drives (`OB-Plain`)**, `virtio-pmem` DAX cannot be used; both DSec and AgentENV necessarily traverse `ublk -> virtio-blk -> guest ext4`, sharing the exact same $N\times$ guest buffered page cache duplication and ext4 LBA coupling mechanisms measured here.
- **Runtime & Quota Differences**:
  - AKernel arms run **gVisor (`runsc`)** user-space kernel with `storage_mb=10240` (`10 GiB` XFS root filestore) and `writable_backing="memory"` (1 GiB tmpfs for `/var/lib/akernel-image-snapshots`, required because standalone `all-in-one` checkpointing rejects multi-filestore `fileBackedTmpfsMounts` with HTTP `409`).
  - AgentENV arms run **KVM Firecracker** MicroVMs (`Linux 6.18.0-agentenv-nestedvirt`) with `diskSizeMB=65536` (`64 GiB` sparse virtual disk — AgentENV's minimum because base OverlayBD virtual size is 64 GiB and `allow_shrink=false`). Physical disk usage is reported strictly via allocated host blocks (`st_blocks * 512`).
  - **Memory Accounting Fairness**: Because Docker container cgroups accumulate stale host XFS file cache across sequential batches, we report **three complementary host/guest views** for every AgentENV batch: (i) summed **Firecracker process PSS & `Private_Dirty`** (`/proc/<pid>/smaps_rollup`, immediately and after 15 s idle for DAMON + FPR `order=6`), (ii) **container cgroup $\Delta$** (`peak_15s - pre`), and (iii) summed **guest `/proc/meminfo`** (`Cached`, `Active(file)`, `Inactive(file)`, `AnonPages`). For AKernel, we report exact active sandbox cgroup v2 `memory.current` decomposed into `anon`, `shmem`, and `file - shmem`.

### 2.3 Workload & Pinned Image Inventory
All arms used identical digest-pinned `mirror.gcr.io` images and identical functional checks (`Postgres CREATE/INSERT/SELECT -> ok`, `Redis SET/GET -> ok`, `HTTP 200`):

| Role | Digest-Pinned Image | Unpacked ROFS |
|---|---|---:|
| Outer DinD | `mirror.gcr.io/library/docker:28.3.3-dind@sha256:a56b3bdde89315ed2cc0e4906e582b5033d93bf20d9cb9510c2cdd4e7f7690b1` | 390.9 MiB |
| Primary `db` | `mirror.gcr.io/library/postgres:16-bookworm@sha256:8689d381567b857f523c0ec651a5b9143b352dc8b6c96c6823c566ba54a7458a` | 430 MiB (446.5 MiB on XFS) |
| Primary `cache` | `mirror.gcr.io/library/redis:7.4-bookworm@sha256:6b645a37f49b0546582468706b32e71a8b7fbb5ba4583d0f9e27a8004716b738` | 108 MiB (114.5 MiB on XFS) |
| Primary `web` (`s1`) | `mirror.gcr.io/library/nginx:1.27-bookworm@sha256:6784fb0834aa7dbbe12e3d7471e69c290df3e6ba810dc38b34ae33d3c1c05f7d` | 185 MiB (192.9 MiB on XFS) |
| Het 5b `s2` | `mirror.gcr.io/library/nginx:1.26-bookworm@sha256:41b194461e4bae16f9b25d68b0976ed4735b89ca625c89aad88e1c1c3b7e8860` | 192.4 MiB on XFS |
| Het 5b `s3` | `mirror.gcr.io/library/nginx:1.25-bookworm@sha256:a484819eb60211f5299034ac80f6a681b06f89e65866ce91f356ed7c72af059c` | 188.3 MiB on XFS |
| Het 5b `s4` | `mirror.gcr.io/library/httpd:2.4-bookworm@sha256:fbc12199ccad031d8047e9c789d65aceee2d14f99ba90664cd3a3996867a5582` | 150.5 MiB on XFS |
| Cold-Node Sibling | `postgres:15-bookworm@sha256:d92c2f84...` + `redis:7.2-bookworm@sha256:8ee762cf...` + `nginx:1.26-bookworm@sha256:41b19446...` | 1,700.9 MiB host OCI cache $\Delta$ |

---

## 3. Concurrency Scaling Results ($N = 1, 4, 8, 16$ + Cold-Node & $N=24$ Density)

### 3.1 Latency & Stage Decomposition

| Run ID | Arm | $N$ | Pass | Batch Wall (s) | TTFA P50 (s) | TTFA P95 (s) | TTFA Mean (s) | Pre-baked Mean (s) | Create (s) | `apk`+Upl+Reg (s) | `dockerd` (s) | `pull` (s) | `up --wait` (s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `enospc_arm_a_vfs_4g` | Arm A-vfs (4G) | 1 | **0/1** | 44.29 | — | — | — | — | — | — | — | **ENOSPC** | — |
| `cold_arm_b_n1` | Arm B (Cold) | 1 | 1/1 | 25.19 | 24.81 | 24.81 | 24.81 | 23.03 | 19.24 | 2.41 | 0.11 | **0.00** | 2.96 |
| `n1_arm_a_vfs` | Arm A-vfs | 1 | 1/1 | 65.47 | 65.10 | 65.10 | 65.10 | 65.10 | 0.14 | 0.00 | 0.25 | 49.40 | 15.27 |
| `n1_arm_a_ov2_tmpfs` | Arm A-ov2-tmpfs | 1 | 1/1 | 26.42 | 26.04 | 26.04 | 26.04 | 26.04 | 0.14 | 0.00 | 0.27 | 22.46 | 3.09 |
| `n1_arm_b` | Arm B (Warm) | 1 | 1/1 | 7.52 | 7.12 | 7.12 | 7.12 | 5.64 | 1.98 | 2.02 | 0.11 | **0.00** | 2.95 |
| `n1_arm_ob_dynamic` | Arm OB-Dynamic | 1 | 1/1 | 26.76 | 26.49 | 26.49 | 26.49 | 26.49 | 0.34 | 0.00 | 0.44 | 23.51 | 2.06 |
| `n1_arm_ob_baked_5a` | Arm OB-Baked 5a | 1 | 1/1 | **2.69** | **2.36** | **2.36** | **2.36** | **2.36** | 0.07 | 0.00 | 0.00 | **0.00** | 2.13 |
| `n1_arm_ob_plain` | Arm OB-Plain | 1 | 1/1 | 4.03 | 3.71 | 3.71 | 3.71 | 3.71 | — | — | — | **0.00** | — |
| `n4_arm_a_vfs` | Arm A-vfs | 4 | 4/4 | 130.10 | 127.08 | 129.73 | 126.72 | 126.72 | 0.15 | 0.00 | 0.27 | 89.24 | 37.02 |
| `n4_arm_a_ov2_tmpfs` | Arm A-ov2-tmpfs | 4 | 4/4 | 88.87 | 84.42 | 88.50 | 84.00 | 84.00 | 0.16 | 0.00 | 0.28 | 80.32 | 3.16 |
| `n4_arm_b` | Arm B (Warm) | 4 | 4/4 | 10.84 | 10.33 | 10.40 | 10.05 | 4.32 | 0.21 | 6.53 | 0.12 | **0.00** | 3.11 |
| `n4_arm_ob_dynamic` | Arm OB-Dynamic | 4 | 4/4 | 88.97 | 84.96 | 88.70 | 85.61 | 85.61 | 0.56 | 0.00 | 0.35 | 82.46 | 2.08 |
| `n4_arm_ob_baked_5a` | Arm OB-Baked 5a | 4 | 4/4 | **2.60** | **2.27** | **2.28** | **2.27** | **2.27** | 0.09 | 0.00 | 0.00 | **0.00** | 2.05 |
| `n4_arm_ob_plain` | Arm OB-Plain | 4 | 4/4 | 3.85 | 3.50 | 3.59 | 3.51 | 3.51 | — | — | — | **0.00** | — |
| `n8_arm_a_vfs` | Arm A-vfs | 8 | 8/8 | 250.96 | 240.30 | 250.58 | 238.09 | 238.09 | 0.19 | 0.00 | 0.32 | 172.09 | 65.44 |
| `n8_arm_a_ov2_tmpfs` | Arm A-ov2-tmpfs | 8 | 8/8 | 174.58 | 166.91 | 174.18 | 168.10 | 168.10 | 0.20 | 0.00 | 0.34 | 164.08 | 3.38 |
| `n8_arm_b` | Arm B (Warm) | 8 | 8/8 | 18.70 | 17.27 | 18.31 | 16.97 | 5.81 | 1.15 | 12.14 | 0.14 | **0.00** | 3.45 |
| `n8_arm_ob_dynamic` | Arm OB-Dynamic | 8 | 8/8 | 175.24 | 170.27 | 174.95 | 167.23 | 167.23 | 0.54 | 0.00 | 0.44 | 164.02 | 2.06 |
| `n8_arm_ob_baked_5a` | Arm OB-Baked 5a | 8 | 8/8 | **2.71** | **2.33** | **2.36** | **2.33** | **2.33** | 0.10 | 0.00 | 0.00 | **0.00** | 2.09 |
| `n8_arm_ob_plain` | Arm OB-Plain | 8 | 8/8 | 4.15 | 3.65 | 3.80 | 3.66 | 3.66 | — | — | — | **0.00** | — |
| `n16_arm_a_vfs` | Arm A-vfs | 16 | 16/16 | 515.56 | 491.32 | 515.16 | 483.25 | 483.25 | 0.27 | 0.00 | 0.46 | 357.88 | 124.59 |
| `n16_arm_a_ov2_tmpfs` | Arm A-ov2-tmpfs | 16 | 16/16 | 347.36 | 340.04 | 346.97 | 333.27 | 333.27 | 0.28 | 0.00 | 0.48 | 328.98 | 3.43 |
| `n16_arm_b` | Arm B (Warm) | 16 | 16/16 | **32.17** | **30.09** | **31.77** | **29.25** | **6.12** | 0.43 | 24.16 | 0.18 | **0.00** | 4.38 |
| `n16_arm_ob_dynamic` | Arm OB-Dynamic | 16 | 16/16 | 348.01 | 337.81 | 347.71 | 336.23 | 336.23 | 1.15 | 0.00 | 0.43 | 332.27 | 2.21 |
| `n16_arm_ob_baked_5a` | Arm OB-Baked 5a | 16 | 16/16 | **2.86** | **2.44** | **2.50** | **2.45** | **2.45** | 0.13 | 0.00 | 0.00 | **0.00** | 2.18 |
| `n16_arm_ob_plain` | Arm OB-Plain | 16 | 16/16 | **4.58** | **3.97** | **4.15** | **3.98** | **3.98** | — | — | — | **0.00** | — |
| `n24_arm_b_density`† | Arm B Density | 24 | 24/24 | 56.19 | 51.61 | 54.31 | 50.53 | 15.12 | 5.29 | 38.68 | 0.27 | **0.00** | 6.18 |

> † `n24_arm_b_density` uses `cpu=1000, memory=1536, storage_mb=4096` (72 live service containers). In Arm A-vfs with `storage_mb=4096`, even $N=1$ fails at `44.29 s` (`failed to register layer: no space left on device`).

### 3.2 Memory, Guest Page Cache Duplication, Storage & Network Scaling

All AgentENV memory figures below are reported **after 15 s idle** (fairly crediting DAMON reclaim + FPR `order=6`); immediate pre-reclaim values are also archived in [summary_batches.csv](file:///home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/raw/summary_batches.csv).

| Run ID | $N$ | Active Mem @15s (MiB) | Container cg $\Delta$ @15s (MiB) | Unreclaimable Private Mem (MiB) | Guest `Cached` @15s (MiB) | Guest `Active(file)` @15s (MiB) | Guest `AnonPages` @15s (MiB) | Writable Disk $\Delta$ (MiB) | Host `eth0` RX (MiB) | In-Sandbox RX $\Sigma$ (MiB) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `cold_arm_b_n1` | 1 | 324.7 *(cg)* | 914.2 | 166.9 | — | — | — | 120.3 | 228.0 *(1× OCI)* | 0.01 |
| `n1_arm_a_vfs` | 1 | 2,038.8 *(cg)* | 2,037.3 | 1,038.9 | — | — | — | 6,439.3 | 259.8 | 256.0 |
| `n1_arm_a_ov2_tmpfs` | 1 | 972.0 *(cg)* | 978.7 | 964.6 | — | — | — | 0.2 | 258.4 | 256.0 |
| `n1_arm_b` | 1 | **323.0** *(cg)* | **326.8** | **166.3** | — | — | — | 120.5 | 20.5 | **0.01** |
| `n1_arm_ob_dynamic` | 1 | 790.2 *(FC PSS $\Delta$)* | 1,699.5 | 792.3 | 207.0 | 127.6 | 66.5 | 1,026.1 | 258.4 | 256.0 |
| `n1_arm_ob_baked_5a` | 1 | 577.8 *(FC PSS $\Delta$)* | 1,411.4 | 574.1 | 175.5 | 112.2 | 66.8 | 63.0 | **0.0** | **0.00** |
| `n1_arm_ob_plain` | 1 | 501.3 *(FC PSS $\Delta$)* | 564.9 | 998.3 *(tot)* | 218.2 | 135.4 | 71.1 | 64.3 | 38.1 | 0.00 |
| `n4_arm_a_vfs` | 4 | 7,988.3 *(cg)* | 8,019.4 | 4,066.2 | — | — | — | 25,757.5 | 1,034.9 | 1,024.0 |
| `n4_arm_a_ov2_tmpfs` | 4 | 3,879.7 *(cg)* | 3,638.2 | 3,841.3 | — | — | — | 0.9 | 1,034.5 | 1,024.0 |
| `n4_arm_b` | 4 | **1,490.4** *(cg)* | **1,498.4** | **697.8** | — | — | — | 479.7 | 81.4 | **0.04** |
| `n4_arm_ob_dynamic` | 4 | 3,037.5 *(FC PSS $\Delta$)* | 6,617.5 | 3,039.6 | 667.3 | 448.1 | 272.2 | 4,082.8 | 1,034.6 | 1,024.1 |
| `n4_arm_ob_baked_5a` | 4 | 2,106.4 *(FC PSS $\Delta$)* | 3,240.2 | 2,084.5 | 746.4 | 456.8 | 274.2 | 242.9 | **0.0** | **0.00** |
| `n4_arm_ob_plain` | 4 | 2,085.2 *(FC PSS $\Delta$)* | 2,361.4 | 2,572.7 *(tot)* | 857.6 | 565.6 | 285.1 | 257.2 | 0.3 | 0.00 |
| `n8_arm_a_vfs` | 8 | 15,978.2 *(cg)* | 15,969.1 | 8,079.8 | — | — | — | 51,515.0 | 2,073.1 | 2,048.1 |
| `n8_arm_a_ov2_tmpfs` | 8 | 7,760.9 *(cg)* | 7,023.6 | 7,679.5 | — | — | — | 1.8 | 2,071.9 | 2,048.1 |
| `n8_arm_b` | 8 | **3,263.5** *(cg)* | **3,337.1** | **1,389.0** | — | — | — | 957.0 | 162.7 | **0.07** |
| `n8_arm_ob_dynamic` | 8 | 5,957.1 *(FC PSS $\Delta$)* | 13,127.0 | 5,959.2 | 1,523.9 | 970.4 | 551.8 | 8,199.6 | 2,074.0 | 2,048.2 |
| `n8_arm_ob_baked_5a` | 8 | 4,142.7 *(FC PSS $\Delta$)* | 5,439.9 | 4,098.6 | 1,451.9 | 917.5 | 547.8 | 484.7 | **0.0** | **0.00** |
| `n8_arm_ob_plain` | 8 | 4,235.3 *(FC PSS $\Delta$)* | 4,826.0 | 4,717.8 *(tot)* | 1,605.7 | 1,093.8 | 569.6 | 514.2 | 0.6 | 0.00 |
| `n16_arm_a_vfs` | 16 | 31,907.8 *(cg)* | 32,050.5 | 16,051.1 | — | — | — | 103,031.0 | 4,215.4 | 4,096.2 |
| `n16_arm_a_ov2_tmpfs` | 16 | 15,654.7 *(cg)* | 15,652.2 | 15,417.2 | — | — | — | 3.6 | 4,165.8 | 4,096.1 |
| `n16_arm_b` | 16 | **6,769.3** *(cg)* | **6,802.9** | **2,824.1** | — | — | — | 1,913.6 | 325.3 | **0.14** |
| `n16_arm_ob_dynamic` | 16 | 11,701.2 *(FC PSS $\Delta$)* | 25,990.6 | 11,699.5 | 2,801.3 | 1,958.2 | 1,104.4 | 16,922.4 | 4,167.6 | 4,096.4 |
| `n16_arm_ob_baked_5a` | 16 | 8,145.5 *(FC PSS $\Delta$)* | 9,953.1 | 8,053.5 | 2,406.3 | 1,720.0 | 1,095.1 | 977.8 | **0.0** | **0.00** |
| `n16_arm_ob_plain` | 16 | 8,642.4 *(FC PSS $\Delta$)* | 9,819.7 | 9,127.2 *(tot)* | 3,592.3 | 2,285.6 | 1,138.7 | 1,072.6 | 1.2 | 0.00 |
| `n24_arm_b_density` | 24 | 10,426.5 *(cg)* | 10,490.5 | 4,421.7 | — | — | — | 2,870.5 | 487.9 | **0.21** |

### 3.3 Why DAMON + FPR `order=6` Cannot Eliminate $N\times$ Guest Page Cache in OverlayBD

At $N=16$, comparing immediate steady-state vs after 15 s idle under AgentENV v0.2.7's default `damon_reclaim.enabled=Y` + `page_reporting.page_reporting_order=6`:
- **Arm OB-Dynamic**: Firecracker PSS drops `12,148.8 → 11,703.3 MiB` (`-3.7%`), Guest `Cached` drops `2,974.5 → 2,801.3 MiB`, still retaining **`1,958.2 MiB` `Active(file)`** + `635.3 MiB` `Inactive(file)`.
- **Arm OB-Baked 5a**: Firecracker PSS drops `8,365.9 → 8,149.8 MiB` (`-2.6%`), Guest `Cached` drops `2,814.0 → 2,406.3 MiB`, still retaining **`1,720.0 MiB` `Active(file)`** + `483.5 MiB` `Inactive(file)`. Notice `Pss_File` is only `96.4 MiB` across 16 VMs (the small clean shared portion of the pre-baked memory snapshot), while **`Private_Dirty` is `8,053.5 MiB` (`503.3 MiB`/VM)** because every VM reads its service binaries, shared libraries, and Postgres/Redis data through `ublk -> virtio-blk -> guest ext4` into private anonymous guest RAM!
- **Arm OB-Plain**: Firecracker PSS $\Delta$ drops `11,029.1 → 8,642.4 MiB` (`-21.6%`, `9,131.5 MiB` total PSS), Guest `Cached` drops `4,736.2 → 3,592.3 MiB`, still retaining **`2,285.6 MiB` `Active(file)`** + `1,131.7 MiB` `Inactive(file)` across 4 mounted ext4 filesystems (`/`, `/mnt/compose_0..2`) per VM!
- **Arm B (`akernel-image-bridge`)**: Total active cgroup is **`6,769.3 MiB`** (`anon = 1,229.5 MiB`, `shmem = 1,594.6 MiB`, `file - shmem = 3,717.9 MiB` clean host page cache). Every sandbox shares a **single host ROFS page cache** via 9p directfs with zero guest kernel duplication.

---

## 4. Heterogeneous 4-Stack Combination Matrix (Sub-test 5b)

All three architectures ran the exact same 4 heterogeneous 3-service Compose stacks sharing **538 MiB** (`postgres:16-bookworm` + `redis:7.4-bookworm`) and varying only the 3rd web service (`nginx:1.27`, `nginx:1.26`, `nginx:1.25`, `httpd:2.4`):

| Architecture / Path | 4-Stack Persistent Image / Snapshot Footprint | Cross-Stack Dedup on Shared 538 MiB `{PG16, Redis7.4}` | Bake Time (s) | $N=4$ Fan-Out Wall (s) | $N=4$ Active Mem @15s (MiB) | 4× Live Snapshot Total (MiB) |
|---|---:|---|---:|---:|---:|---:|
| **Arm B (`akernel-image-bridge`)** | **1,676.0 MiB** *(7 unique unpacked ROFS mounts: PG16 446.5 + Redis 114.5 + 4 web 724.0 + DinD 390.9)* | **100% (Stored $1\times$)** | **0.0 s** | 27.03 *(cold 3rd)* / ~5.8 *(warm)* | **1,718.2** *(cg)* | **841.9** *(210.0–211.2 each; 0 ROFS seepage)* |
| **Arm OB-Baked 5b Path (i)** *(4 independent pre-baked snapshots)* | **7,036.0 MiB** *(3,276.5 MiB disk diff + 3,140.7 MiB mem across 4 snaps)* | **0% (`4/4` unique OverlayBD disk diff digests!)** | **106.7 s** *(25.8–27.2 s each)* | **2.85 s** | 2,295.4 *(FC PSS)* *(632.7 MiB guest cache)* | 7,036.0 *(baked templates)* |
| **Arm OB-Baked 5b Path (ii)** *(1 shared `{PG16, Redis7.4}` base + runtime 3rd pull)* | **5,793.5 MiB** *(1,789.0 MiB base + 4× 965–1,024 MiB child snaps)* | Base shared (`600.4 MiB` disk diff), but 3rd service pulled at runtime & baked into every child | 20.68 s *(base)* | **26.52 s** *(21.4–24.1 s pull, 274.9 MiB RX)* | 2,847.2 *(FC PSS imm)* | 5,793.5 *(+204–247 MiB disk $\Delta$ + 725–771 MiB mem $\Delta$/child)* |

### Layer-Level Proof of Ext4 LBA Coupling in Path (i)
Inspecting `snapshot-store/repository/catalog/records/*.json` across all four Path (i) baked snapshots confirms:
- All 4 snapshots share the exact same 16 read-only `docker:28.3.3-dind` base OverlayBD layers (`1,374.47 MiB`).
- However, the top writable OverlayBD disk diff layer containing `/var/lib/docker` has **4 completely distinct SHA-256 digests (`0%` cross-snapshot layer sharing)**:
  - `s1_nginx127`: `sha256:aea396dade42897...` (**`879.75 MiB`**) + mem **`775.07 MiB`** (`1,799.8 MiB` store $\Delta$)
  - `s2_nginx126`: `sha256:81435dc68159b6d...` (**`808.16 MiB`**) + mem **`775.14 MiB`** (`1,799.6 MiB` store $\Delta$)
  - `s3_nginx125`: `sha256:929823aa744082a...` (**`807.39 MiB`**) + mem **`792.76 MiB`** (`1,614.3 MiB` store $\Delta$)
  - `s4_httpd24`: `sha256:5f9dd781e162e10...` (**`781.16 MiB`**) + mem **`797.71 MiB`** (`1,822.3 MiB` store $\Delta$)
- Because ext4 allocates blocks into a single writable block device per VM, the identical 538 MiB of `postgres:16` + `redis:7.4` is physically entangled at LBA granularity with stack-specific writes and metadata, preventing OverlayBD layer-level sharing across combinations.

---

## 5. Live Checkpoint / Restore Comparison ($N = 1$, Local XFS)

Every live C/R arm populated pre-checkpoint state into PostgreSQL (`cr_verify(1, 'pre_cr_commit')`), Redis (`cr_key=pre_cr_val`), and Nginx's container writable layer (`/usr/share/nginx/html/cr.txt = 'pre_cr_web'`), captured a live snapshot, deleted the source sandbox, restored into a fresh sandbox without restarting `dockerd` or containers, and verified PID continuity, pre-CR reads, post-CR writes, and `docker run`.

| Arm | Snapshot Time (s) | Restore Time (s) | Total Checkpoint / Store $\Delta$ (MiB) | Memory Layer / `pages.img` (MiB) | Disk Diff / Meta (MiB) | PID Continuity | Post-Restore R/W + `docker run` |
|---|---:|---:|---:|---:|---:|---|---|
| **Arm B (`akernel-image-bridge`)** | **0.43** | 0.51 | **208.6** | **205.0** | **3.5** *(ckpt.img; 0 ROFS)* | **6/6** *(+bridge)* | **PASS** |
| **Arm A-ov2-tmpfs** | 0.79 | 1.10 | 848.2 | 840.3 *(tmpfs in pages)* | 7.8 | **5/5** | **PASS** |
| **Arm A-vfs** | 14.48 | 12.15 | 6,568.0 | 6,507.5 | 60.3 | **5/5** | **PASS** |
| **Arm OB-Dynamic** | 2.53 | **0.06** RPC / **0.12** ready | **1,995.4** *(9.56× Arm B)* | **970.6** | **849.6** *(723 MiB imgs in upper.data!)* | **5/5** | **PASS** |
| **Arm OB-Baked 5a** *(tmpl + child $\Delta$)* | 1.09 *(child $\Delta$)* | — | 1,954.8 tmpl + **625.4** $\Delta$ | 790.1 tmpl + **562.4** $\Delta$ | 818.5 tmpl + **46.9** $\Delta$ | — | PASS |
| **Arm OB-Plain** *(4 drives)* | 1.38 | — | **3,177.7** *(15.2× Arm B)* | **745.7** | 50.5 rootfs + 3 attached OverlayBD drives | — | PASS |

> **Key C/R Finding**: While Firecracker's lazy-paged restore is fastest (`0.06 s` RPC / `0.12 s` ready), **Arm B produces 9.56× smaller snapshots than Arm OB-Dynamic (`208.6` vs `1,995.4 MiB`) and 3.0× smaller full snapshots than even Arm OB-Baked 5a's incremental child delta (`625.4 MiB`)**, because Arm B never lets read-only image layers seep into writable storage or duplicated guest page cache.  
> *(Methodological note on `pids_match` in raw JSON: For `Arm A-vfs` and `Arm A-ov2-tmpfs`, `pgrep -f akernel-image-bridge` matched the probe subshell itself; all 5 real daemons `dockerd`, `containerd`, `postgres`, `redis-server`, `nginx` preserved 5/5 identical PIDs before and after restore, and Arm B preserved 6/6 including `akernel-image-bridge`.)*

---

## 6. Offline Egress, Credential Isolation & `plain-snapshotter` Semantic Boundaries

1. **AKernel `NetworkPolicy.block()` & Zero-Credential Boundary**:
   - **Arm A Offline Pull**: Fails (`rc=130`, 20 s timeout stalling on `db/cache/web Pulling`).
   - **Arm B Offline Compose**: Outbound HTTPS to `mirror.gcr.io/v2/` verified blocked (`URLError: [Errno -3] Try again`), `/root/.docker/config.json` verified absent (`NO_DOCKER_CREDS`), and `docker compose up -d --pull never --wait` succeeded in **`3.00 s`** with 100% functional pass and only **`9,041 B`** execd control RX.
   - **Private HK ACR Note**: `BareMetal-hk` does not hold valid HK ACR VPC pull credentials for `ling-swe-acr-registry-vpc` (local `.ACR.env` returned `401 Unauthorized`), so private ACR ROFS authentication was not re-executed on `BareMetal-hk` (previously verified on HK ACK cluster in Item #104).
2. **AgentENV `OB-Dynamic` Credential Boundary**:
   - Inside the Firecracker VM, `/root/.docker/config.json` is absent (`NO_CREDS`); pulling any private image requires injecting registry credentials into the guest VM and allowing guest egress. *(Honest probe note: passing `"network": {"allowInternetAccess": false}` to `POST /sandboxes-cold` was ignored by AgentENV v0.2.7's schema — which uses `denyOut` — so the 20 s probe began downloading `109.7 MiB` before `timeout 20` terminated it.)*
3. **AgentENV `OB-Plain` (`plain-snapshotter`) Semantic Probe**:
   - Verified `docker info --format '{{.Driver}}'` = `plain`, with 4 separate virtio-blk ext4 drives mounted inside each VM (`vdb` `/` + `/var/lib/docker`, `vdc` `/mnt/compose_0`, `vdd` `/mnt/compose_1`, `vde` `/mnt/compose_2`), bind-mounted directly into `/var/lib/docker/rootfs/plain/<id>`.
   - Per `AgentENV-0.2.7/images/compose/plain-snapshotter/README.md` and `docs/src/concepts/sandboxes/starting.md`: containers write directly onto the mounted service drive without overlay isolation (`scale > 1` / `deploy.replicas > 1` is rejected by `aenv-compose-plan`, and multiple containers sharing a service image mutate the same directory). Although `docker pull alpine:3.20` downloaded blobs cleanly (`rc=0`), `plain-snapshotter` does not provide standard multi-layer overlay container isolation, unlike `akernel-image-bridge` which retains full standard overlayfs container isolation (`docker run`, `scale > 1`, ephemeral writable layers) on top of immutable shared host ROFS.

---

## 7. Cleanup & Secondary Coexistence Verification (`BareMetal-hk`)

Completed at `2026-12-16 21:25:40 CST` (full log in [phase4_cleanup_verification.log](file:///home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/logs/phase4_cleanup_verification.log)):
- **Containers**: `akpaper-bob-akernel` and `akpaper-bob-aenv` stopped and removed; host `docker ps -a` shows **0 containers**.
- **Networks & Images**: `akpaper-bob-ak` and `akpaper-bob-ob` removed; imported `akpaper-bob-all-in-one:4e4e789d` removed; pre-existing images (`ghcr.io/kvcache-ai/aenv-server:v0.2.7`, `gvisor-as-eval:noble`, `ubuntu:24.04`) untouched.
- **Directory & Secrets**: `/mnt/sched-xfs/akernel-paper-bridge-ob/` completely deleted (`exists=NO`).
- **Kernel Devices**: `/dev/ublkc*` count returned to exact pre-experiment baseline **`130 == 130`** (`diff -u` empty: `UBLK_EXACT_MATCH_OK`); `/dev/loop*` retains the exact 4 pre-existing `akcr` loop devices untouched.
- **Coexisting Services**: `akcr-two-vm` (`akcr-vm1/2`, `redis-server`, `versitygw`), `akcr-isolated-pod-20261210` (7 containers), and `/mnt/sched-xfs/akernel-paper-tb21` verified 100% untouched.

---

## 8. Archived Artifacts (Zero Secrets)

All scripts, Compose definitions, raw JSON telemetry, aggregated CSVs, and coexistence logs are archived locally under `/home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/`:
- [report.md](file:///home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/report.md) — This report
- [scripts/run_akernel_suite.py](file:///home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/scripts/run_akernel_suite.py) — AKernel standalone 3-arm + C/R + boundary + heterogeneous 5b driver
- [scripts/run_aenv_suite.py](file:///home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/scripts/run_aenv_suite.py) — AgentENV v0.2.7 `OB-Dynamic`, `OB-Baked 5a/5b`, and bonus `OB-Plain` driver
- [scripts/summarize.py](file:///home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/scripts/summarize.py) — Reproducible CSV aggregator
- [raw/summary_batches.csv](file:///home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/raw/summary_batches.csv) & [raw/summary_cr.csv](file:///home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/raw/summary_cr.csv) — Aggregated tables across all 6 arms
- `raw/akernel/*.json` & `raw/aenv/*.json` — Complete raw host/guest/snapshot telemetry
- `compose/` — Primary, cold-node, and 4 heterogeneous 5b Compose stacks
- [logs/phase0_coexistence_baseline.log](file:///home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/logs/phase0_coexistence_baseline.log) & [logs/phase4_cleanup_verification.log](file:///home/keyang/AKernelPaper/experiments/image-bridge-vs-overlaybd-bm/logs/phase4_cleanup_verification.log) — Before/after coexistence audit logs
