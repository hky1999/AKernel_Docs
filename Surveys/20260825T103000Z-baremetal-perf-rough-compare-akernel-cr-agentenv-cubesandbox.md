# BareMetal 三方粗略性能对比:AKernel CR vs AgentEnv vs CubeSandbox

> 调研时间:2026-08-25(Asia/Shanghai);文档时间戳 `20260825T103000Z`。
> 机器:BareMetal(104 vCPU / 187 GiB,kernel 6.8,`/dev/kvm` 可用,存储
> `/mnt/sched-xfs` XFS reflink=1)。
> 缘起:实测对比 AKernel CR(Firecracker fork + sandboxd)与 AgentEnv 在
> 同机的 checkpoint/restore/fork 性能;CubeSandbox 因部署代价(见 §4)
> 以源码级结论参与对比,明确标注**未在本机实测**。

## 0. 结论速览

| 维度 | AKernel CR(本机实测) | AgentEnv(本机实测) | CubeSandbox(源码级,未实测) |
| --- | --- | --- | --- |
| 从模板恢复/克隆延迟 | **restore warm ≈235ms / cold ≈391ms**(1GiB 模板,N=10) | fork ≈244ms/child(API 批量 3 child 732ms,1GiB 脏 guest) | 源码同为 MAP_PRIVATE mmap 懒恢复 + FICLONE,量级应与上两者同班 |
| 克隆磁盘成本 | **0MiB/实例**(XFS reflink 同卷,df 实测 N=10) | **≈305MiB/child**(1GiB 脏 guest,overlaybd.commit ≈959MB/次快照) | FICLONE 设计上 O(1)(与 AKernel 同机制) |
| 增量 checkpoint 暂停窗口 | 8GiB ≈2.7–3.3s,**主导是 artifact fsync(~2.3s)**;剔除后 ~0.9s(后续优化项) | 62–143ms(20260820T 同机实测,KVM dirty log) | clear_refs 全 PTE 遍历"multi-GiB 数百 ms 级"(官方注释口径),源码级 |
| 脏集记账 | soft-dirty 窗口 delta(与 CubeSandbox 同机制,F6 端点外部逐页互验一致) | KVM dirty log + VMM 位图(读也计脏) | soft-dirty 窗口 delta + anon 累计集 |
| 恢复后内存共享 | ✓(RSS 29MiB,Shared_Clean 29.2MiB@1GiB) | ✓(children 共享 parent mem_overlaybd 层) | ✓(同模板 memory 并发 MAP_PRIVATE,页粒度 CoW) |
| 数据保真 | sha256 兼容元组 + 模板不可变校验 | fork children md5 全一致(实测) | — |

一句话:**稳态"从模板拉起一个沙箱"这件事,三方都到了 200–400ms/实例、
磁盘 O(1)(AgentEnv 除外:overlaybd 快照把 ~脏集字节实打实写穿一层)
的同一量级;当前真正拉开差距的是 8GiB 大内存下的 checkpoint 暂停窗口
——AKernel 的 ~3.3s 里 ~2.3s 是 durability 选择(fsync),不是记账或
拷贝开销,记账本身(94–200ms@8GiB)与 AgentEnv 的 dirty-log 收割同量级。**

## 1. AKernel CR(M4 验收数据,2026-08-25 采集)

环境:sandboxd 59148ee + FC fork bda13937f,1GiB 模板 7ceb6174dce10d96 /
8GiB 模板 c1f68bf3d6cc5339,filestore 普通目录模式落 `/mnt/sched-xfs`
(模板与 overlay 同一 reflink 文件系统——这是 M4 U1 的关键部署形态)。

| 指标 | 数值 | 说明 |
| --- | --- | --- |
| restore warm avg | **235ms**(worst 241ms,N=10) | 分相:instantiate≈197ms(64MiB overlay sha256 校验,正确性代价)+ vmm_ready 11ms + load 3ms + agent 8ms |
| restore cold(首个) | 391ms | 含 page cache 冷路径 |
| 磁盘增量/实例 | **0MiB**(df,N=10) | FICLONE reflink;du 会双计共享 extent,以 df 为准 |
| 8GiB 增量链暂停窗口 | 2742–2859ms(snapshot 相)+ overlay clone(reflink 后≈0)+ seal ~198ms(窗口外) | 分相:ledger 94–200ms(≈20ms/GiB)/ write 319–394ms(≈523MiB/窗口)/ rearm 13–64ms / **fsync ≈2310ms(strace 证实)** |
| Full 模板制造(8GiB) | 51.9s | 一次性成本,后续派生全部走 reflink |
| 脏账本正确性 | F6 端点 134097 == 外部 pagemap 134097(逐页) | 两个独立账本互验 |

## 2. AgentEnv(同机实测)

分两批:fork 路径为今日新采(`/root/AgentEnvWorkSpace/aenv_fork_eval.sh`,
aenv-server Docker 单节点);pause/restore 为 20260820T133500Z survey 的
同机数据。

