# AKernel `image-bridge` 论文 Insight 提炼与 OverlayBD（DSec / AgentENV）架构局限深度分析

> **文档日期**：2026-12-16（UTC `2026-12-16T09:25:00Z`）  
> **论文主线定位**：如何让 Agent 更好地用云（*From Computer Use to Datacenter Use*）  
> **主要参考来源**：
> - 历史工程复盘会话：`01a273e6-c585-73e2-813b-c61a90069805`（AKernel 内部 Registry、`registry-retention` 与 `akernel-image-bridge`）
> - DeepSeek DSec 论文：`dsec.pdf`（*DeepSeek Elastic Compute*, arXiv:2609.22978v1, 2026-09-19，本地路径 `/home/keyang/AKernelPaper/RefPapers/dsec.pdf`）
> - AgentENV 开源源码：`kvcache-ai/AgentENV` `v0.2.7`（本地路径 `/home/keyang/AKernelWorkspace/.build/hk-fourway-20261211/agentenv/AgentENV-0.2.7/`）
> - AKernel 源码：`inclusionAI/AKernel`（`develop` `bb98e0e1`，`builder/image-bridge/`、`builder/managed-docker/`、`sdk/python/akernel_sdk/_image_bridge_guest.py`、`sdk/python/akernel_sdk/_docker_runtime.py`）与 `inclusionAI/sandboxd`（`internal/server/managed_runtime.go`）
> - OverlayBD / DADI 原始论文：H. Li et al., *DADI: Block-Level Image Service for Agile and Elastic Application Deployment*, USENIX ATC '20, pp. 727–740.

---

## 一、核心定位：会话 `01a273e6` 内容在“Agent 用云”论文中的分层取舍

在 **“如何让 Agent 更好地用云（From Computer Use to Datacenter Use）”** 这一主线下，核心系统张力是：
> **Agent 需要保留熟悉的“单机开发体验”（有状态环境、随时从 `Dockerfile` 构建、在沙箱内直接跑 `docker compose up` 多服务栈、原子地 `fork` / `checkpoint` / `restore`），而云平台必须维持数据中心级的跨租户共享、资源弹性、安全凭证隔离与紧凑快照。**

会话 `01a273e6` 包含三块工程实现，按学术价值与论文定位必须明确分层，切忌混为一谈：

| 内容模块 | 是否适合作为论文 Insight | 建议归属章节与定位 |
|---|---|---|
| **1. `akernel-image-bridge`（跨沙箱边界的嵌套容器镜像桥接）** | **适合（强机制级 Insight）** | **§5 Design（`APlane` 状态平面 / 分层物化）+ §9 Related Work**。与“gVisor vs MicroVM 内存弹性”构成完美对称母题：**隔离边界（VM 边界 / DinD 边界）会击穿宿主级共享与回收平面，云 OS 必须以标准接口穿透边界保持状态统一。** |
| **2. 临时镜像高换手与快照引用耦合**（香港现网写入 6.4 GiB/min、120 GiB 1 天写满 / 1 TiB 2 天告急，同时 118 份快照锁根镜像） | **“现象”适合；“A/B 双仓轮转 GC”不适合** | **现象放 §3 Real Workloads 或 §6 Production Experience**：证明 Agent 自主用云将传统 CI/CD 低频静态镜像转化为高频生成的临时态，且与长寿命快照/运行沙箱强耦合，必须纳入 `APlane` 引用计数生命周期。**A/B 双仓轮转**只是绕开 CNCF Distribution 离线停写 GC 的工程权宜之计，不作为算法创新。 |
| **3. 集群内自建 CNCF Distribution + BuildKit Nydus + Dragonfly 替代 ACR** | **不适合** | 标准云原生工程实践，仅在 **§6 Implementation** 中用 1–2 句交代（支撑在线 `Dockerfile` 一步导出 Nydus OCI 而不受外部仓库限流）。 |

---

## 二、`akernel-image-bridge` 的核心机制与“Agent 用云”价值

