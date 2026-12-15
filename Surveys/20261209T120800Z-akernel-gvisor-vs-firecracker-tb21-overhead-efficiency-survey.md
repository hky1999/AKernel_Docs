# AKernel gVisor vs Firecracker：LLM Benchmark（TB2.1）开销、资源效率与选型调研报告

> **归档时间**：2026-12-09  
> **证据范围**：基于 `/home/keyang/AKernelWorkspace` 下 2026-07 至 2026-12 的既有 BareMetal-hk 隔离实测数据、专项调研与 `sandboxd` / Harbor 源码机制（含 `BareMetal-hk` 远端历史结果只读核查），由两份专项调研融合去重整理而成。  
> **执行摘要**：TB2.1 等真实 LLM Agent Benchmark 是典型的**极低平均 CPU（100 并发仅占 3.4–9.1 核，单沙箱 92%–96% 墙钟空闲等 LLM）+ 内存主导成本**负载。在**常规冷启运行 TB2.1（无论是否开在线 Checkpoint）**时，**AKernel gVisor 整体更节约资源、单机并发密度更高**（单实例非文件常驻内存折合 ~130–173 MiB，比 Firecracker 的 ~267–296 MiB 省 40%–50%，总内存峰值低 22%–36%、内存积分低 18%–80%，且当前正式版在线 Checkpoint 明显更快、写盘少 3×），代价是多消耗 +22%–90% 的 CPU 且在 2 GiB 紧配额下需补齐 Sentry headroom 防 OOM；在**同快照高扇出（Fork/Restore、RL Rollout、树搜索）**场景下，**Firecracker 凭借 `MAP_PRIVATE` 物理页共享实现压倒性反超**（100-child 全读 PSS 增量仅 1.12 GiB vs gVisor 31.36 GiB，省 96%，且 CPU 省 18%–47%）；而在**高 CPU 密度 / 低等待压测或强内核兼容/DinD C/R**场景下，**Firecracker 更具优势**。文末汇总了 6 项当前数据缺口、8 组现成压测脚本路径与可落地的三阶段同口径压测方案。

---

## 一、执行摘要与核心结论

**哪个 Runtime 更节约资源？**不能脱离负载形态一概而论，取决于**是否共享父快照**以及**宿主机瓶颈在内存还是 CPU**。对 TB2.1 等 LLM Agent Benchmark，按三种典型使用形态可给出明确工程结论：

| 使用形态 | 更优 / 更省资源方 | 核心实测差异（BareMetal-hk 128 vCPU / 251 GiB RAM / XFS `reflink=1`） | 底层机制与工程要点 |
|---|---|---|---|
| **1. 常规冷启跑 TB2.1（不开启 Checkpoint）** | **综合机器成本与单机密度：gVisor 更省**；CPU 极端受限选 FC | 端到端墙钟几乎持平（OpenSSL c=100：**330.3 s vs 335.6 s**；BN c=100：**1,917.4 s vs 1,881.5 s**）。100 并发全程仅用 **3.4–7.9 核**（CPU 利用率 3%–6%），但 gVisor **容器内存峰低 22%–36%**、**总内存积分（`GiB·h`）低 18%–45%**；代价是 gVisor **累计 CPU 高 +22%–90%** | 单沙箱 **92%–96%** 时间在等 LLM/网络，常规 1:2/1:4 核存比机型上**内存是第一瓶颈**。gVisor 进程退出可 `fallocate` 打洞还页且共享宿主 EROFS 缓存；FC 无 `virtio-balloon FPR` 导致高水位锁定。gVisor 需补齐 ~256 MiB Sentry headroom 防紧配额 OOM |
| **2. 常规冷启 + 每轮在线 Checkpoint（LLM 边界保存）** | **当前正式版：gVisor 显著更优且更省**；升级 FC 8 槽后延迟差距大幅收窄，但内存与短链写盘仍 gVisor 更轻 | OpenSSL c=100：后续 Native RPC P95 **2.864 s vs 67.778 s**（gVisor 快 23.7×）；整批 CLI **337.8 s vs 680.8 s**（FC 翻倍 +103%）；整批写盘 **80.8 GiB vs 251.5 GiB**（FC 为 3.1×）；总内存积分 **6.18 vs 29.33 GiB·h**（gVisor 省 ~79%），FC 峰值逼近 224 GiB 容器上限 | FC 正式版主瓶颈是管理面公共槽位=1（独立消融放开至 8/32 槽后第 4 轮 P95 由 **41.706 s → 7.439 / 4.741 s**，降 82%–89%，PR #106/#113 待合入）。但在 128 代超长串行链中，FC 凭借父代 RAM reflink + 增量覆盖反超 gVisor |
| **3. 同快照多 Child 扇出（Fork / Restore、RL Rollout、树搜索）** | **Firecracker 压倒性更优且更省**（内存与 CPU 双赢） | 100-child 热恢复全读后进程 PSS 增量：FC **1.124 GiB** vs gVisor **31.356 GiB**（**差 28 倍，省 96%**）；写 64 MiB/child 后 FC 仅 **7.296 GiB** vs gVisor **31.109 GiB**。1 路就绪 FC **40.3 ms** vs gVisor **484.5 ms**；100 路首 8 MiB 工作：FC 8/32 槽 **953.5 / 860.1 ms** vs gVisor 按需优化版 **1,307.4 ms** | FC 普通 File backend `MAP_PRIVATE` 直接共享同一快照 RAM inode（实测共享率 **97.93%**），仅私有写按页 COW；gVisor 受 Sentry 多映射别名一致性约束，每 child 建独立 `runsc-memory` memfd，按需加载仅暂缓、全读仍回归 ~31 GiB |
| **补充：高 CPU 密度 / 低等待压测（本地小模型快推理、大规模编译/单测）** | **Firecracker 更节约算力** | 同负载下 Firecracker 累计 CPU 低 **18%–47%**，单位物理核吞吐高 **1.2–1.9×** | 当 LLM 等待大幅缩短导致 CPU 成为第一瓶颈时，gVisor `systrap` + Go netstack 的 +22%–90% CPU 税直接转化为真实核数成本 |

---

## 二、总内存、总 CPU 与端到端实测全景

> **统一实验硬件与软件基线**：以下核心数据均来自 2026-11-11 至 2026-12-01 在 `BareMetal-hk` 上执行的隔离实测。硬件为 **Intel Xeon Platinum 8369B（64 物理核 / 128 逻辑核）、251 GiB RAM（Native 测试容器祖先上限 224 GiB）、`/dev/vdb` 1.3 TB XFS (`reflink=1`)**；软件基线为 **AKernel develop `b5815327` / sandboxd `03ea0a4d` / runsc `release-20261012.0-akernel.4` (`49590af7`) / Firecracker `v1.17.0-akernel.1` (`9ded2942`)**，表内另有注明者除外。每沙箱常规配额声明为 **1 vCPU / 2 GiB RAM / 10 GiB 盘**。

### 2.1 同口径固定模型回复总账：Checkpoint OFF vs ON（32 / 100 并发）

数据源：`AKernel_CR/evidence/tb21-lifecycle-20261115/concurrent-two-case-three-repeats-r1/original120-batches.csv`（2026-11-15，原 120 批对照；固定 7 响应 OpenSSL / 16 响应 BN）。

