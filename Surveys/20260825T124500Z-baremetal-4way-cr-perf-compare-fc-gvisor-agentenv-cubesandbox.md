# BareMetal 四方 C/R 性能实测:AKernel(FC+gVisor) vs AgentEnv vs CubeSandbox

> 调研时间:2026-08-25(Asia/Shanghai);文档时间戳 `20260825T124500Z`。
> 机器:BareMetal(104 vCPU / 187 GiB,kernel 6.8,`/dev/kvm`,关键存储
> `/mnt/sched-xfs` = loop XFS reflink=1,CubeSandbox 的 `/data/cubelet`
> bind-mount 到同一卷——四方共用同一块盘)。
> 缘起:回答三个问题——(1) 之前测的是哪个 runtime;(2) 8GiB 暂停窗口
> ~2.7–3.3s 为什么这么差;(3) 把 gVisor 与 CubeSandbox 补齐成同机实测,
> 给一张公平的四方对照表。前一轮两方对比见
> `20260825T103000Z-baremetal-perf-rough-compare-akernel-cr-agentenv-cubesandbox.md`
> (CubeSandbox 当时未部署)。

## 0. 先回答两个问题

**Q1:测的是哪个 runtime?** 此前 M0–M4 的 AKernel CR 数据全部来自
**Firecracker runtime**(FC fork + sandboxd firecracker handler);gVisor
runtime 此前从未在 sandboxd 下实测过,本文补齐(§2)。

**Q2:8GiB 暂停窗口为什么 ~2.7–3.3s?** 分相数据(M4 U2,strace 佐证):

| 相位 | 耗时@8GiB | 性质 |
| --- | --- | --- |
| guest flush | 0–8ms | vsock sync,best-effort |
| pause(vCPU 停) | ~0 | 可忽略 |
| ledger(clear_refs) | 94–200ms | 记账,≈20ms/GiB |
| write(脏页落页缓存) | 319–394ms | 每窗口 ~523MiB 真脏页 |
| rearm(重开窗) | 13–64ms | 记账 |
| **fsync(sync_all)** | **≈2310ms** | **durability 选择,不是算法开销** |
| overlay clone | ≈0(reflink 后) | |
| resume | ~0 | |

**~70% 的窗口是 artifact fsync**——把内存镜像 sync 到盘的持久化动作。
语义上 resume 并不依赖落盘耐久(artifact 无 manifest 即可弃),把 fsync
挪出暂停窗口(resume 后台补)可把 8GiB 窗口从 ~3.3s 压到 ~0.9s,
已记为 fork 侧后续优化项。对照系里 AgentEnv 的 62–143ms 是 **1GiB 口径
且窗口内不含 fsync**(页缓存 + ublk 异步),不是同类 durability 语义;
记账+写页本身 AKernel 与 AgentEnv 同量级(8GiB 下合计 0.4–0.6s)。

## 1. 四方对照总表(全部同机实测,2026-08-25)

| 维度 | AKernel CR(FC) | gVisor(runsc) | AgentEnv(FC fork) | CubeSandbox v0.6.0 |
| --- | --- | --- | --- | --- |
| 从模板/快照拉起 | restore warm **235ms**(N=10) | sandboxd spawn **287–388ms**;standalone unpark 111ms | fork **≈244ms/child** | **44–64ms**(N=10) |
| 拉起磁盘成本/实例 | **0MiB**(reflink) | 0MiB | ≈305MiB(1GiB 脏) | **0MiB**(reflink) |
| 快照暂停窗口(脏态) | 8GiB:**2.7–2.9s**(fsync 2.3s 主导);剔除 fsync 理论 ~0.9s | anon 全量序列化:0.7ms/MiB(**718ms@1GiB / 2.9s@4GiB**);filestore 线 57ms O(1) | 62–143ms(1GiB,窗口无 fsync) | **266ms**(1GiB anon 脏);静置 138ms |
| 派生/克隆延迟 | warm 235ms | fanout **≈112ms/child**(FICLONE 0ms,md5 ✓) | 244ms/child(API) | from-snapshot **51–91ms**;运行中 clone(n=3) 353–567ms |
| 克隆磁盘成本/child | 0MiB | 0MiB(filestore) | ≈305MiB | ≈20–27MiB(快照工件落盘) |
| 回滚(原地) | —(CLI 无该动作) | — | — | **91–101ms** |
| 增量记账 | soft-dirty 窗口 delta(F6 外部逐页互验一致) | 无内存增量(anon 线单调全量;filestore 线 O(1)) | KVM dirty log(读也计脏) | soft-dirty 窗口 + anon 累计(源码级,见 0824T033000Z) |
| 模板制造 | Full 51.9s@8GiB(一次性) | park 236–282ms(32MiB) | — | OCI→模板流水线 ~2min(异步) |