在 SWE / Harbor / 数据合成等多服务任务中，Agent 需要在单沙箱内运行 `Dockerfile` 构建与 `docker compose`（如 Web + Postgres + Redis）。若要求 Agent 直接操作 Kubernetes Deployment/Service/Secret/PVC，接口过重、暴露集群拓扑且丧失原子 `fork`/C/R 语义；若仅提供朴素 Docker-in-Docker（DinD），沙箱边界又会彻底切断宿主层的 Nydus/Dragonfly/ROFS 共享。

AKernel 通过 **`akernel-image-bridge`** 在**零修改 Docker 和 containerd 上游源码**的前提下穿透该边界：

1. **宿主侧共享投影与动态传播**（`sandboxd/internal/server/managed_runtime.go:313-325, 371-386`）：
   - 宿主 `sandboxd` 为每个受管沙箱建立 collection 目录并设为 **`MS_SHARED`**，再以只读 **`rbind`** 挂载至沙箱内 `/opt/akernel-images`。
   - 节点镜像服务通过 `sandboxd /oci_mount` 准备节点级共享的 Nydus/EROFS ROFS，并动态挂入 `collection/<digest>`；由于 `MS_SHARED` 传播语义，**沙箱运行期间 BuildKit 新构建出的镜像无需重启沙箱即可立即可见**。
   - 沙箱内可写快照目录 `/var/lib/akernel-image-snapshots` 显式配置为独立受限的 **`fileBackedTmpfsMounts`**。
2. **标准 containerd Proxy Snapshotter + 元数据零拷贝注册**（`builder/image-bridge/main.go:94-158, 289-342`，`sdk/python/akernel_sdk/_image_bridge_guest.py:145-242`，`builder/managed-docker/compose.py:618-659`）：
   - 内层 `dockerd` 启用 `"features": {"containerd-snapshotter": true}` 与 `"storage-driver": "akernel"`，通过 Unix Socket 对接 `akernel-image-bridge`（标准 containerd Snapshotter gRPC 插件）。
   - `akernel-image-bridge --mode register` **仅向内层 containerd content store 写入 OCI manifest/config 元数据**并按 ChainID 提交指向 `/opt/akernel-images/<digest>` 的只读 snapshot，完全跳过层 tarball 传输与解压。
   - 插件包装 overlayfs：`lowerdir` 以 `MS_BIND|MS_RDONLY` 指向宿主只读 ROFS，强制检查 `ST_RDONLY` 与只读白名单 `plan.json`（`/opt/akernel-images/.metadata/plan.json`），对未登记的原生拉取执行 **fail-closed 拒绝**（`main.go:103-105`），业务沙箱无需持有底层 Registry 凭证。
3. **跨嵌套保住 `APlane` 的 RO/RW 分离与轻量 C/R**：
   - 只读镜像层始终保留在节点共享 ROFS 外挂引用中，仅将可写层与轻量 `managed-runtime.json` / `mounted-seeds.json` 纳入快照生命周期，避免数 GB 不可变容器镜像污染沙箱 RWFS 快照。

---

## 三、深度论证：为什么 DSec 与 AgentENV 的 OverlayBD 解决不了这个问题？

### 3.1 事实核验：DSec 与 AgentENV 共用同一套 Rust OverlayBD + `ublk` 块存储栈

1. **源码同源性**（`dsec.pdf` §7, p. 20）：
   > *“We use the Rust port of OverlayBD, to which we contributed, together with our Rust userspace library for ublk to form the on-demand block-storage path for Firecracker microVMs described in §5.3. ... These storage components have been open sourced at `https://github.com/kvcache-ai/AgentENV/tree/main/storage/overlaybd`.”*