> **读表口径**：`openssl-selfsigned-cert` 取 3 批中位数（括弧为 min–max）；`bn-fit-modify` 因 11/15→11/16 UTC 日期滚动导致部分重复批次首轮 `RuntimeError` 早退，表中**仅取完整执行批**（无 Ckpt：FC n=2、gVisor n=1；有 Ckpt c=100：完整批对齐）并明示口径。容器峰值内存、平均内存与写盘均为**整个 Native 测试容器窗口**（含历史文件缓存与基础服务），非单沙箱独占量。

#### 表 2-1a：总 CPU、平均活跃核数、总内存与内存时间积分（`GiB·h`）总账

| 任务 / 模式 / 并发 | 运行时 | 整批 CLI 墙钟 (s) | **总 CPU 占用 (核·秒)** | **全程平均活跃核数** | **折合单沙箱 CPU (s/sbx)** | **时间加权平均总内存 (GiB)** | **容器峰值总内存 (GiB)** | **总内存积分 (`GiB·s` / `GiB·h`)** |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **OpenSSL / 无 Ckpt / c=32** (3 批) | gVisor | 139.62 (127.7–222.4) | 734.85 (721.6–746.4) | 5.26 核 | 22.96 | **23.33** | **25.13** (17.1–110.6) | **3,256.9 / 0.90** |
| | Firecracker | **130.62** (123.1–146.2) | **387.37** (-47% / gV +89.7%) | **2.97 核** | **12.11** | 30.31 | 33.04 (26.9–119.0) | 3,958.9 / 1.10 |
| **OpenSSL / 无 Ckpt / c=100** (3 批) | gVisor | **330.30** (323.5–331.3) | 2,611.39 (2,606–2,638) | 7.91 核 | 26.11 | **29.11** | **34.76** (27.8–120.0) | **9,614.1 / 2.67** |
| | Firecracker | 335.63 (325.4–365.6) | **1,586.28** (-39% / gV +64.6%) | **4.73 核** | **15.86** | 51.64 | 54.16 (53.6–140.6) | 17,330.8 / 4.81 |
| **BN / 无 Ckpt / c=32** (gV=1, FC=2) | gVisor | **712.48** | 3,443.13 | 4.83 核 | 107.60 | **33.94** | **45.15** | **— / 6.72** |
| | Firecracker | 729.7 (726.4–733.0) | **2,458.0** (-29% / gV +40%) | **3.37 核** | **76.81** | 44.11 | 57.97 (57.3–58.7) | — / 8.94 |
| **BN / 无 Ckpt / c=100** (gV=1, FC=2) | gVisor | 1,917.40 | 7,768.15 | 4.05 核 | 77.68 | **49.91** | **68.28** | **— / 26.58** |
| | Firecracker | **1,881.5** (1,874.9–1,888.2) | **6,377.6** (-18% / gV +22%) | **3.39 核** | **63.78** | 71.11 | 93.45 (91.0–96.0) | — / 37.17 |
| **OpenSSL / 开 Ckpt / c=32** (3 批) | gVisor | **132.98** (132.8–185.8) | 814.82 | 6.13 核 | 25.46 | **32.88** | **46.92** (39.1–132.7) | **— / 1.21** |
| | Firecracker (1 槽) | 218.33 (215.7–222.1) | **596.54** (-27% / gV +36.6%) | **2.73 核** | **18.64** | 100.57 | 109.34 (96.5–188.7) | — / 6.10 |
| **OpenSSL / 开 Ckpt / c=100** (3 批) | gVisor | **337.76** (332.4–345.6) | 3,060.17 | 9.06 核 | 30.60 | **65.92** | **103.98** (95.3–189.3) | **— / 6.18** |
| | Firecracker (1 槽) | 680.84 (663.2–686.5) | **2,630.49** (-14% / gV +16.3%) | **3.86 核** | **26.30** | 155.08 | 198.69 (193.1–210.2) | — / 29.33 |
| **BN / 开 Ckpt / c=100** | gVisor | **1,950.4** (+1.7% vs OFF) | 9,503.4 | 4.87 核 | 95.03 | 85.33 | **162.75** | **— / 46.23** |
| | Firecracker (1 槽) | 2,690.5 (+43% vs OFF) | **8,999.8** (-5%) | **3.35 核** | **90.00** | **78.94** | 186.95 | — / 59.00 |

#### 表 2-1b：对应批次的 Checkpoint 延迟、写盘与执行质量明细

| 任务 / 模式 / 并发 | 运行时 | 后续 Native RPC P95 (s) | 整批写盘中位 (GiB) | 完整批 / 捕获成功 / `reward1` / OOM | 备注 |
|---|---|---:|---:|---|---|
| **OpenSSL / 无 Ckpt / c=32** | gVisor | — | **2.14** | 2/3 · — · 94/96 · OOM=0 | gVisor 有 2 次 `JSONDecodeError` |
| | Firecracker | — | 2.55 | **3/3** · — · **96/96** · OOM=0 | 全量合格 |
| **OpenSSL / 无 Ckpt / c=100** | gVisor | — | 10.01 | 2/3 · — · 298/300 · OOM=0 | gVisor 有 2 次外围异常 |
| | Firecracker | — | **8.31** | **3/3** · — · **299/300** · OOM=0 | 全量合格 |
| **BN / 无 Ckpt / c=32** | gVisor / FC | — | **34.27** vs 35.09–35.19 | 完整批 gV=1, FC=2 | 写盘基本持平 |
| **BN / 无 Ckpt / c=100** | gVisor / FC | — | 59.90 vs **57.17–57.84** | 完整批 gV=1, FC=2 | 写盘基本持平 |
| **OpenSSL / 开 Ckpt / c=32** | gVisor | **0.699** (0.688–0.702) | **25.26** | — | gVisor RPC 快 **26×**，FC 写盘为 **3.1×** |
| | Firecracker (1 槽) | 18.502 (18.39–18.59) | 79.31 | — | 受 FC 管理面 1 槽排队拖累 |
| **OpenSSL / 开 Ckpt / c=100** | gVisor | **2.864** (2.529–2.956) | **80.78**（卷峰增 **24.3**） | 0/3 · 2100/2100 · 294/300 · OOM=0 | gVisor 出现 3 次外围异常；RPC 快 **23.7×** |
| | Firecracker (1 槽) | 67.778 (65.85–68.05) | 251.50（卷峰增 233.5） | **3/3 · 2100/2100 · 300/300 · OOM=0** | FC 写盘 **3.1×**、卷增 **9.6×**、内存逼近 224 GiB 上限 |

### 2.2 剔除历史文件缓存后的单实例核心内存（`anon+shmem`）拆解（P2 1→100 并发扩展）

由于容器总峰值包含可回收的宿主页缓存（`regular_file`），下表基于 `AKernel_CR/evidence/tb21-lifecycle-20261113/p2-verified-task-window-matrix-r1/rendered-r2/display-matrix.csv` 将峰值内存精确拆为**不可直接文件回收的核心工作集 `anon`（匿名页）+ `shmem`（gVisor `runsc-memory` memfd）** 与 **`regular_file`（文件页缓存）**：