| 指标 | 数值 | 说明 |
| --- | --- | --- |
| fork API(3 children,1GiB 脏 guest) | **732ms ≈244ms/child** | `POST /sandboxes/{id}/fork {"count":3}` |
| fork 磁盘增量 | 936052KiB ≈914MiB ≈**305MiB/child** | overlaybd.commit ≈959MB/次快照——脏集字节实打实落盘,无 reflink 吸收 |
| fork 数据保真 | 3/3 children md5 一致 | ✓ |
| checkpoint pause(历史) | 62–143ms | KVM dirty log 记账近零,收割 O(脏) |
| restore(历史) | 80–110ms | mem 层 mmap 懒恢复 |

坑:aenv-server 的 snapshot backend 4 天 uptime 后 Connection refused,
`docker restart aenv-server` 恢复(采数前先探活)。

## 3. 三方差异的根源(源码级)

1. **记账线**:AgentEnv = KVM dirty log(PML 硬件记账近零,但读也计脏、
   单调累积);AKernel CR 与 CubeSandbox 同走 soft-dirty 窗口真 delta
   (读不计脏、每窗口重置),代价是 clear_refs 全 PTE 遍历——本机实测
   ≈20ms/GiB,CubeSandbox 源码注释的"multi-GiB 数百 ms"口径一致。
2. **代际共享底座**:AKernel 与 CubeSandbox 都是 FICLONE(XFS reflink),
   磁盘 O(1);AgentEnv 是 overlaybd 快照链,每代把脏集写穿一层
   (305MiB/child 实测)——换 ublk/NBD 设备的代价。
3. **暂停窗口主导项不同**:AgentEnv 的 62–143ms 里没有 fsync 成本(页缓
   存 + ublk 异步);AKernel 的 ~3.3s@8GiB 主导是 artifact `sync_all()`
   (~2.3s)。这是 durability 选择而非算法差距:把 fsync 挪出暂停窗口
   (resume 后台补,artifact 无 manifest 即可弃,语义可守)后理论值
   ~0.9s,已记为 fork 侧后续优化项(M4 总结移交)。
4. **AKernel 独有**:restore 侧 instantiate 的 ~197ms 是 vmstate+overlay
   的 sha256 兼容校验(按模板 id 记忆化可消);CubeSandbox 无此校验层,
   但也没有 binary/kernel/initrd 三元组钉死的跨版本拒载语义。

## 4. CubeSandbox 为何未实测(决策记录)

`/root/CubeSandboxWorkSpace/CubeSandbox`(commit 3b809d95)只有源码,
无预构建 release bundle。one-click 部署路径:

1. 构建侧:`build-release-bundle-builder.sh` 需编 Rust
   `containerd-shim-cube-rs`、Go `cube-runtime`/Cubelet、guest 镜像
   (cube-init)+ cube-agent.ext4 + 收集 vmlinux;
2. 目标侧:`install.sh` 装 systemd 全家桶(CubeMaster/CubeOps/
   cubeproxy/lifecycle-manager/WebUI)+ docker compose 起 MySQL/Redis,
   落 `/usr/local/services/cubetoolbox`。

对一台同时跑 aenv-server、kind(控制面)、akernel traefik/registry、
sandboxd 的共享机器,侵入面(systemd 单元 + MySQL/Redis 端口 + 大体积
构建)远超"粗略比较"的收益,且构建时长不可控。**结论:不部署**;
其性能特征以 20260824T033000Z(机制)+ 20260824T023535Z(四方对照)
两份源码级 survey 参与对比。若后续需要实测,建议在独立 VM/容器环境
跑 one-click(README 标注支持 install-compute 单算力节点模式)。

## 5. 口径注意事项

- AKernel restore 235ms 与 AgentEnv fork 244ms **不是同一动作**:前者是
  "从模板恢复新实例"(磁盘 reflink + mmap 懒加载),后者是"从运行中
  父沙箱 fork"(含父快照落盘成本分摊)。粗略比较看量级即可,两者恰好
  同班纯属工程收敛,不是同语义竞速。
- AgentEnv 磁盘 305MiB/child 是 **1GiB 脏 guest** 的口径;AKernel 0MiB
  是 reflink 口径,du 会把共享 extent 双计(640M vs df 0),横向比较
  一律用 df。
- AKernel 暂停窗口是 8GiB 口径,AgentEnv 历史数据是 1GiB 口径,未做
  同尺寸对齐;8GiB 下 AgentEnv 的 dirty-log 收割与 fsync 策略如何放大
  未测,不外推。

## 参考

- M4 验收:`AKernel_CR/Docs/plans/20260825T-m4-acceptance.md`、
  `20260825T-m4-phase-summary.md`
- AgentEnv 同机历史:`Surveys/20260820T133500Z-baremetal-agentenv-substrate-deployment-cr-verification.md`
- CubeSandbox 机制:`Surveys/20260824T033000Z-cubesandbox-pagemap-softdirty-acquisition-source-survey-and-fc-fork-recommendation.md`、
  `Surveys/20260824T023535Z-cr-vs-guest-memory-fc-agentenv-gvisor-cubesandbox-anon-rwfs-line-survey.md`