2. **DSec 的分层分裂与自白**（`dsec.pdf` §5.1–§5.3, pp. 14–17）：
   - DSec 在 §4.2 / §5.1 指出，将 Base + Workspace + Toolkit 融合成单一镜像会导致 $O(m \cdot N)$ 重建爆炸，因此对**外层容器**与 **MicroVM 只读层**都采用 **EROFS + `overlayfs`**（MicroVM 经 `virtio-pmem` DAX；外层容器修改了 30 行 Moby `dockerd` 源码动态插入 EROFS lowerdir）。
   - 但在 **Docker-in-microVM** 场景，DSec 在 §5.3（p. 16）明确承认 EROFS/overlayfs 路径失效，被迫退回 OverlayBD 整盘方案：
     > *“The container-style EROFS/overlayfs stack does not meet all microVM filesystem compatibility requirements. For example, **Docker’s `overlay2` driver cannot use an `overlayfs`-backed data directory.** An alternative would be to export the host-mounted filesystem to the guest via `virtio-fs`, but our Firecracker backend does not support this interface... **OverlayBD serves writable ext4 disks, including a separate disk mounted directly at Docker’s data root for Docker-in-microVM workloads.**”*
3. **AgentENV 的全块化架构**（`AgentENV-0.2.7`）：
   - `docs/src/internals/architecture.md`：Firecracker MicroVM 的 rootfs（`/dev/vda`）、额外数据盘（`/dev/vdc..=/dev/vdz`）以及内存快照均通过 `uvm-ublk-daemon` 暴露为 OverlayBD（LSMT + `ext4`）块设备。
   - `crates/aenv/src/commands/` 与 `src/`：**未实现 `virtio-pmem`，也无面向沙箱内 Docker/Compose 的镜像桥接机制**；`aenv build`（`docs/src/internals/buildkit-template-builds.md`）仅用于在临时 BuildKit VM 内构建单一外层模板镜像。

---

### 3.2 五大根本局限（抽象层错配：块设备 LBA vs 文件/OCI Snapshotter）

> **核心根因**：OverlayBD 工作在**块设备抽象层**（LSMT 块映射 + 单一 `ext4` 文件系统布局），而嵌套容器镜像共享与动态组合工作在**文件/OCI Snapshotter 抽象层**。宿主机透过 `ublk` 看到的只是 `/var/lib/docker` 这块虚拟盘上不透明的磁盘块，宿主状态共享平面在 VM 块边界处被硬截断。

#### 局限 1：块布局强耦合父层 → 只能离线烘焙整盘 `/var/lib/docker`，无法跨任务去重与任意组合
- **源码证据**：在 `AgentENV-0.2.7/src/image/oci_image.rs:279-286, 498-627` 与 `storage/overlaybd/src/tools/oci.rs:101-246` 中，标准 OCI tar 层转 OverlayBD 必须先 `mkfs.ext4` 再按层序串行执行 `overlaybd-apply`，其缓存键 `LayerConversionKey` 强绑定 `(source_layer_digest, converter_id, virtual_size_gib, mkfs, parent_commit_digest, expected_layer_uuid)`。
- **架构后果**：
  - **跨任务零共享**：DSec 将 `/var/lib/docker` 挂成一块 OverlayBD `ext4` 盘（并通过 §6.1 `pack_diff` 烘焙），仅对**完全相同的预烘焙任务快照**有效。当任务 A 组合 `{postgres:16, redis:7, app-A}` 而任务 B 组合 `{postgres:16, redis:7, app-B}` 时，两份 `/var/lib/docker` 盘中 `postgres:16` 位于不同 ext4 inode 与 LBA 偏移，**块级完全无法去重**，重新跌回 DSec §4.2 自己批判的 $O(m \cdot N)$ 组合维护爆炸。
  - **运行期拉新镜像击穿按需加载并污染快照**：若沙箱内 `dockerd` 在运行期拉取或构建任何未预烘焙进 `/var/lib/docker` 的镜像，所有数据被解压并作为脏 ext4 块写入该沙箱私有的 OverlayBD `upper.data`——$N$ 个沙箱产生 $N\times$ 网络流量、解压 CPU 与磁盘膨胀；一旦执行 `create_snapshot_and_restack()`（AgentENV）或 `pack_diff`（DSec），**数 GB 只读镜像字节被永久封进增量快照**，RO/RW 分离失效。