| 负载 / 并发 | 运行时 | 峰值 `anon` (GiB) | 峰值 `shmem` (GiB) | **非文件核心内存 `anon+shmem` (GiB)** | **边际单实例核心内存（相对 c=1 折算）** | 峰值 `regular_file` (GiB) | 容器总峰 (GiB) | 整批总 CPU (核·s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **uniform-openssl / c=1** | gVisor | 1.9 | 0.1 | **2.0** | 基线 | 5.3 | 8.7 | 17.1 |
| | Firecracker | 2.4 | 0.0 | **2.4** | 基线 | 5.4 | 10.5 | 13.6 |
| **uniform-openssl / c=8** | gVisor | 2.1 | 0.8 | **2.9** | ~129 MiB/sbx | 6.9 | 11.4 | 158.6 |
| | Firecracker | 4.4 | 0.0 | **4.4** | ~286 MiB/VM | 21.5 | 28.7 | 115.8 |
| **uniform-openssl / c=32** | gVisor | 2.7 | 3.4 | **6.1** | **~135 MiB/sbx** | 12.7 | 20.6 | 763.6 |
| | Firecracker | 10.7 | 0.0 | **10.7** | **~274 MiB/VM** | 76.3 | 90.3 | 517.7 |
| **uniform-openssl / c=64** | gVisor | 3.6 | 6.4 | **10.0** | **~130 MiB/sbx** | 20.7 | 32.8 | 1,708.9 |
| | Firecracker | 18.8 | 0.0 | **18.8** | **~267 MiB/VM** | 202.0 | 224.0 | 1,247.8 |
| **uniform-openssl / c=100** | gVisor | 4.6 | 10.4 | **15.0** | **~134 MiB/sbx**（Sentry ~28M + 应用 ~106M） | 141.4 | 159.3 | 2,800.6 |
| | Firecracker | 28.4 | 0.0 | **28.4** | **~269 MiB/VM**（全计入不可回收 `anon`） | 191.9 | 224.0 | 2,235.6 |
| **mixed（6 类任务）/ c=100** | gVisor | 11.0 | 7.9 | **18.9** | **~173 MiB/sbx** | 79.7 | 103.1 | 11,890.5 |
| | Firecracker | 31.1 | 0.0 | **31.1** | **~296 MiB/VM** | 161.2 | 197.1 | 7,646.5 |

> **关键发现**：在常规冷启运行中，**Firecracker 单 VM 的不可回收匿名内存基线稳定在 gVisor 的 1.7×–2.0×**（OpenSSL ~269 vs ~134 MiB；Mixed ~296 vs ~173 MiB）。由于 guest page cache 在宿主机上全表现为 `anon`，在重任务（如 P1 的 `caffe-cifar-10`、`compile-compcert`、`reshard-c4-data`）中单 VM guest 占用 RAM P95 达 **1,917–3,283 MiB**，而 gVisor 全 11-case 宿主 RAM backing 均值/P95 仅 **158.6 / 351.1 MiB**（来源：`P1-balanced-weights-r1/README.md`）。

### 2.3 多样混合任务与并发扩展实测（P1 11-Case & P2 `mixed` 1–100 并发，开启 Checkpoint）

数据源：
- P1 11-case：`p1-coverage-matrix-r2/analysis/README.md` 与 `P1-balanced-weights-r1/README.md`（2026-11-15/16，11 个多样 TB2.1 任务 × 3 轮在线 Pi 轨迹，含 `compile-compcert`、`caffe-cifar-10`、`sqlite-with-gcov`、`bn-fit-modify` 等）。
- P2 `mixed`：`p2-verified-task-window-matrix-r1/rendered-r2/display-matrix.csv` 与 `p2-resource-footprint-r1/rendered-r1/README.md`（2026-11-13，3 批/格）。

| 负载与并发 | 运行时 | 完整批 | 任务窗中位 (s) | 累计 CPU (核·s) | 内存基线→峰 (GiB) | 写盘中位 (GiB) | 卷空间峰增 (GiB) | 后续 RPC P50/P95 (s) | `reward1` / 异常 / **OOM** |
|---|---|---:|---:|---:|---|---:|---:|---|---|
| **P1 11-case**（低并发 4/1/1，在线 LLM） | gVisor | 33 试次 | 寿命中位 209.1 | — | 宿主 backing 均值/P95 159/351 MiB | — | — | 等权均值 **0.545** / P95 **1.927** | 24/33 · 超时 3 · 未评 1 |
| | Firecracker | 33 试次 | 寿命中位 293.6 | — | guest 占用均值/P95 869/2,861 MiB | — | — | 等权均值 1.405 / P95 4.317 | 17/33 · 超时 7 · 未评 2 |
| **P2 mixed / c=1** | gVisor | 3/3 | 38.0 | 18.5 | 75.2→75.6 | **0.7** | **0.5** | **0.152 / 0.169** | 3/3 · exc 0 · **OOM 0** |
| | Firecracker | 3/3 | **35.3** | **14.7** | 43.8→115.8 | 2.5 | 2.8 | 0.606 / 0.650 | 2/3 · exc 0 · **OOM 0** |
| **P2 mixed / c=32** | gVisor | 1/3 | 987.5 | 4,536.1 | 78.9→95.8 | **105.6** | **12.6** | **0.231 / 1.023** | 38/96 · exc 42 · **OOM 1** |
| | Firecracker | **3/3** | 1,021.9 | **3,315.3** | 100.1→179.7 | 145.7 | 75.9 | 6.254 / 15.565 | 59/96 · exc 12 · **OOM 0** |
| **P2 mixed / c=64** | gVisor | 1/3 | 1,073.0 | 8,823.8 | 89.7→122.3 | **212.9** | **24.8** | **0.674 / 1.180** | 109/192 · exc 37 · **OOM 2** |
| | Firecracker | **3/3** | 1,310.0 | **4,811.4** | 99.7→191.4 | 286.2 | 157.9 | 26.78 / 43.742 | 106/192 · exc 45 · **OOM 0** |
| **P2 mixed / c=100** | gVisor | 0/3 | 1,721.9 | 11,890.5 | 35.2→**103.1** | **251.8** | **49.6** | 缺失（0/3 完整） | 157/300 · exc 113 · **OOM 3** |
| | Firecracker | **3/3** | 1,819.6 | **7,646.5** | 89.3→197.1 | 432.9 | 242.3 | 40.69 / 85.684 | 153/300 · exc 104 · **OOM 0** |

### 2.4 同快照多 Child 扇出恢复与优化消融实测（Fork / Rollout 场景）

数据源：`20261112T-five-runtime-two-substrate-comparison.md` 与 `20261112T-akernel-two-runtime-restore-optimization-survey.md`（2026-11-12，热本地快照、256 MiB 随机 RAM + 32 MiB 随机 RWFS、1 vCPU / 1 GiB 声明，3 批相邻配对中位数）。

| 路径与配置 | 1 路首 8 MiB (ms) | 10 路首 8 MiB (ms) | 32 路首 8 MiB (ms) | 100 路首 8 MiB (ms) | 100 路全周期至删完 (ms) | 100 child 首 8 MiB 后 PSS 增量 (GiB) | 100 child 全读后 PSS 增量 (GiB) | 100 child 写 64 MiB 后 PSS (GiB) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **AKernel gVisor（systrap 基线）** | 466.3 | 846.4 | 1,373.3 | 2,459.6 | 4,238.9 | 28.247 | 31.384 | — |
| **AKernel gVisor（按需 2 MiB + CLI4 + 启动提示候选）** | 120.1 | 315.5 | 422.9 | 1,307.4 | **3,017.3** | 3.786 | 31.127 | 31.109 |
| **AKernel gVisor（KVM 平台候选）** | 225.3 | 287.2 | 574.4 | 1,318.7 | 3,522.2 | 4.067 | 31.250 | 31.275 |
| **AKernel Firecracker（基线 1 槽）** | 76.0 (ready **40.3**) | 498.4 | 1,096.8 | 3,570.5 | 6,769.4 | — | **1.124** | — |
| **AKernel Firecracker（ckpt1 / restore8 候选）** | **66.2** | **106.0** | 305.8 | 953.5 | 4,003.3（含 2.29s 删） | **0.507** | **1.100** | **7.296** |
| **AKernel Firecracker（ckpt1 / restore32 候选）** | 82.7 | 128.0 | **302.7** | **860.1** | 4,086.4（含 2.32s 删） | — | — | — |

> **在线 Checkpoint 并行槽独立消融补充**：在 100 活源、第 4 轮在线 Checkpoint 消融中，Firecracker 公共执行槽为 **1 / 8 / 32 槽** 时，RPC P95 分别为 **41.706 s → 7.439 s → 4.741 s**（降低 **82%–89%**，对应待合入 PR #106/#113）。

---

## 三、空闲等待 LLM（92%–96%）vs 工具执行期开销拆解

由第 2.1 节实测数据可直接推算出 TB2.1 单沙箱的**真实 CPU 活跃时间占比极低**：
- **OpenSSL 100 并发（无 Ckpt）**：FC 单沙箱 `15.86 / 335.63 = 4.7%`，gVisor `26.11 / 330.30 = 7.9%`；
- **BN 100 并发（无 Ckpt）**：FC 单沙箱 `63.78 / 1,881.5 = 3.4%`，gVisor `77.68 / 1,917.4 = 4.1%`。

即单沙箱 **92%–96% 的生命周期处于空闲等待 LLM 推理或网络 I/O 状态**，仅 **4%–8%** 处于工具命令执行期。两阶段开销对比如下：

| 阶段 | 维度 | AKernel gVisor (`runsc`) | AKernel Firecracker (`fc`) | 源码与实测依据 |
|---|---|---|---|---|
| **空闲等待 LLM 推理期（占墙钟 ~92%–96%）** | **CPU 常驻** | **接近 0**（Sentry goroutine 休眠，仅偶发 `execd` 探活） | **接近 0**（vCPU 线程休眠于 `KVM_RUN` HLT，不烧物理核） | `20260728T090135Z-agentenv-vcpu-elasticity-firecracker-live-memory-reclaim-survey.md` §3.3 |
| | **内存常驻** | **低且可回落**：工具进程退出后，Sentry `MemoryFile` 通过 `fallocate(FALLOC_FL_PUNCH_HOLE)` 将空闲应用页实际归还宿主机；空闲常驻主要为 Sentry 基础开销（~25–30 MiB `anon`）+ 常驻进程页（~100 MiB `shmem`） | **高水位锁定（只涨不跌）**：源码核实 AKernel `sandboxd/pkg/runtime/firecracker/api.go:359-420` **未启用 `virtio-balloon` / `free_page_reporting` 与 KSM**。上一轮工具（`apt`/`pip`/`gcc`/`tar`）用完释放的匿名页与 guest page cache 在宿主机上**永远保留为不可回收 `anon`**，直到 VM 销毁或 checkpoint+stop | `sandboxd/pkg/runtime/firecracker/api.go:359-420`；`20260909T033000Z-...doublecount...survey.md`；`20261008T-gvisor-firecracker-unified-storage-design-check.md` §3.2 (`pgalloc.go:1137`) |
| **工具命令执行期（占墙钟 ~4%–8%）** | **CPU 峰值与系统态开销** | **显著偏高（总 CPU +22%–90%）**：默认 `systrap` 拦截每次 syscall，短命令 `fork`/`exec`/`stat` 与 Go 用户态 netstack 带来高昂用户态+内核态税；32 源持续写诊断中宿主 CPU 周期 **28.34%** 耗在 `exit_notify/release_task → do_exit` 退出写锁自旋、**10.09%** 清零、**6.84%** 复制 | **接近裸机效率**：KVM 硬件虚拟化直接执行 guest Linux 原生 syscall、进程管理与内核 TCP/IP 栈（virtio-net 启用 vnet header），无用户态拦截税。但受固定 `vcpu_count` 限制，突发多线程编译无法借用宿主机空闲核 | `20261112T-tb21-live-writer-cpu-profile.md` §3.1；`report-outside-baseline.md` §三.1；`original120-batches.csv`；`sandboxd/pkg/runtime/runsc/network.go:112-114` |
| | **内存峰值与 OOM 风险** | **峰值低但紧配额易 OOM**：`runsc.Handler` 未实现 `HostResourcesProvider`，Sentry + Go 堆 + filestore 脏页全部挤在同一 `memory.max`（2 GiB）内，导致 `bn-fit-modify` 突发期触发 `confirmed_source_memcg_oom`（P2 mixed c=32/64/100 出现 1/2/3 次） | **峰值高且存在双重记账，但隔离更稳**：工具突发 I/O 会同时膨胀 guest page cache（host `anon`）与 `overlay.ext4` host cache（host `regular_file`）；但 `firecrackerHostResources` 追加 +64 MiB headroom 且 guest 内核可回收自身 page cache，P2 全并发档 **0 OOM** | `sandboxd/pkg/runtime/firecracker/resources.go:23-47`；`mixed-runsc32-oom-r1` / `mixed-runsc64-oom-r1` |

> **口径披露**：现有封存 CSV 记录的是整批 `cgroup_CPU_s` 与 1 Hz 内存峰值/积分，**未在无 Checkpoint 批次中单独拆分宿主 `user_usec` vs `system_usec` 以及严格 LLM 等待窗内的逐秒 CPU/内存曲线**；上述两阶段拆解由整批 CPU 占比、峰值 `anon/shmem/file` 分项、`p3-live-profile-r1` 采样与源码机制交叉印证得出。

---

## 四、内存超分与复用机制差异

| 机制维度 | AKernel gVisor (`runsc`) | AKernel Firecracker (`fc`) | 对资源效率的实际影响 |
|---|---|---|---|
| **1. 冷启内存按需分配（静态超分）** | **支持**：`memfd` 按实际分配增长，不预占 2 GiB 配额 | **支持**：guest RAM 匿名 mmap 按首次触碰缺页分配（因此 100×2 GiB VM 在 OpenSSL 仅占 28.4 GiB `anon`，而非 200 GiB） | 两者冷启均可静态超分，但 FC 起步含独立 Linux 内核 + initrd + guest page cache，非文件基线贵约 **1.7×–2.0×** |
| **2. 运行期空闲内存回落（动态回收）** | **支持**：Sentry `MemoryFile` 释放时通过 `fallocate(FALLOC_FL_PUNCH_HOLE)` 打洞归还宿主机 | **AKernel 当前不支持**：未接入 `virtio-balloon` / `free_page_reporting`（也未开 KSM），运行期呈高水位锁定 | **TB2.1 长空闲等待期（92%–96%）gVisor 显著省内存的核心根因** |
| **3. 只读镜像（ROFS）内存复用** | **天然共享**：Sentry 直接 `PROT_READ \| MAP_SHARED` 宿主机 EROFS FD，100 沙箱共享单份宿主页缓存 | **双重缓存、跨 VM 不共享**：每个 VM 通过 virtio-blk 读入自身 guest page cache（放大为 N 份独立 host `anon`），同时宿主机保留块文件缓存 | 100 并发冷启同一镜像时，FC 的只读程序/共享库缓存被线性放大 N 倍 |
| **4. 可写盘（RWFS）缓存与双重记账** | 单层管理：filestore 位于宿主 XFS，由宿主机统一回收（但脏页/缓存计入沙箱 memcg，挤压应用额度） | 双重记账：guest ext4 page cache（host `anon`，宿主不可回收）+ `overlay.ext4` host cache（`regular_file`），且默认 `Writeback` 缓存模式 | 写密集型 TB2.1 任务在 FC 上额外放大内存与缓存占用 |
| **5. 同快照多 Child RAM 复用（Fork/Restore）** | **无结构性共享**：每 child 建独立 `runsc-memory` memfd 全量填页（因 Sentry 多映射别名一致性不能直接改 `MAP_PRIVATE`）；按需加载（PR #18）仅暂缓至 3.79 GiB，全读仍回归 **31.13 GiB**（宿主 kernel +0.42 GiB） | **原生零拷贝共享**：普通 File backend `MAP_PRIVATE` 直接映射同一快照 RAM inode，100-child 全读共享率 **97.93%**，进程 PSS 仅 **1.124 GiB**（宿主 kernel +1.09 GiB），首次私有写仅按实际改写页 COW（写 64 MiB/child 后 **7.296 GiB**） | **Fork / Rollout 场景 FC 实现 10×–28× 内存效率反超的根本原因** |
| **6. CPU 弹性超分** | 共享宿主内核调度器，可通过 cgroup 弹性共享并突发利用空闲物理核（受 `cpu.max` 约束） | `vcpu_count` 在 pre-boot 阶段写死（不支持 vCPU hotplug），高配造成逻辑配额冗余、低配（1 vCPU）限制突发多核编译 | gVisor 对“常态空闲 + 短时多核编译”的 Agent 负载更具弹性 |

---

## 五、全维度架构开销对比

### 5.1 沙箱启动 / 销毁 / Checkpoint / Restore 延迟

- **冷启动（Non-restore Start）**：
  - **【已有实测】** Firecracker 在 C0 基线（`20261009T-c0-dual-backend-baseline-progress.md`，2026-10-09，BareMetal 104 vCPU，sandboxd `92d1077`）中，从 `Start` RPC 到首个 `exec true` 就绪稳定为 **730–732 ms**（6 轮全通）。
  - **【源码路径】** Firecracker 冷启（`sandboxd/pkg/runtime/firecracker/handler.go:955-1065`）须准备私有 `overlay.ext4`、起 VMM 进程、经 API socket 配置 kernel/initrd/virtio-blk/virtio-net/vsock、启动完整 Linux guest kernel 与 initrd、等待 `firecracker-agent` via vsock（`waitForFirecrackerAgent`）、再由 guest 挂载 EROFS + overlayfs 与配置 eth0。gVisor 冷启（`sandboxd/pkg/runtime/runsc/handler.go:121-180`）省去了内核引导与 ext4 挂载，仅生成 OCI bundle、`runsc create/start` 并经控制 RPC 安装 TAP 与 EROFS mmap；但 `runsc` CLI 冷启与 Go Sentry 初始化本身亦为百毫秒级。
  - **【镜像拉取】** 两者共用 Nydus/distill-fs ROFS（`20261016T-nydus-cold-warm-breakdown.md`，4 节点冷态首命令均值 **13.98 s**，1 Gbps 出口暖态 **3.52 s**，4 Gbps 出口暖态 **1.64 s**）。
- **销毁（Delete）**：
  - **【实测 + 源码】** Firecracker 代码默认 `firecrackerShutdownTimeout = 2s`（`sandboxd/pkg/runtime/firecracker/handler.go:53`），导致 100 路并发删除稳定在 **2.29–2.32 s**（宽限调至 50 ms 可降至 **~262 ms**，见 `20261112T-akernel-two-runtime-restore-optimization-survey.md`）；gVisor 100 路并发删除为 **0.71–1.06 s**。
- **在线 Checkpoint（单机 / 跨 VM / 块层 PoC）**：
  - **【单机并发瓶颈】** 正式版 FC 在 `sandboxd/internal/server/firecracker_checkpoint_memory.go:84`（`withTransientFirecrackerCheckpointMemory`）中即使在 cgroup v2 快速路径前仍强制申请容量为 **1** 的公共槽位，导致 100 源严重排队（OpenSSL 100 并发 P95 **67.778 s**）；独立消融放开至 8 / 32 槽后，第 4 轮 P95 由 **41.706 s → 7.439 / 4.741 s**（PR #106/#113 待合入）。
  - **【最新跨 VM 实测】** 2026-12-01 `BareMetal-hk` 跨 VM 测试（`/mnt/sched-xfs/akcr-two-vm-20261201/results/results.csv`）：G1 / G2 源暂停 gVisor **19.1 / 18.1 ms**、publish **180.1 / 199.0 ms**、跨机恢复就绪 **236.3 / 248.0 ms**；FC 暂停 **30.3 / 14.3 ms**、publish **443.1 / 456.2 ms**、跨机恢复就绪 **1,096.0 / 1,024.7 ms**。
  - **【块层封层 PoC】** 2026-11-25 FC 原生 virtio-blk 封层换代 PoC（`RSIAKernel/fc-native-blk-20261125/REPORT.md`）在 128 MiB RAM + 128 MiB 文件改写下，将停顿压缩到 G1 **150.0 ms** / G2 **83.6 ms**（磁盘冻结 <0.2 ms）。
- **恢复（Restore）**：
  - 单路热恢复 FC 仅 **40.3 ms**（mmap 同一 RAM 文件按需缺页），远快于 gVisor **484.5 ms**（须建独立 `runsc-memory` memfd 并加载页）。100 路开放独立 restore 槽（8/32 槽）后 FC 降至 **953.5 / 860.1 ms**；gVisor 即使结合按需恢复（PR #18/#19/#108）仍为 **1,307.4 ms**，且后续全工作集读取时会补交填页账单（853.9 ms vs 原版 616.4 ms）。

### 5.2 命令执行（`exec`/tool call）、文件 I/O 与网络开销

- **命令执行与系统调用**：
  - 生产 Harbor/SDK 通过沙箱内常驻 `execd`（HTTP over TAP）执行工具命令（`harbor-tb21-native-lifecycle-20261112/src/harbor/environments/akernel.py:1043-1064`），节点侧 `sbox exec` 则 gVisor 直调 `runsc exec`、FC 经 vsock 调用 `firecracker-agent`。
  - gVisor 默认 `systrap` 拦截全部 Linux syscall，在 TB2.1 高频短命令（`fork`/`exec`/`stat`/`open`）、Python/R 依赖安装（`bn-fit-modify`）与 C 编译（`compile-compcert`/`sqlite-with-gcov`）上产生显著额外 CPU 税（无 Ckpt 总 CPU 为 FC 的 **1.22×–1.90×**）。
  - **【客户端控制面共性开销提醒】** Harbor 旧版观察路径存在锁重入死锁、`commands.list()` 全历史扫描与 1 秒短命令轮询，高并发下占捕获 API 延迟的 **70%–82%**（`20261112T-harbor-control-path-bottlenecks-and-optimization.md`）；此项开销对双后端均存在，不代表运行时本身差异。
- **文件 I/O**：
  - gVisor RWFS 经 Sentry overlay + XFS 外部 filestore；FC 经 guest ext4 → virtio-blk（默认 `writable_io_engine="Async"`, `writable_cache_type="Writeback"`，见 `AKernel/deploy/akernel/charts/core/values.yaml:502-503`）→ 私有 `overlay.ext4`。
  - 2026-11-25 BareMetal-hk 实测：FC 原生 virtio-blk + XFS FICLONE 的 4 KiB QD1 随机写无 fsync 为 **5,085 IOPS（P99 2.29 ms）**、逐次 fsync **1,135 IOPS（P99 3.52 ms）**；若叠加宿主 FUSE 则降至 **4,164 / 831 IOPS**。
- **网络开销**：
  - 两者共用 `sandboxd` 宿主预热 TAP 池（默认 `interface_cache_size=1000`）+ `iptables/bpfnat`。差异在于 gVisor 采用**用户态 Go netstack**（显式关闭 `IFF_VNET_HDR`，`sandboxd/pkg/runtime/runsc/network.go:112-114`），所有发往 LLM proxy 隧道及外网包源（apt/pip/cargo）的 TCP 包均经用户态协议栈；Firecracker 使用 **virtio-net（含 vnet header）+ guest Linux 内核协议栈**，高吞吐与小包 CPU 效率更高。

### 5.3 磁盘与快照存储开销（短链 vs 128 代长链反转）

- **运行期写盘（无 Checkpoint）**：两者几乎一致——OpenSSL c=100 为 **10.01 vs 8.31 GiB**，BN c=100 为 **59.90 vs 57.5 GiB**。
- **短/中等轮次在线 Checkpoint（7–16 轮）**：Firecracker 整批写盘约为 gVisor 的 **1.7–3.1×**（OpenSSL c=100：**251.5 vs 80.8 GiB**，卷峰增 **233.5 vs 24.3 GiB**；`mixed` c=100：**432.9 vs 251.8 GiB**，卷峰增 **242.3 vs 49.6 GiB**），原因是 FC 首次全量导出整份 guest RAM（含 guest kernel 与 page cache），而 gVisor 仅导出进程已分配页（`pages.img` 在 TB2.1 全 89 case 中位仅 **~107 MiB**）。
- **长链反例（128 代串行再分支）**：在 `cross-scenario-matrix-r2/analysis/report.md` 的 `full` 全量保留策略下，Firecracker 映射 extent 增长仅 **9.32 GiB**（容器内存增 **12.35 GiB**），反而远低于 gVisor 的 **37.44 GiB**（容器内存增 **35.94 GiB**），原因是 **FC 已实现父代 RAM reflink + 增量脏页覆盖**，而 gVisor 当前每代仍全量写出 `pages.img`（且跨节点发布链 `cn-publish` 尚未支持 gVisor 布局）。

### 5.4 端到端耗时、稳定性与 OOM 源码根因

- **端到端耗时**：无 Checkpoint 时因大量时间耗在模型推理、下载与单核计算，双后端整批墙钟差距 **<7%**；开启 Checkpoint 后，gVisor 几乎不拖慢墙钟（OpenSSL c=100 **+2.3%**，BN c=100 **+1.7%**），而正式版 FC 受 1 槽排队影响墙钟显著膨胀（OpenSSL c=100 **+103%**，BN c=100 **+43%**）。
- **稳定性与 OOM 源码根因**：
  - **gVisor**：P2 `mixed` 32/64/100 并发中在 `bn-fit-modify`（声明 2 GiB RAM）反复触发 `confirmed_source_memcg_oom`（分别 **1/2/3 次**，见 `mixed-runsc32-oom-r1` / `mixed-runsc64-oom-r1`），同时 OpenSSL 100 并发出现零星 `JSONDecodeError`/`RuntimeError`（导致完整批资格 0/3，尽管捕获 2100/2100 全成功）。根因在于 `runsc.Handler` **未实现 `HostResourcesProvider`**，Sentry + Go 堆 + filestore 文件页缓存全部计入同一 2 GiB host cgroup。
  - **Firecracker**：`pkg/runtime/firecracker/resources.go:27-46` 显式追加 **+64 MiB** VMM host headroom，并在 checkpoint/restore 期间扩展 `max(512 MiB, 1.5×guestRAM)`（`firecracker_checkpoint_memory.go:37-49`），且 guest 内核可主动回收自身 page cache，使 P2 全并发档与 OpenSSL 120 批保持 **0 OOM、完整批 100% 合格**。
  - P1 在线 11-case 中 gVisor `reward1` 24/33（超时 3）高于 FC 17/33（超时 7），但受在线 LLM 轨迹非确定性及 FC 1 槽排队影响，不能直接等同于纯运行稳定性差距。

### 5.5 TB2.1 任务兼容性与 DinD / Compose 现状

- **内核与权限兼容性**：Firecracker 提供完整 Linux 内核 + 全能力真 root（实测见 `20261009T-c0-dual-backend-baseline-progress.md` F7），对编译工具链、冷门 syscall、`ptrace`/调试器、`/proc`/`/sys` 依赖与嵌套容器兼容性最佳；gVisor 默认 OCI spec 仅赋予 3 个 capability（无 `DAC_OVERRIDE`，`pkg/runtime/oci_loader.go:454`），Sentry 偶发不兼容特殊内核接口。
- **DinD / Compose 场景**：
  - **C/R 能力实测**：Firecracker 全量 VM 快照可原样恢复内层 `docker0` 网桥、veth 与 netns 并支持恢复后新建容器；gVisor 进程级 C/R 不恢复内层动态网络设备（见 `20260820T082000Z-gvisor-dind-checkpoint-restore-survey.md` vs `20260820T171500Z-firecracker-dind-snapshot-restore-survey.md`）。
  - **Harbor 工程接入现状约束**：当前 `harbor-tb21-native-lifecycle-20261112/src/harbor/environments/akernel.py:472-475` 明确限制 Mounted Image + DinD/Compose 模式仅允许 `runtime == "runsc"`；若需在 Firecracker 上运行 TB2.1 多容器 Compose 任务，须先补齐该适配层支持。

---

## 六、适用并发规模与工程选型矩阵

以 **BareMetal-hk（128 逻辑核 / 256 GiB RAM）** 为单机参考容量：

| 场景与并发规模 | 推荐 Runtime | 单机瓶颈与容量预估 | 关键工程前提 / 后续提效动作 |
|---|---|---|---|
| **小并发（1–16 并发，常规冷启 TB2.1）** | **均可**；偏重兼容性/编译速度选 FC，偏重快速每轮 Ckpt 选 gVisor | 128 核 / 256 GiB 下内存与 CPU 均远未吃满（<25 GiB，<3 核） | 涉及 DinD/Compose Checkpoint 或特殊 syscall/ptrace 时优先 FC（需补齐 Harbor Compose FC 适配） |
| **中高并发（32–100+ 并发，常规冷启 TB2.1，无 Ckpt 或在线 Ckpt）** | **AKernel gVisor 更节约资源** | **无 Ckpt**：100 并发 gVisor 仅占 ~35–68 GiB / 4–8 核，可继续扩至 **150–250+ 并发**（先撞 CPU/退出锁天花板）；FC 占 ~54–96 GiB（先撞内存天花板）。**开 Ckpt**：100 并发 gVisor 占 95–189 GiB、写盘 81–252 GiB；FC 逼近 **200–224 GiB 上限**、写盘 252–433 GiB | 1) 为 `runsc` 补齐 `HostResourcesProvider`（**+256 MiB headroom**）彻底消除 2 GiB 紧配额 OOM；2) 若需用 FC 跑高并发 Ckpt，须合入 **PR #106/#113（8 槽并行）** 并评估接入 `virtio-balloon FPR` 回收空闲内存 |
| **高并发同快照扇出（100–500+ Child，RL Rollout / 树搜索 / Best-of-N）** | **AKernel Firecracker 压倒性更省** | 100 child 仅占 **~1.1–7.3 GiB PSS**（视分支写量），256 GiB 机器可支撑数百至上千低写分支；gVisor 100 child 即占 **~31 GiB**，约 **~600 路** 撞内存墙 | 启用独立 `firecracker_restore_concurrency=8`（或 32），并按需调短 `shutdown_grace_period_ms`（如 50 ms）加快批量回收 |
| **高 CPU 密度 / 低等待压测（>64 并发且 LLM 极快或离线回放编译）** | **AKernel Firecracker 更省算力** | 单位物理核吞吐比 gVisor 高 **1.2–1.9×**，避开 gVisor 在 64–100 路下的 `systrap` 与 `exit_notify` 退出锁瓶颈 | 对 `overlay.ext4` 评估 `O_DIRECT` 或独立块后端缓存隔离，减少双重记账 |
| **超长串行代际链（如 128 代全量保留再分支）** | **AKernel Firecracker 更省盘与内存** | FC 映射 extent 仅增 **9.32 GiB**（内存增 12.35 GiB）vs gVisor **37.44 GiB**（内存增 35.94 GiB） | gVisor 需补齐增量 `pages.img` 与 `cn-publish` 跨节点发布布局支持 |