一句话:**"拉起一个沙箱"上 CubeSandbox 的 mmap 懒恢复(44–64ms)最快,
AKernel(235ms,其中 197ms 是 sha256 兼容校验)与 AgentEnv fork(244ms)
同班,gVisor 最慢;脏内存快照上 AgentEnv(1GiB,62–143ms)与 CubeSandbox
(266ms@1GiB)领先,gVisor 无内存增量是结构性短板,AKernel 的 2.7s@8GiB
主导是 fsync 而非记账(口径=8GiB+同步持久化)。**

## 2. gVisor runsc(本次新测)

### 2.1 sandboxd 集成路径(数据有限,集成不成熟)

- spawn API:287–388ms(N≈10,runsc release-20260810 main 构建;需带
  `containerManager.SetNetworkArgs` 控制方法的 runsc,release-20260706
  stock 没有该 API,会被 sandboxd 拒用)。
- **CR 未能走通**:沙箱在 create/SetNetworkArgs/StartRoot RPC 路径下
  启动后 ~0.1–1s 内静默死亡(runsc debug log 无错误、cgroup memory.events
  全零、非 OOM);`sleep 3600`、dd 脏负载同样死;standalone `runsc run`
  同一二进制 + 同 workload + 同 overlay/网络/cgroup 参数全部存活——
  问题锁定在 sandboxd 的 RPC 启动路径,是集成缺陷不是 runsc 崩溃。
  **此前该路径从未 e2e 验收过**;checkpoint/restore 数字改用 standalone
  挂具(§2.2)。此坑记入待办(sandboxd runsc 集成修复)。

### 2.2 standalone 挂具(cr-bench-bm,上轮 parkd 体系,runsc 20260817 dev 构建,PR#14228 风格 filestore FICLONE)

| 操作 | 数值 |
| --- | --- |
| park 冻结窗口(32MiB 文件脏) | P4 ckpt+snapshot **54ms**;park 全程 236–282ms |
| unpark(restore) | 111ms |
| fanout(从快照克隆) | **≈112ms/child**,FICLONE 0ms,md5 3/3 ✓ |

### 2.3 匿名内存线 scaling(anon_scale.sh,/dev/shm = sentry 匿名内存)

| anon 脏量 | ckpt(冻结窗口) | image 字节 | restore |
| --- | --- | --- | --- |
| 64MiB | 67ms | 68MB | 127ms |
| 256MiB | 192ms | 269MB | 145ms |
| 1GiB | 718ms | 1.07GB | 344ms |
| 2GiB | 1382ms | 2.15GB | 620ms |
| 4GiB | 2927ms | 4.30GB | 1176ms |
| 1GiB 写文件(filestore 线) | **57ms** | **573KB** | 121ms |
| 2GiB 零页 | 581ms | 573KB(零页剔除) | 117ms |

runsc checkpoint 每轮**全量序列化全部应用内存**(≈0.7ms/MiB,无脏页
delta 机制);filestore 线经 FICLONE 已 O(1)。这与 20260824T023535Z
源码级结论完全一致,本次为同机实证。

## 3. CubeSandbox v0.6.0(本次新部署实测)

### 3.1 部署(从源码 commit 3b809d95)

release bundle 自建(builder 镜像 Rust+Go 全编)+ 官方 release 预构建
内核/guest 镜像(kernel-release-260812-1 / guest-image-260820-1),
one-click install 全家桶(systemd + MySQL/Redis/cubeproxy/WebUI 容器)
装在同一台机器,smoke 5/5 绿。踩坑记录(§5)。模板:官方
`sandbox-browser:latest`,1GiB writable,OCI→模板流水线 ~2min。

### 3.2 数据(cubesandbox SDK + cubecli exec 打脏负载)

| 操作 | 数值 | 说明 |
| --- | --- | --- |
| 从模板拉起(N=10) | **44–64ms**,df delta 0MiB | MAP_PRIVATE 懒恢复,restore 时不搬页;首访缺页成本转移到运行期 |
| snapshot create(静置) | 138ms | |
| snapshot create(1GiB anon 脏) | **266ms** | cubecli exec `dd /dev/shm`×2 打脏后 |
| 从快照拉起(N=6) | 51–91ms | 每克隆落盘 ≈20MiB(快照工件,非 reflink 全量) |
| rollback(原地) | 91–101ms | |
| 运行中 clone(n=3) | 353–567ms 总计(≈120–190ms/child) | 含源沙箱 commit |

## 4. 公平性口径(必读)

1. **guest 形态不同**:AKernel/AgentEnv 是 microVM(1–8GiB guest RAM,
   记账在 VMM 侧);gVisor 是进程级沙箱(记账=序列化 sentry 全部应用
   内存);CubeSandbox 是 CH microVM + mmap 懒恢复。数字可比的是量级
   与随脏集的 scaling,不是逐 ms 竞速。
2. **尺寸口径不同**:AKernel 暂停窗口 8GiB guest / 523MiB 每窗口脏;
   gVisor/CubeSandbox 匿名线 1–4GiB 直接脏;AgentEnv 历史数 1GiB。