#### 局限 2：即使尝试“每内层镜像一块独立 OverlayBD 只读盘”，VM 块模型与内层 Docker 仍四面碰壁
针对“能否将每个 Compose 服务镜像做成独立 OverlayBD 盘挂入 Firecracker”这一反问，论文与源码证明其面临四重硬障碍：
1. **静态块设备槽上限，不支持运行期无限动态注入**：AgentENV 中 Firecracker 额外块盘硬上限为 `/dev/vdc..=/dev/vdz`（`src/sandbox/firecracker/config.rs:623-629`），且快照恢复出的 VM 只能绑定启动前预留的占位槽 `volume_drive_slots`（`LaunchSlot`，`src/sandbox/firecracker/sandbox.rs:643-716, 1843-1905`）。即便开启 Firecracker 上游新引入的 PCIe hotplug（`--enable-pci` + `pcie_hotplug_ports`），槽数仍须启动前静态固定。AKernel 仅需单个 `MS_SHARED` + RO `rbind` 挂载点即可向活沙箱动态投影任意数量的新建镜像。
2. **缺少容器运行时语义桥接**：即使将 `/dev/vdX` 挂成目录，内层 `dockerd`/`containerd` 仍不识别其为已就绪 OCI 镜像，必须额外构建类似 `akernel-image-bridge` 的元数据注册与 proxy snapshotter 机制。
3. **Guest 私有页缓存 $N\times$ 重复放大**：OverlayBD 经 `ublk` → `virtio-blk` 走 guest `ext4` buffered page cache，并发 $N$ 个 VM 读同一只读服务镜像将在各自 `guest_mem` 内复制 $N$ 份页缓存。DSec §5.2（p. 15）已明确指出 `virtio-pmem` DAX **仅适用于静态只读 EROFS**，且带来 `1/64` 盘容量的常驻 `struct page` 内存税（128 GB 盘耗 2 GB guest RAM）以及 **+56.2%** 瞬态冷读峰值 CPU（26.5% → 41.4%）；AgentENV 则根本未支持 `virtio-pmem`。AKernel 共享宿主 Nydus/EROFS 页缓存（全节点 1×），无上述两项税负。
4. **块级 ext4 元数据引发远程 I/O 与只读挂载脆弱性**：DSec §5.3（p. 16）明确承认 *“Unlike the multi-device EROFS path, ext4 metadata remains embedded in the block image, so metadata reads can trigger remote I/O”*（迫使 `ublk` 以 256 KiB chunk 拉取并维护 L2 缓存）；同时 AgentENV `src/sandbox/guest_volumes.rs:31-36` 显示，挂载崩溃一致的只读 OverlayBD `ext4` 快照必须追加 `ro,noload` 规避脏 journal 重放失败。

#### 局限 3：Agent 动态 `Dockerfile` 构建链路存在串行转码税
- AgentENV 的 `aenv build`（`docs/src/internals/buildkit-template-builds.md:41-48`、`src/image/oci_image.rs:12-13, 608-627`）在 BuildKit 构建完成后，必须将 OCI tar 层拉出并**按层序串行调用 `overlaybd-create` / `overlaybd-apply`（zstd 层甚至需经 `zstd -d` 管道绕行，`tools/oci.rs:121-155`） / `overlaybd-commit`** 重建 ext4 块映像，且产物只能作为外层 VM 模板重启，无法喂给运行中的多容器沙箱。
- AKernel 通过 BuildKit 原生 Nydus exporter 一步导出 Nydus OCI，零二次 ext4 转换，外层沙箱与内层 Compose 复用完全一致的镜像格式与 Dragonfly P2P 分发链路。