---

## 七、当前数据缺口、现成脚本清单与可落地三阶段压测方案

### 7.1 当前已有数据覆盖度与 6 项核心缺口

- **已覆盖**：BareMetal-hk 上已完成 P1（11 个代表性 TB2.1 case × 3 轮）、P2（1/8/32/64/100 并发 `uniform-openssl` 与 `mixed`）、固定回复 120 批（OpenSSL & BN，32/100 并发，含 Checkpoint OFF/ON 双模式）、1–100 路同快照恢复及优化消融（FC 1/8/32 槽、gVisor 按需加载）、128 代串行再分支、跨 VM（2026-12-01）与 FC 原生 virtio-blk 封层 PoC（2026-11-25）。
- **核心缺口（6 项）**：
  1. **全量 89-case 双后端覆盖缺失**：`tb21-allcases-20261117` 仅跑了 `runsc`（且受高并发观测器排队干扰），`firecracker` 样本数为 0，缺 TB2.1 全 89 题通过率/兼容性/耗时逐题对照。
  2. **优化合入后的新版端到端回归缺失**：现有 120 批与 P2 中 FC 仍是正式 1 槽版、gVisor 未合入按需恢复 PR #18/#19/#108 且未补 Sentry headroom；缺少新版“FC 8 槽 + gVisor 按需恢复 + gVisor +256 MiB headroom”同口径端到端回归。
  3. **纯运行期微基准缺失**：缺少同环境、同镜像下的独立冷启 `start_ms`（gVisor vs FC）、高频短命令 `exec`（500–1000 次 `sh -c`）P50/P95/P99、重文件 I/O（解压/编译）与网络吞吐专项对比。
  4. **重负载固定回复样本不足**：`bn-fit-modify` 固定回复受 UTC 日期滚动影响，gVisor 仅 1/3 批有效、FC 仅 2/3 批有效，且外部 `pip`/依赖源存在时间漂移。
  5. **TB2.1 多容器 Compose / DinD 子集缺失**：Harbor 当前把 DinD/Compose 写死仅走 `runsc`，缺乏 Firecracker 跑 TB2.1 Compose 子集的实测对照。
  6. **精细时间窗 CPU 拆分与 FC 动态内存回收实测缺失**：缺少无 Ckpt 批次的逐秒“空闲 LLM 等待窗 vs 工具执行期”宿主 `user_usec`/`system_usec` 精确拆分，以及 Firecracker 接入 `virtio-balloon free_page_reporting` 后的实测内存回落曲线。