3. **durability 口径不同**:AKernel 窗口内含 fsync(同步持久化);
   AgentEnv/CubeSandbox 的窗口数字不含等价的同步落盘动作。AKernel
   剔除 fsync 后 8GiB 窗口 ~0.9s,与 CubeSandbox 266ms@1GiB 的差距
   主要是尺寸(8×)而非实现。
4. **AKernel 235ms 拉起里 197ms 是 sha256 兼容校验**(记忆化后可消),
   FC 进程启动+load+agent 握手仅 ~22ms;CubeSandbox 44–64ms 无校验层。
5. gVisor 的 sandboxd spawn 数(287–388ms)含其集成路径开销;
   standalone fanout 112ms/child 更能代表 runsc+reflink 的真实能力。

## 5. 部署踩坑记录(复现用)

**CubeSandbox 构建/安装:**
- builder 镜像 apt.llvm.org 走 IPv6 不通 → `--build-arg
  LLVM_MIRROR_BASE=https://mirrors.zju.edu.cn/llvm-apt`;
- Docker 桥接网络出网大面积超时(mirrors.tencent.com:443、goproxy.cn、
  zju 均从容器内不可达,宿主全通)→ builder-run 加 `--network host`
  (改了 Makefile 第 235 行);Go 代理 `go env -w GOPROXY=goproxy.cn,direct`
  写进持久化的 BUILDER_HOME。
- npm 不存在 → Node 20 官方二进制(npmmirror)+ `npm config set
  registry https://registry.npmmirror.com`(WebUI 是构建期硬依赖)。
- `/data/cubelet` 必须 XFS → bind-mount
  `/mnt/sched-xfs/cubelet-data /data/cubelet`(已写 /etc/fstab)。
- 端口:traefik 占 443 → `CUBE_PROXY_HTTPS_PORT=13443`;cube-egress 的
  openresty 占 9090 与 cube-proxy gRPC 冲突(打包内置冲突,非环境问题)
  → `CUBE_PROXY_GRPC_PORT=19090`。
- 模板镜像必须自带 HTTP 服务并配 `--probe`;`run_code`/SDK code-exec
  需要注入 envd(本机 cubemastercli 无内嵌 envd 二进制,跳过;打脏负载
  改用 `cubecli exec`,平台侧,不依赖 envd)。

**gVisor:**
- sandboxd runsc 需要 `SetNetworkArgs` 控制 API:release-20260706 stock
  没有,必须用 ≥20260810 的构建(cr-bench-bm/bin/runsc-main 可用)。
- config 需要 `[plugin.image]` 段(否则 imagemanager Root required)、
  state/config/*.json 模板;独立网段(10.89)避免 TAP 池与 m2 daemon
  互踩;`pids_max` 默认 64 会 EAGAIN 杀线程(sentry 线程多),需 4096。
- checkpoint-restore CLI 的 start 需要 `-sandbox-id -rootfs -workload-cmd`
  显式传参,req.json 里的 command 不会被用。
- **反复踩**:`pgrep/pkill -f` 匹配 ssh 远端命令自身(本轮又中三次),
  一律用 `^路径` 锚定或按 PID 操作。

## 6. 结论与移交

1. **runtime 答案**:AKernel CR = Firecracker runtime;gVisor 已补测
   (spawn 287–388ms / anon 线 0.7ms/MiB 全量 / filestore 线 O(1))。
2. **暂停窗口答案**:2.7–3.3s@8GiB 的 ~70% 是 artifact fsync(durability
   选择),记账+写脏页仅 0.4–0.6s;fsync 挪出窗口 → ~0.9s(已列 fork
   后续项);与 AgentEnv 的 62–143ms 差距主要是口径(尺寸+fsync)。
3. **竞争力定位**:CubeSandbox 的 mmap 懒恢复 + reflink 是当前拉起
   延迟标杆(44–64ms);AKernel 差距集中在 sha256 校验(可记忆化)与
   FC 进程/agent 握手(≈22ms 底噪);磁盘 O(1) 三方(reflink 系)持平,
   AgentEnv overlaybd 是唯一写穿层(305MiB/child)。
4. **移交待办**:sandboxd runsc 集成静默死亡 bug(§2.1)值得单开
   milestone 修;cube-one-click 部署保留在 BareMetal(下线:
   `/root/cube-install/cube-sandbox-one-click-v0.6.0/down.sh`)。

## 参考

- M4 验收:`AKernel_CR/Docs/plans/20260825T-m4-acceptance.md`
- AgentEnv 同机数据:`Surveys/20260820T133500Z-*`、`20260825T103000Z-*`
- CubeSandbox 机制(源码级):`Surveys/20260824T033000Z-*`、`20260824T023535Z-*`
- gVisor anon 线源码分析:`Surveys/20260821T041720Z-*`(runsc PR#14228)
- 现场:bench 脚本 /root/cube_bench.py、/root/cube_dirty_bench.py、
  /root/m4_gv_bench.sh;日志 /root/cube-bench.log、/root/gv-anonscale.log、
  /root/gv-smoke.log