#### 局限 4：多租户信任边界与仓库凭证泄露面
- 在 DSec/AgentENV 的 `/var/lib/docker` 块盘模式下，若运行期需拉取私有镜像，凭证必须置于不可信沙箱内部；而 DSec §6.4（pp. 18–19）已记录 Agent 在沙箱内主动扫描端口、镜像源与本地代理以寻找答案或旁路控制。
- AKernel `image-bridge` 将拉取链路与仓库凭证严格留在受信任宿主侧，沙箱内仅暴露 `ST_RDONLY` 白名单挂载并对未登记拉取 fail-closed。

---

### 3.3 系统化对比总表

| 对比维度 | DSec（Firecracker + EROFS/pmem + OverlayBD） | AgentENV（Firecracker + 全 OverlayBD/ublk） | AKernel（gVisor + Nydus/EROFS + `image-bridge`） |
|---|---|---|---|
| **嵌套 Docker / Compose 实现** | 单独挂载 OverlayBD 可写 ext4 盘至 `/var/lib/docker`（`dsec.pdf` §5.3） | 无原生内层镜像桥接；DinD 落入私有可写 ext4 | 宿主共享 ROFS 经 `MS_SHARED` RO `rbind` + 零改动 containerd proxy snapshotter 投影进内层 `dockerd` |
| **跨任务内层镜像去重 / 任意组合** | ❌ 仅限同份预烘焙 `/var/lib/docker` 快照；异构组合因 ext4 LBA 不同无法共享 | ❌ `LayerConversionKey` 绑定父层 ext4 块布局与盘容 | ✅ 按 content digest 独立挂载，任意 Compose 组合实现节点级 1× 共享 |
| **运行期新构建 / 新拉取镜像** | 写入私有 OverlayBD `upper` → $N\times$ 重复拉取解压，污染 `pack_diff` 快照 | `aenv build` 串行转码仅产出单外层 VM 模板，无法动态投影至活沙箱 | ✅ BuildKit 一步导出 Nydus OCI，运行期动态投影进活沙箱，不重启、不污染 RWFS 快照 |
| **并发内层只读层内存共享** | `/var/lib/docker` 走 `ublk`/`virtio-blk` → 每 VM 私有 guest page cache 重复 | 无 `virtio-pmem`，全走 `virtio-blk` → 每 VM 私有 guest page cache 重复 | ✅ 节点级共享宿主页缓存（1×），无 `1/64` `struct page` 税与 DAX +56.2% 峰值 CPU |
| **外/内层存储统一与源码侵入** | 割裂：外层改 `dockerd` 30 行 + EROFS；MicroVM 混用 EROFS+pmem 与 OverlayBD+ublk | 统一块设备，但所有标准 OCI 需串行转码为 OverlayBD ext4 | ✅ 外层与内层统一 Nydus + Dragonfly，**零修改 Docker / containerd 上游** |
| **仓库凭证信任边界** | 运行期拉私有镜像需沙箱内持凭证 | 同左 | ✅ 凭证隔离于受信任宿主，沙箱内 `ST_RDONLY` 白名单 + fail-closed |

---

## 四、公平边界声明（避免论文立论出现稻草人靶子）

论文写作中应明确承认 OverlayBD + MicroVM 的真实优势域，以凸显架构分工而非绝对替代：
1. **OverlayBD 的主场**：单 MicroVM 内大体积可变 `ext4` 工作盘（规避大文件 overlayfs copy-up）、同快照高扇出（AgentENV 共享只读 `ublk` 内存设备 + `MAP_PRIVATE` COW），以及需要完整原生 Linux 内核/netfilter 语义的嵌套容器负载。
2. **AKernel `image-bridge` 的当前边界（待实测核验）**：当前源码限定 `linux/amd64` `runsc`（gVisor）且内层 `dockerd` 使用 `--iptables=false --userland-proxy=true`；对内层“运行中容器进程树活体 C/R”与“仅保可写层 + 重连恢复”的实际边界需以实测为准，不作过度宣称。

---

## 五、论文嵌入建议与待补实验