### 7.2 仓库现成 Harness / 脚本与配置清单

| 用途 | 绝对路径 |
|---|---|
| TB2.1 Harbor 适配层（支持 `runsc` / `firecracker`） | `/home/keyang/AKernelWorkspace/harbor-tb21-native-lifecycle-20261112/src/harbor/environments/akernel.py` |
| 节点直连研究适配器（绕过客户端锁 / 支持 Ckpt ON/OFF） | `/home/keyang/AKernelWorkspace/harbor-tb21-native-lifecycle-20261112/src/harbor/environments/native_lifecycle.py` |
| TB2.1 多并发矩阵驱动脚本 | `/home/keyang/AKernelWorkspace/AKernel_CR/tools/tb21-lifecycle-20261112/run_tb_matrix.py` |
| 固定回复代理（零 LLM API 额度消耗） | `/home/keyang/AKernelWorkspace/AKernel_CR/tools/tb21-lifecycle-20261112/sharded_metadata_replay_proxy.py` |
| 全 89-case TB2.1 调度与采集工具 | `/home/keyang/AKernelWorkspace/AKernel_CR/tools/tb21-allcases-20261117/run_allcases_r2.py` |
| 同快照多 Child 恢复与消融工具 | `/home/keyang/AKernelWorkspace/AKernel_CR/tools/restore-opt-20261112/` |
| AKernel 默认双运行时部署配置 | `/home/keyang/AKernelWorkspace/AKernel/deploy/akernel/charts/core/values.yaml`、`/home/keyang/AKernelWorkspace/AKernel_CR/sandboxd/configs/sandboxd.toml` |
| HK 节点基线监控与统计脚本 | `/home/keyang/AKernelWorkspace/AKernel_CR/tools/tb21-hk-checkpoint-20261111/host_monitor.py`、`analyze.py` |