### 5.1 论文叙事闭环（统一到“让 Agent 更好地用云”）
- **§2 Background / §9 Related Work**：引用 DSec §5.1–§5.3 的设计分裂与 AgentENV 源码，明确区分**块级按需加载（OverlayBD）**与**跨嵌套边界的文件/镜像状态平面（AKernel `APlane` + `image-bridge`）**解决的根本问题不同。
- **§3 Real Workloads / §6 Production Experience**：补充香港现网动态构建写爆（6.4 GiB/min、118 份快照锁根镜像）案例，论证 Agent 云中“不可变镜像”本身已演变为高频动态临时状态，必须纳入与 AProc/Checkpoint 联动的引用生命周期。
- **§5 Design**：将 `image-bridge` 与“gVisor 内存弹性（穿透 VM 内存黑盒）”并列为 AKernel **“隔离执行，穿透共享/可回收状态平面”**原则在存储/嵌套维度与内存维度的对称体现。

### 5.2 待补对照实验（`BareMetal-hk`）
在 `BareMetal-hk` 上选取真实多服务 Docker Compose 场景（并发 $N = 16 / 32$），对比 **原生 DinD / OverlayBD `/var/lib/docker` 块盘模式** vs **`akernel-image-bridge`**：
1. 首次可用时间（TTFA / `compose up` 就绪延迟）；
2. 集群入口与节点总网络拉取字节数；
3. 节点总内存（含 guest page cache vs 宿主页缓存）与磁盘写入量；
4. 沙箱 Checkpoint 体积与耗时（量化验证不可变镜像层是否泄漏进 RWFS 快照）。

---

## 六、2026-12-16 裸机六臂实测补充与 AgentENV v0.2.7 `plain-snapshotter` 勘误

在随后的 `BareMetal-hk` 实测（详见同目录 [`20261216T133200Z-akernel-image-bridge-vs-overlaybd-baremetal-sixarm-benchmark-report.md`](./20261216T133200Z-akernel-image-bridge-vs-overlaybd-baremetal-sixarm-benchmark-report.md)）中，核验并补充两项重要一手事实：
1. **勘误（AgentENV v0.2.7 原生 Compose 支持）**：前文表 3.3 称 AgentENV v0.2.7 无原生 Compose 支持，经核查其官方发布包与 `images/compose/plain-snapshotter` 确认，**AgentENV v0.2.7 实际内置了 `aenv compose up`（`aenv-compose-plan` + `plain-snapshotter`）**——它为每个 Compose 服务挂载一块独立可写 OverlayBD ext4 `ublk` 盘（`/dev/vdc..vde` -> `/mnt/compose_0..2`）并直接 bind-mount 进 `/var/lib/docker/rootfs/plain/<id>`。但实测（作为 Bonus Arm `OB-Plain`）证实，该方案**放弃了标准 overlayfs 隔离**（拒绝 `scale > 1` / 同镜像多容器互写污染），且在 $N=16$ 下反而将不可回收 `Private_Dirty` 内存推高至 **9,127.2 MiB（AKernel `image-bridge` 2,824.1 MiB 的 3.23×）**、客体重复页缓存扩大至 **3,592.3 MiB（224.5 MiB/VM，已计入 15 s DAMON+FPR6 回收）**、消耗 **64 块 `ublk` 设备（4 块/VM）**，并将单次活体快照膨胀至 **3,177.7 MiB（AKernel 208.6 MiB 的 15.2×）**。
2. **实证确认（AKernel 活体 C/R 与异构 5b 零去重）**：在 HK ACK（`789b8d8`）与 `BareMetal-hk` 六臂全对齐实测中，均证实 `akernel-image-bridge` 支持 **6/6 活体原位 PID 进程树 C/R**（`0.43 s` 快照 / `0.51 s` 恢复 / `208.6 MiB`），且在 4 组异构 Compose 矩阵（5b）中，OverlayBD 逐组预烘焙产生 **4/4 互异 disk diff SHA-256（0% 跨任务去重，7,036.0 MiB）**，与前文 §3.2 理论预测完全吻合。