### 7.3 可落地三阶段同口径压测方案（BareMetal-hk，约 2–3 小时，零或极低 API 额度）

建议在 `BareMetal-hk` 上按 **ABBA 交替顺序**执行，固定同一 XFS `/mnt/sched-xfs`、同一 EROFS 镜像与同一本地离线包源缓存，并隔离其他容器干扰：

1. **Stage A — 纯基础设施微基准（~20 分钟，零 API 额度）**
   - **冷启与销毁**：1 / 32 / 100 并发连续 3 轮，测量 `Start RPC → 首个 exec true` 及 `Delete`（FC 同步对比默认 2000 ms 与 50 ms shutdown grace）。
   - **高频短命令 `exec`**：单实例与 32 并发下连续执行 500 次短命令（`/bin/true`、`stat`、小文件读写），对比 `execd` 端到端 P50/P95/P99 与宿主 `user_usec`/`system_usec`。
   - **典型计算 / I/O / 网络微负载**：同镜像离线执行 `sqlite` 编译 + `tar` 解包 10,000 小文件 + 本地 HTTP 100 MB 传输，记录墙钟、cgroup CPU 秒、`anon`/`shmem`/`file` 内存峰与块 I/O。
2. **Stage B — TB2.1 固定回复同口径对比（~90 分钟，零 API 额度）**
   - **8 个代表性 TB2.1 case**：轻任务（`openssl-selfsigned-cert`、`regex-log`）、编译型（`compile-compcert`、`sqlite-with-gcov`）、依赖+计算型（`bn-fit-modify`）、大文件型（`reshard-c4-data`、`large-scale-text-editing`）、重内存型（`caffe-cifar-10`）。使用带日期固定补丁的 `sharded_metadata_replay_proxy.py` 与本地离线 pip/apt 缓存消除网络与日期漂移。
   - **对比矩阵**：**3 组核心配置**（`gVisor 默认` vs `gVisor + 256 MiB Sentry headroom` vs `FC 8 槽并行`，另保留 `FC 1 槽` 作历史锚点；如已接入则增测 `FC 8 槽 + virtio-balloon FPR`）× **Checkpoint OFF / ON** × **1 / 32 / 100 并发** × **3 轮 ABBA**。
   - **统一输出指标**：端到端墙钟、累计 CPU（拆 `user`/`sys` 及空闲等待窗 vs 执行期）、内存峰（拆 `anon`/`shmem`/`regular_file`）与 `GiB·h`、写盘与 XFS 独占块增量、OOM/异常/`reward1`，以及 ON 模式下的首次/后续 Checkpoint RPC P50/P95 与净增墙钟比例。
3. **Stage C —（可选）全 89-case 单轮兼容性与通过率摸底（~1.5 小时，少量 LLM 额度或固定轨迹）**
   - 关闭高开销观测器干扰（仅保留轻量节点 cgroup/事件采集），在 c=16 或 c=32 并发下各跑 1 轮 TB2.1 全 89 题（`no-checkpoint`），专门输出双后端在 syscall、capability、OOM 与 DinD/Compose 兼容性上的逐题差异清单。

---

## 八、主要引用证据与源码路径汇总

### 8.1 实测数据与评估报表
- `/home/keyang/AKernelWorkspace/AKernel_CR/evidence/tb21-lifecycle-20261115/concurrent-two-case-three-repeats-r1/original120-batches.csv`
- `/home/keyang/AKernelWorkspace/AKernel_CR/evidence/tb21-lifecycle-20261115/concurrent-OpenSSL-three-repeats-r1/analysis/README.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/evidence/tb21-lifecycle-20261113/p2-verified-task-window-matrix-r1/rendered-r2/display-matrix.csv`
- `/home/keyang/AKernelWorkspace/AKernel_CR/evidence/tb21-lifecycle-20261113/p2-resource-footprint-r1/rendered-r1/README.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/evidence/tb21-lifecycle-20261115/p1-coverage-matrix-r2/analysis/README.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/evidence/tb21-lifecycle-20261115/p1-coverage-matrix-r2/analysis/trajectory-matrix.csv`
- `/home/keyang/AKernelWorkspace/AKernel_CR/evidence/tb21-lifecycle-20261116/P1-balanced-weights-r1/README.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/evidence/tb21-lifecycle-20261114/cross-scenario-matrix-r2/analysis/report.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/evidence/tb21-lifecycle-20261118/akernel-priority-roadmap-r14/report-outside-baseline.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/evidence/tb21-lifecycle-20261112/mixed-runsc32-oom-r1/terminal-batch-summary.json`
- `/home/keyang/AKernelWorkspace/AKernel_CR/evidence/tb21-lifecycle-20261112/mixed-runsc64-oom-r1/terminal-batch-summary.json`
- `/home/keyang/AKernelWorkspace/RSIAKernel/fc-native-blk-20261125/REPORT.md`
- 远端只读核查：`BareMetal-hk:/mnt/sched-xfs/akcr-two-vm-20261201/results/results.csv`

### 8.2 架构与专项调研文档
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/stages/20261116T-tb21-five-runtime-session-closeout-stage-summary.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/surveys/20261112T-five-runtime-two-substrate-comparison.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/surveys/20261112T-akernel-two-runtime-restore-optimization-survey.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/surveys/20261111T-tb21-hk-concurrent-checkpoint-survey.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/surveys/20261111T-akernel-develop-restore-memory-rofs-rwfs-source-survey.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/surveys/20261112T-harbor-control-path-bottlenecks-and-optimization.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/surveys/20261117T-tb21-allcases-dirty-scale-live.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/surveys/20260909T033000Z-cubesandbox-e2b-agentenv-guest-pagecache-doublecount-mechanism-survey.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/checks/20261112T-tb21-live-writer-cpu-profile.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/checks/20261016T-nydus-cold-warm-breakdown.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/checks/20261008T-gvisor-firecracker-unified-storage-design-check.md`
- `/home/keyang/AKernelWorkspace/AKernel_CR/Docs/schedules/20261009T-c0-dual-backend-baseline-progress.md`
- `/home/keyang/AKernelWorkspace/AKernel_Docs/Surveys/20260728T073510Z-agentenv-firecracker-idle-cpu-memory-survey.md`
- `/home/keyang/AKernelWorkspace/AKernel_Docs/Surveys/20260728T090135Z-agentenv-vcpu-elasticity-firecracker-live-memory-reclaim-survey.md`
- `/home/keyang/AKernelWorkspace/AKernel_Docs/Surveys/20260820T082000Z-gvisor-dind-checkpoint-restore-survey.md`
- `/home/keyang/AKernelWorkspace/AKernel_Docs/Surveys/20260820T171500Z-firecracker-dind-snapshot-restore-survey.md`

### 8.3 核心源码与配置文件
- `/home/keyang/AKernelWorkspace/AKernel_CR/sandboxd/pkg/runtime/firecracker/api.go`
- `/home/keyang/AKernelWorkspace/AKernel_CR/sandboxd/pkg/runtime/firecracker/resources.go`
- `/home/keyang/AKernelWorkspace/AKernel_CR/sandboxd/pkg/runtime/firecracker/handler.go`
- `/home/keyang/AKernelWorkspace/AKernel_CR/sandboxd/pkg/runtime/firecracker/storage.go`
- `/home/keyang/AKernelWorkspace/AKernel_CR/sandboxd/pkg/runtime/runsc/handler.go`
- `/home/keyang/AKernelWorkspace/AKernel_CR/sandboxd/pkg/runtime/runsc/network.go`
- `/home/keyang/AKernelWorkspace/AKernel_CR/sandboxd/pkg/runtime/oci_loader.go`
- `/home/keyang/AKernelWorkspace/AKernel_CR/sandboxd/internal/server/firecracker_checkpoint_memory.go`
- `/home/keyang/AKernelWorkspace/AKernel/deploy/akernel/charts/core/values.yaml`
- `/home/keyang/AKernelWorkspace/harbor-tb21-native-lifecycle-20261112/src/harbor/environments/akernel.py`
