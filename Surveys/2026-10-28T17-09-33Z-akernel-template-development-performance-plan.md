# AKernel Template 服务开发与性能优化计划——参考 AgentENV 与 OSDI’25 AFaaS

调研日期：2026-10-29（Asia/Shanghai）。代码基线固定到下文的提交，避免把上游后续变化当成当前能力。本文是开发与实验计划；本轮完成了源码、接口和论文核对，没有重新部署集群或运行性能实验。文中新增 API、阶段目标及优化收益均为建议，不能作为已交付能力或实测结果。

## 1. 建议先做什么

AKernel 可以提供与 `aenv template list`、按 template ID 启动 sandbox 类似的体验。第一步应当是：**在现有快照能力上补一个有租户隔离、版本和生命周期的模板目录，再接通镜像初始化与发布流程。** 现有 SDK 已有可复用快照和从快照创建新环境；不需要从头实现 checkpoint 存储、传输、节点缓存或 sandboxd 的恢复接口。[SDK 实现](https://github.com/inclusionAI/AKernel/blob/5ded29d5809f7f279c7ae122b3312d6912207fc6/sdk/python/akernel_sdk/sandbox.py#L453)

模板目录通过 AKernel 现有 server address 和 token 暴露给用户；目录、OCI 镜像、checkpoint 文件、节点缓存分开管理。继续使用 ACR 等 OCI Registry 存放基础镜像，使用 Agent DX 已配置的 checkpoint store 存放运行状态。**不必为了 template 功能再实现一个 Docker Registry。** 但服务端需要负责模板记录、构建任务、制品引用、授权、发布状态及回收之间的一致性。

性能工作分两层推进：先启用并验证现有文件 reflink 路径、补齐端到端测量、减少冷节点取数及并发争用；再研究驻留 seed、分层初始化和内存共享。论文 AFaaS 的重要启发是同时优化控制路径、资源争用和用户初始化，不能把它理解成“有了 FICLONE 就能达到几毫秒”。[论文与材料](https://www.usenix.org/conference/osdi25/presentation/chai-xiaohu)

第一版交付范围：租户内 template 导入、查询、分页列举、删除；不可变 revision；从模板启动独立 sandbox；持久引用防误删；异步构建和可诊断失败；SDK/CLI 示例及隔离、回收、性能基准。完整 E2B 协议兼容和真正的跨实例物理内存 CoW 分开立项，不阻塞这一版。

## 2. AgentENV 的 template 实际是什么

结合文档和固定提交的实现，AgentENV 的 template 是**服务端登记、可用于恢复新 sandbox 的初始化环境制品**。它的目录不等于宿主机 `docker image ls`，也不限定为官方 seed 镜像。

| 用户动作或对象 | AgentENV 的实现含义 | 对 AKernel 的启发 |
| --- | --- | --- |
| `aenv list` | 列举 sandbox | 对应运行实例目录，与模板目录分开 |
| `aenv template list` | 查询服务端模板记录，底层来自 snapshot repository 的 template 过滤 | 不能以某个节点是否缓存镜像作为目录真相 |
| `aenv pull <OCI image>` | 导入 OCI 镜像，初始化环境并发布 template | 可以接 Docker Hub、私有 Registry，不要求用户先手工上传 checkpoint |
| `aenv build <context>` | 用 BuildKit 构建，再初始化并发布 template | 镜像构建成功和模板运行就绪是两个阶段 |
| template ID | 创建记录时分配的 UUIDv7；构建未完成或失败也可以已有 ID | ID 存在不代表可以启动；必须检查 Ready 状态 |
| `Sandbox.create(template_id)` | 查找可运行 template 制品，再恢复一个新 sandbox | template ID 是目录入口，sandbox ID 是新实例身份 |
| OCI rootfs 与运行状态 | 基础层可继续引用 Registry；内存、VM 状态及 rootfs 增量由 snapshot repository 管理 | 镜像站和运行状态仓库职责不同 |

AgentENV 当前实现中 template ID 与 build ID 共用记录 ID，Ready 后关联 committed snapshot；这是一种实现选择，不要求 AKernel 也把这些 ID 合并。其 repository 可使用本地 POSIX 或兼容 S3 的后端，节点缓存也不是模板唯一副本。标准 OCI 的导入包含转换步骤；不能把任意 Docker Hub 镜像直接等同于已具备懒加载的 OverlayBD 制品。[模板 API 源码](https://github.com/kvcache-ai/AgentENV/blob/00627594cc01546d6d0c3434b5bd477bb2ca1e8d/src/api/impls/template.rs#L874)、[sandbox 恢复入口](https://github.com/kvcache-ai/AgentENV/blob/00627594cc01546d6d0c3434b5bd477bb2ca1e8d/src/api/impls/sandbox.rs#L747)、[snapshot catalog](https://github.com/kvcache-ai/AgentENV/blob/00627594cc01546d6d0c3434b5bd477bb2ca1e8d/src/snapshot/catalog.rs)、[按需加载说明](https://kvcache-ai.github.io/AgentENV/latest/getting-started/on-demand-loading.html)

AgentENV 对 E2B SDK 的支持来自服务端兼容 API；不是把自有 Python 类的方法改成同名就自然兼容。AKernel SDK 提供相近接口，与让未修改的 `pip install e2b` 直接连接 AKernel，是两个交付层次。后者还需兼容创建、认证、响应字段、命令/文件传输及网络访问协议。[AgentENV E2B 接入说明](https://kvcache-ai.github.io/AgentENV/latest/integration/e2b.html)

## 3. AKernel 当前基线与缺口

### 3.1 代码版本边界

| 组件 | 本文核对的版本 | 说明 |
| --- | --- | --- |
| AKernel develop | `5ded29d5809f7f279c7ae122b3312d6912207fc6` | 已包含 SDK 生命周期与 C/R PR #128；不代表现有集群自动更新到该版本 |
| SDK 源码版本 | `0.2.0rc3`；依赖 `adx-environment==0.1.0rc3` | 是源码版本核对，不是本轮确认的包仓库发布状态 |
| AKernel 固定的 Agent DX | `555c7478b38b59246005380355a50cbeca5db475` | 后端能力以这个 gitlink 为准，不混用 Agent DX master 的新功能 |
| sandboxd | `91d9d05edb1b5ea36509a9e2504729daf14cde38` | 保留现有网络和 C/R 路径 |
| runsc bundle | `release-20261012.0-akernel.1` | 对应 gVisor `cacbe3be37ecc312f765ed76fed9ace0734dd11f`；部署时还需核验实际二进制和校验和 |
| AgentENV 对照源码 | `00627594cc01546d6d0c3434b5bd477bb2ca1e8d` | 仅作设计对照 |

版本来源：[AKernel 构建固定方式](https://github.com/inclusionAI/AKernel/blob/5ded29d5809f7f279c7ae122b3312d6912207fc6/builder/node.Dockerfile#L40)、[runtime 构建](https://github.com/inclusionAI/AKernel/blob/5ded29d5809f7f279c7ae122b3312d6912207fc6/builder/runtime.Dockerfile#L6)、[sandboxd runtime 固定](https://github.com/inclusionAI/sandboxd/blob/91d9d05edb1b5ea36509a9e2504729daf14cde38/third_party/runtime-versions.env#L18)。

### 3.2 已有能力应直接复用

| 层次 | 当前能力 | 本项目需要增加或确认的部分 |
| --- | --- | --- |
| AKernel SDK | 创建、查询、列举、删除快照；`create(snapshot_id)` / `from_snapshot`；`fork(count=N)` | Template 对象、目录、构建操作及显式 template 创建入口；现有位置参数语义保持兼容 |
| SDK fork | 一次捕获快照，再逐个创建副本 | 并行度控制和后端批量创建需要单独评估；目前不是原生 batch fork |
| SDK Dockerfile 启动 | 支持明确限定的指令子集 | 不是完整 OCI/BuildKit 镜像构建器；第一版不能假定支持任意 Dockerfile 或完整镜像配置继承 |
| AKernel CLI | 已有实例生命周期命令 | 尚需 `ak template ...` 命令组 |
| ADX coordinator | 租户作用域 snapshot 目录、状态和引用、恢复前持久占用、GC | Template revision 的持久 owner、构建状态机和发布协议 |
| ADX 存储 | Local、S3、DistributedFs checkpoint access；对象缓存已有下载合并、校验、租约和 LRU | 复用后端；验证容量、跨节点可用性、放置策略及目录规模 |
| sandboxd | Checkpoint；正常 Start 携带 checkpoint_info 恢复 | 无需新增另一套 restore RPC；产品目录应留在上层 |
| sandboxd 资源路径 | 网络与 cgroup 分配已有并行；TAP/IP 池及租约回收已有实现 | 测量实际命中率、尾延迟和持续运行泄漏，不重复建设第一版资源池 |
| runsc | 文件 filestore FICLONE 保存及恢复时 clone-on-adopt 已有 | 默认未打开该保存模式，需要配置、文件系统及兼容性验证 |

SDK 快照 `names` 当前是标签，不是原子 alias 或版本发布协议。ADX 已有的 Agent `TemplateVersion` 面向 agent 的 image/resources/service/probes 配置，不等于“已初始化的 Environment 快照模板”；新功能应放在 Environment 域，必要时让 Agent 模板引用它。[SDK 类型](https://github.com/inclusionAI/AKernel/blob/5ded29d5809f7f279c7ae122b3312d6912207fc6/sdk/python/akernel_sdk/types.py#L105)、[Dockerfile 子集](https://github.com/inclusionAI/AKernel/blob/5ded29d5809f7f279c7ae122b3312d6912207fc6/sdk/python/akernel_sdk/_dockerfile_launch.py#L24)、[Agent TemplateVersion](https://github.com/openJiuwen-ai/agent-dx/blob/555c7478b38b59246005380355a50cbeca5db475/agent/crates/core/src/lib.rs#L118)

## 4. 论文中哪些结论适合借鉴

参考论文：Chai et al., *Fork in the Road: Reflections and Optimizations for Cold Start Latency in Production Serverless Systems*, OSDI 2025。下表页码按用户提供的 21 页 PDF 从 1 开始计数，含封面；同时给出章节/图号，避免网页书目页码与 PDF 页脚不一致。

| 论文证据 | 数据或机制 | 对本项目的意义与边界 |
| --- | --- | --- |
| §2.1，Fig.4–5，PDF 第 4 页 | 请求中超过 95% 是热请求，但超过一半函数的冷启动概率大于 0.75 | 请求加权和模板加权结果不同；需同时统计热门模板与长尾，不能只报全局均值 |
| §2.2，Fig.6–7，PDF 第 5–6 页 | 控制路径约 18–25 ms；示例 runtime binary load 为 18.02 ms | 快照做快以后，RPC、二进制启动和控制路径仍可能主导 |
| §2.2，Fig.8，PDF 第 6 页 | 串行 clone 约 1.45 ms；×24 并发下最坏接近 418 ms | 418 ms 是最坏样本，不是平均值；必须测并发下 namespace、网络和内核锁争用 |
| §4.1，Fig.9，PDF 第 8–9 页 | FRI 区分转发型 shim-call 和实际 service-call，后续激活直接调用 seed | 借鉴缩短控制路径；不等于删除调度、鉴权、就绪检查或所有 RPC |
| §4.2，PDF 第 9 页 | veth/cgroup 池、初始化前移、减少部分共享内核路径争用 | AKernel 已有部分资源池；先定位缺口。共享 host netns/IPC 的安全前提不能直接照搬 |
| §4.3，Fig.10，PDF 第 9–10 页 | L0 guest OS、L1 语言运行时、L2 用户代码 seed tree；物理内存 CoW | 可指导分层初始化，但文件 reflink 和多次普通 restore 本身不保证这类内存共享 |
| §6.2，Fig.11–12，PDF 第 11–12 页 | 短函数串行 E2E 平均加速 3.76–6.68 倍；并发 JS 的 cold start 为 6.97–14.55 ms，E2E 为 16.34–39.56 ms | cold start 与 E2E 不能混报；不能作为 AKernel 对外承诺 |
| §6.2，PDF 第 11 页 | 长执行函数 E2E 平均仅加速 1.05–1.14 倍 | 必须保留低收益场景，不能用初始化重的样本代表所有 Agent 任务 |
| §6.5–6.6，PDF 第 13 页 | L2 seed 内存节省 28.11%–84.91%；生产函数 startup 为 5.45–9.41 ms | 取决于工作负载和共享机制；生产结果不是 5 ms 的客户端 E2E |
| §8–9，PDF 第 14–15 页 | fork 曾复用缓冲随机数；单 seed clone 串行；池化和 seed 占用也会产生争用；动态 seed 扩缩容尚未实现 | 子实例身份与随机性需要回归；多 seed、预算和动态淘汰是我们要验证的后续设计 |

论文评测使用 24 核 Xeon Platinum 8163、512 GB 内存、Linux 5.10；其 CataOnly 基线已包含 §5 增强。与 AKernel 的节点规格、runtime 和入口链路不同，不能只凭同为 Linux 5.10 或 gVisor 就移用绝对延迟。论文 E2E 起点是节点收到扩容请求，终点包括函数执行返回；本文另设客户端 SDK 的端到端指标。

论文 §5 的 EPT 优化依赖相应虚拟化平台；不能直接当作 systrap 优化。其 handler 返回后提前销毁适用于特定无状态 FaaS 生命周期，不能在 Agent 的一次命令返回后销毁整个 sandbox。恢复同一逻辑实例时应保留任务进度；从任何模板或可复用快照派生新实例时，无论公私有，都必须按新实例契约重建身份和连接。应用状态是否重置应与运行时身份更新分开约定。

资料：[论文主页](https://www.usenix.org/conference/osdi25/presentation/chai-xiaohu)、[论文 PDF](https://www.usenix.org/system/files/osdi25-chai-xiaohu.pdf)、[AFaaS traces](https://github.com/antgroup/AFaaS)。本地参考 PDF SHA-256：`5981a313888e9135386dc6f389fa4f57e4df244cf37556359caade75fa513a95`。

## 5. 推荐架构：目录、构建和制品分层

```mermaid
flowchart TD
    Client[AKernel SDK / ak template / Harbor] --> API[ADX gateway：统一入口与租户鉴权]
    Compat[可选 E2B 兼容入口] --> API
    API --> Catalog[Coordinator：Template / Revision / BuildAttempt]
    Catalog --> Queue[持久构建队列与状态协调]
    Queue --> Builder[隔离的初始化环境 / BuildKit worker]
    Builder --> Registry[现有 OCI Registry：镜像与 Nydus 层]
    Builder --> Capture[现有 checkpoint 发布流程]
    Capture --> Store[现有 ADX checkpoint store]
    Catalog --> Create[解析 Ready revision 并持久占用 snapshot]
    Create --> Node[调度至兼容节点 / 制品缓存]
    Store --> Node
    Registry --> Node
    Node --> Runtime[sandboxd / runsc：恢复新实例]
```

**代码归属建议：**AKernel 仓库负责 SDK、CLI、部署配置、集成和基准；统一服务端目录与状态协调扩展到固定版本的 Agent DX gateway/coordinator。sandboxd 保持运行时执行器职责。不能仅提交一个 SDK 方法就宣称全局模板目录已完成；服务端部分需与 Agent DX 维护方一起合入。若短期无法上游合入，临时独立服务也必须明确持久状态与鉴权边界，避免 SDK 在本地维护“全局列表”。

| 对象 | 保存的内容 | 管理位置与生命周期 |
| --- | --- | --- |
| OCI Image | rootfs、镜像配置、digest | 继续由 Registry 管理；tag 在构建时解析为 digest |
| Template | 租户、逻辑名称、可见性、revision 入口 | coordinator 持久目录；不是某个节点缓存 |
| TemplateRevision | 不可变 image digest、snapshot ID、recipe hash、资源形状、默认网络策略、runtime/ABI、架构、存储位置约束 | 发布后不可原地换制品；更新产生新 revision |
| BuildAttempt | 操作 ID、输入、阶段、日志、错误、deadline、幂等键与清理状态 | 持久任务；可重连观察，不依赖提交客户端存活 |
| Snapshot | 内存与 runtime 状态、可写层制品及引用关系 | 复用 ADX snapshot 目录和 CheckpointAccess |
| Alias | 如 `python-tools/stable` 到 Ready revision 的映射 | 原子切换；一次创建解析后固定 revision |
| Node cache / resident seed | 可丢失的制品缓存或未来的驻留初始化 seed | 受节点资源预算限制；不是唯一真相 |
| Sandbox | 独立运行实例，具有自己的 ID、网络、可写状态 | 复用已有实例生命周期 |

Catalog 元数据复用 coordinator 的持久存储/CAS 模式，不新增第二套制品数据存储。现有 snapshot list 在 Redis 读取后解码、过滤和排序，再做 RPC 分页；需要先测 1k/10k/100k 记录规模，再决定模板目录是否需要额外索引，不能把接口有分页当成存储查询已经可扩展。[现有目录实现](https://github.com/openJiuwen-ai/agent-dx/blob/555c7478b38b59246005380355a50cbeca5db475/platform/coordinator/src/storage/snapshots.rs#L145)

本地 checkpoint 只能在满足 source-node 约束的节点恢复；有全局 ID 不等于可跨节点使用。第一版可显式展示 `local_only/source_node`，共享发布则要求兼容的 S3/DistributedFs 配置与存储 alias，并在启动前校验 runtime 兼容性。[存储接口](https://github.com/openJiuwen-ai/agent-dx/blob/555c7478b38b59246005380355a50cbeca5db475/platform/crates/checkpoint-storage/src/lib.rs#L30)、[恢复放置](https://github.com/openJiuwen-ai/agent-dx/blob/555c7478b38b59246005380355a50cbeca5db475/platform/coordinator/src/rpc/cloning.rs#L44)

## 6. 建议 API 与兼容策略

以下均为待开发接口，用于确定第一版契约；不是当前可直接安装运行的示例。

```python
from akernel_sdk import Sandbox, Template

# 将已有可复用快照登记成一个不可变模板 revision。
revision = Template.import_snapshot(
    snapshot_id="<snapshot-id>",
    name="python-tools",
)

# 目录只返回当前租户有权限看到的对象。
for item in Template.list(limit=20).next_items():
    print(item.template_id, item.revision_id, item.status)

# 显式 template 参数，避免改变现有位置参数的含义。
sandbox = Sandbox.create(template=revision.revision_id)
try:
    print(sandbox.commands.run("python -V").stdout)
finally:
    sandbox.kill()

# 后续提供：标准镜像 -> 初始化 -> readiness -> snapshot -> revision。
operation = Template.build(
    image="registry.example.com/team/python@sha256:<digest>",
    name="python-tools",
    init_command="python -c 'import json, ssl'",
    ready_command="test -x /usr/bin/python3",
    idempotency_key="<caller-generated-key>",
)
ready = operation.wait(timeout=600)
```

`init_command` 完成不等于 Python 模块会留在一个未来不存在的进程里。若目标是保存已 import 的解释器或浏览器进程，需要启动并保持实际服务/进程，检查其就绪后捕获；一次性初始化命令适合安装、生成缓存和准备文件。模板 recipe 应区分这两种情况，避免“执行过 import 就自然加速后续任意进程”的错误预期。

接口决策：

1. 保留当前 `Sandbox.create(snapshot_id)` 与 `Sandbox.from_snapshot(snapshot_id)`。新增 `template=`，与 `snapshot_id`、`image` 互斥；不通过 UUID 外观猜类型，也不在查询失败后自动尝试另一类 ID。
2. Template ID、revision ID、build operation ID、snapshot ID、sandbox ID 分开。模板目录可以展示其关联关系，但授权不依赖用户猜中某个底层 ID。
3. 名称/alias 在服务端解析；创建响应记录最终 revision，便于复现。明确保留版本启动和 alias 启动两种入口。
4. `Template.get/list/delete` 与构建 `get/watch/cancel` 分开。第一版删除默认先下架；仍在使用的 snapshot 不强删。结构化错误区分 NotReady、NotFound、Forbidden、IncompatibleRuntime、LocalityUnavailable、CapacityExceeded 和 BuildFailed。
5. 首版只承诺已验证的资源形状；恢复前检查 CPU/内存、runtime、架构、挂载和网络约束。不能把从 checkpoint 创建理解为任意变更所有 create 参数。
6. 可选 E2B 兼容入口接收协议里的 `templateID` 并显式解析目录，保留其 template 语义；AKernel 原生 SDK 的旧位置参数不改。兼容版本和端点矩阵另行列出并测试。

TemplateRevision 必须持久保存默认网络策略，由可信的服务端解析器在每次创建时显式下发，并定义调用方可否覆盖。当前 SDK 从快照恢复时，未显式传入 `network_policy` 会使用后端默认策略；不能从捕获的进程/文件系统状态推断宿主机 ACL 已继承。受限模板不得因用户漏传参数而放宽限制；回归覆盖“受限源环境 → 模板 → 新实例”的实际出站访问。[当前恢复参数契约](https://github.com/inclusionAI/AKernel/blob/5ded29d5809f7f279c7ae122b3312d6912207fc6/sdk/python/akernel_sdk/sandbox.py#L868)

建议 CLI：

```sh
# 以下为拟议命令，不是当前已存在的命令。
ak template import-snapshot <snapshot-id> --name python-tools
ak template import-image <image-ref> --name python-tools
ak template list
ak template get <template-or-revision-id>
ak template watch <build-operation-id>
ak template build . --file Dockerfile --name python-tools
ak template delete <template-or-revision-id>
```

`build Dockerfile` 应在真正接入 BuildKit 后开放完整语义；此前若提供受限 recipe，必须在参数、文档和错误中显式说明支持范围。可复用现有 buildkit-service 做 OCI 构建与 Nydus 输出，不另起一套不完整 Dockerfile 解释器。服务端接管构建时需使用受控的 builder 凭据与 secret mount，不能把 Registry 或模型凭据烘焙进公共模板。

## 7. 发布、引用和回收协议

### 7.1 状态与失败恢复

建议 BuildAttempt 状态为 `queued → building → publishing → ready`，失败为 `error/cancelled`；删除为 `deleting → deleted`。现有 snapshot 自己仍沿用 Ready/Deleting/Deleted，不把业务构建中状态硬塞进可恢复快照对象。目录可在构建开始时返回 ID，但只有 Ready revision 可创建 sandbox。

发布流程：验证输入及租户权限 → 分配 operation/幂等键 → 隔离构建与初始化 → 明确 readiness → 捕获并发布现有 snapshot → 为 revision 建立持久引用 → 持久写入 Ready revision → CAS 更新 alias → 清理 builder。对外 Ready 必须发生在制品完整、校验和持久化契约满足之后；不能将本地 checkpoint 返回与远端发布完成混为一谈。

构建任务使用租约、fencing token、服务端 deadline 与可重试阶段；coordinator/worker 重启后可以重新协调。请求超时后先按 operation ID 查询，不盲目再建一份。快照调用结果不确定时保留可查的源环境/操作关联，避免把仍可能使用的环境或制品提前回收。取消和失败要记录实际完成了哪些资源，重试清理必须幂等。

### 7.2 必须补齐持久引用

ADX 已有 `Restore { environment_id }` 引用，以及带 `node_id` 的 `Template { node_id, template_id }` 引用。后者不是一个天然适合全局、租户模板目录的 owner。建议增加租户 revision 的持久引用类型，或等效的明确所有权记录；**不要伪造一个 node ID 来冒充全局目录引用。**[现有引用模型](https://github.com/openJiuwen-ai/agent-dx/blob/555c7478b38b59246005380355a50cbeca5db475/platform/crates/core/src/snapshots.rs#L5)

持久引用先建立，再将 revision 发布为 Ready。删除模板先阻止新的解析/创建，再协调已经获准的创建操作，最后释放目录引用；snapshot 的实际回收继续尊重运行实例和后台读取引用。SDK 直接删除被模板引用的 snapshot 时应返回明确占用错误，不能绕过保护。

创建的获准点必须持久化，并与 revision 的删除状态排序：在同一 coordinator 事务或具备持久 fencing 的串行边界内，校验 revision 仍可启动，并为稳定的 request/environment ID 登记创建意图或取得对应 Restore 引用。删除在相同边界关闭新准入；已获准操作必须完成到 Restore 引用的持久交接或确定回滚，才允许释放 revision pin。重启后按意图记录继续协调，不能只依赖内存中“正在创建”的计数；简单的 `GET revision → create(snapshot_id)` 两步调用不具备这一保证。现有 ADX claim 已有 Restore 引用获取流程，可复用。

跨记录发布无需先引入新的分布式事务系统，但必须有 CAS、确定的 operation/revision 标识与可恢复协调器：解决“已占用但未发布”的孤儿引用、“已发布但 alias 未切换”等中断点。为每个中断点补故障注入测试。

### 7.3 制品可用性与隔离

复用现有对象缓存的单次下载、租约及 LRU。DistributedFs 在普通恢复路径复用校验与按需路径访问，不额外全量复制；但 runsc reflink artifact 的 clone-on-adopt 会在 artifact 目录内创建临时副本并执行 FICLONE，必须单独验证该文件系统支持。对不支持的共享后端，需显式开发并验收本地 materialization/cache 路径，或使用另行生成的 full artifact/profile；不能默认把共享存储与 reflink restore 直接组合，也不能静默改成会消费或修改源制品的 adoption。后台加载期间即使 sandbox 已对外 Ready，内存镜像等制品仍可能被读取，不能据此提前删缓存。[对象缓存](https://github.com/openJiuwen-ai/agent-dx/blob/555c7478b38b59246005380355a50cbeca5db475/platform/crates/checkpoint-storage/src/object/cache.rs#L96)、[共享文件系统访问](https://github.com/openJiuwen-ai/agent-dx/blob/555c7478b38b59246005380355a50cbeca5db475/platform/crates/checkpoint-storage/src/filesystem.rs#L24)、[恢复前引用](https://github.com/openJiuwen-ai/agent-dx/blob/555c7478b38b59246005380355a50cbeca5db475/platform/coordinator/src/rpc/claims.rs#L347)、[adopt 文件 clone 实现](https://github.com/akernel-dev/gvisor/blob/cacbe3be37ecc312f765ed76fed9ace0734dd11f/runsc/container/filestore_snapshot.go#L172)

模板发布源应是干净、可共享的初始化环境，不含某个用户的 LLM key、登录态、任务对话及已经认证的外部连接。租户权限从 gateway 到目录、snapshot、builder 日志及制品访问贯穿校验。AgentENV 当前示例的认证模型不能直接代替 AKernel 的多租户授权设计。

## 8. 性能优化路线与优先级

### 8.1 三种机制分别衡量

| 机制 | 优化对象 | 不应宣称的效果 |
| --- | --- | --- |
| Nydus / OCI 懒加载 | 只读镜像层分发、按需读取与缓存 | 不等于已经初始化了应用，也不自动共享所有应用内存 |
| runsc filestore FICLONE | 可写文件 backing 的快照和恢复副本；共享文件 extents | 不是应用内存 dirty-page 增量 checkpoint；逻辑文件大小不是实际独占空间 |
| 驻留 seed / 物理内存 CoW | 多个新实例共享预初始化内存，按写入复制 | 不能仅凭从同一个 checkpoint 恢复多次就认定已实现 |

### 8.2 优先级 A：先验证已有 fast path 和测量边界

固定 sandboxd 版本已支持 `[plugin.runtime.runsc] checkpoint_mode = "reflink"`：保存时跳过 filestore 页序列化并 FICLONE；恢复时使用 `--filestore-clone-on-adopt=true`，每个实例获得独立 CoW backing。当前 AKernel 默认配置仍是 `background_restore=true`，没有配置 checkpoint_mode；默认 filestore 为 ext4，`filestore_xfs_enabled=false`。所以“代码已有实现”和“集群正在使用”必须分开。[runsc C/R 契约](https://github.com/inclusionAI/sandboxd/blob/91d9d05edb1b5ea36509a9e2504729daf14cde38/doc/checkpoint-restore.md#L54)、[当前 standalone 默认配置](https://github.com/inclusionAI/AKernel/blob/5ded29d5809f7f279c7ae122b3312d6912207fc6/deploy/standalone/config/sandboxd_config.toml#L37)

第一轮操作计划：

1. 记录节点实际 runtime bundle、runsc 校验和、sandboxd/ADX 版本、启动参数、挂载路径与存储 alias。固定对照组，不直接替换生产 runtime。
2. 在专用测试 profile 配置 reflink-capable 文件系统，验证 live filestore 与 checkpoint/adopt 实际路径处于符合要求的同一文件系统；覆盖 Linux 5.10 和实际 mount namespace。路径同名、共享存储或同为 XFS 都不足以代替实际 FICLONE 探测。
3. 保存完整的 checkpoint、split pages 和 filestores manifest；测试 `leave_running=true` 后源继续写、副本继续写及多次恢复的隔离。跨设备或不支持时返回明确错误；该路径开始后没有静默 full-copy fallback。
4. 用新 profile 创建新 sandbox。已有 full 模式实例不能仅改配置就视为具备新的 backing descriptors；升级完整 checksum-pinned bundle 并按需排空旧实例。
5. `background_restore` 已经默认启用，测量第一条命令、首次触页和实际工作完成，防止只把等待推迟到应用第一次读取。

`sync_output` 及对象存储发布的持久化保证应与发布 Ready 的定义一致，并作为成本单独报告。不要为得到好看的延迟在对照组中悄悄改变持久化语义。host bind mount 内容仍由调用方负责，不会因为 filestore snapshot 自动捕获和回滚。

### 8.3 优先级 B：缓存、放置和控制路径

先加分阶段 trace，比较同节点、跨节点、缓存冷/热路径，定位 catalog 查找、排队、下载、校验、资源准备、runsc 创建/恢复、ADX 恢复握手、隧道重连和第一条命令。TAP/IP 池、资源并行和下载合并已有实现，优化其命中、容量与回收；不先重写。

基于测量选择：对热点模板定向预取制品；优先放置在缓存节点同时控制热点集中；限制 builder 和 restore 的 CPU/IO 并发；减少重复的配置解析、连接建立及纯转发调用。FRI 的启发是在不破坏隔离、引用、鉴权和就绪协议的前提下压缩控制链路。只有节点恢复已明显快于控制开销时，才推进驻留进程或直接激活 RPC 的 runtime 改造。

### 8.4 优先级 C：分层模板与驻留 seed 研究

先建立逻辑上的基础镜像 → 语言/工具链 → 应用依赖 revision lineage，用相同 recipe 和 digest 复用构建结果。**这一步提供复现和初始化复用，不等于物理内存共享。** 后续再比较普通 restore、驻留预初始化 seed 和真正的内存 CoW，检查在当前 runsc 平台上是否存在可验证、可维护的实现路径。

研究项包括：单 seed 激活串行点、多 seed 分片与受控并发、按热点晋升、内存预算与淘汰、后台准备对前台尾延迟的影响。论文没有实现动态 seed 扩缩容，这些是 AKernel 的实验假设。缓存缺失时可以重新取回同一个 revision；若承诺精确状态，不得静默回退到父 seed 或基础镜像并声称仍是原模板。

子实例需要独立网络身份、运行时 token 和适当的随机性初始化；检查复制后的已有外部连接。模板发布前的应用协作或恢复钩子要有版本和测试约束。普通任务 checkpoint/restore 保留进度与重放语义，不能全局重置应用 PRNG 或任意重启进程。论文的 host netns/IPC 共享及 EPT 技巧列为平台专项实验，不作为第一版默认优化。

## 9. 开发阶段、依赖与验收门槛

以下是工作量估计：假设 2 名平台/SDK 工程师及 1 名可投入 runtime 的工程师；按相对阶段安排，可部分并行。未完成基线实验前不承诺绝对毫秒指标或固定交付日期。

| 阶段 | 预计投入窗口 | 开发内容 | 进入下一阶段的门槛 |
| --- | --- | --- | --- |
| P0：契约和基线 | 约 1 周 | 冻结 ID/版本/权限/删除语义；核验集群配置和存储；补 trace 与模板恢复 benchmark；确定 ADX 服务端 owner | 有可重复的冷/热与并发基线；关键语义评审通过 |
| P1：目录 MVP | 约 2 周 | snapshot 导入、不可变 revision、租户目录、持久 pin、alias CAS、get/list/delete、SDK/CLI 从模板创建 | 可通过统一入口列举和启动；跨租户与回收故障测试通过 |
| P2：构建发布闭环 | 约 1–2 周 | 镜像导入、初始化/readiness、持久任务与日志、取消、重启协调、失败清理；逐步接入现有 BuildKit | 构建结果可追溯；部分失败不泄漏；完整 Dockerfile 支持单独标注 |
| P3：已知路径优化 | 约 1–2 周，可与 P2 部分并行 | 专用 reflink profile、缓存/放置、准入、控制路径优化；验证远端制品的本地 materialization 需求 | 在等价持久化和资源条件下改善首条命令及吞吐，无隔离/回收退化；额外存储适配据实验另估 |
| P4：seed 研究 | 额外约 2–4 周起 | 分层初始化、驻留 seed、受控 batch/多 seed、物理内存共享原型 | 用 host 物理资源和端到端数据证明收益后，另行决定生产化 |

在上述人员配置下，P0–P3 按顺序推进的日历跨度估计约 5–7 周，取决于 ADX 服务端评审、文件系统和 builder 接入条件。P4 是独立研究，不能以“模板目录还没做完”为由把内存 CoW 与产品 MVP 绑成一次大改。完整 E2B HTTP 兼容层另列工作量，不包含在原生 SDK/CLI MVP 中。

建议拆成便于合并的变更：① ADX 引用模型与发布契约；② 目录 API 和 SDK/CLI；③ builder 与初始化；④ benchmark 和专用部署 profile；⑤ 根据测量决定的单项 runtime 优化。AKernel 中升级对应 ADX gitlink/bundle 时附明确版本与测试报告，保留现有 TAP/KVM/Docker 网络 C/R 修复，不替换成来源不明的本地 HEAD。

## 10. 性能评估设计

### 10.1 指标与时间边界

主指标为客户端调用 create 到**新 sandbox 第一条成功命令返回**的时间；另测 create 到第一项有意义的应用工作完成。进程仍活着或端口可连接只是中间状态。镜像构建耗时、初始化耗时、checkpoint 冻结窗口、发布到 Ready 耗时单列，不摊入或移出某个实验而不说明。

分阶段 trace：鉴权/目录 → 排队/调度 → 制品取得 → 镜像/可写层准备 → cgroup/网络 → runtime create/restore → ADX 身份切换与隧道 → 第一条命令/首次数据访问。并行阶段使用真实 critical path，不能相加各阶段 P99 得出端到端 P99。

现有 `bench_checkpoint.py` 测的是匿名 checkpoint 与同 ID reload，不能直接当成“可复用模板创建新实例”的测试；新增 template benchmark 应走公开 API 并验证不同实例身份。[现有 benchmark](https://github.com/inclusionAI/AKernel/blob/5ded29d5809f7f279c7ae122b3312d6912207fc6/sdk/python/benchmarks/bench_checkpoint.py#L74)

### 10.2 对照矩阵

| 维度 | 至少覆盖的组 |
| --- | --- |
| 启动路径 | 普通 image 创建；full checkpoint restore；reflink checkpoint restore；驻留 seed 仅在实际实现后加入 |
| 缓存层级 | 镜像冷；镜像已缓存；远端 snapshot 节点未缓存；snapshot 磁盘缓存但页缓存冷；页缓存热；真实驻留 seed。复用旧 sandbox 的热请求另列 |
| 放置 | 同节点；跨兼容节点；Local-only 无可用 source node；存储 alias/运行时不兼容 |
| 负载 | 空环境；Python/Node 依赖初始化；编译工具链；浏览器类驻留进程；真实 Harbor case；长执行、初始化占比低的反例 |
| 并发 | 1/2/4/8/12/24，再按实际机器容量调整；记录 arrival pattern、队列长度及服务时间 |
| fork/写入 | N 个副本；只读、少量写入、10% 写入与高写入压力；源和各副本交错读写 |
| 规模与持续运行 | 目录 1k/10k/100k；至少 1 小时持续创建/销毁；候选版本 24 小时 soak |

同一对比固定 image digest、recipe、runtime、CPU/内存、节点规格、网络和持久化策略。第一轮选 10 个代表性 case 做性能分析，再以 100 个现有 case 做目录/构建覆盖；不能用 100 个配置都列出来代替 100 个镜像可启动，也不能把外部模型延迟算作模板机制收益。

### 10.3 采样与资源度量

每个主要场景建议至少 5 轮；拟报告 P99 的场景至少收集 2,000 次尝试，并报告样本量、尾部不确定性和重复间差异。失败/超时计入总请求数，另列成功率和错误分类，不只保留成功样本。并发服务同时报告排队和执行时间，避免只用闭环压测掩盖拥塞。

报告 P50/P95/P99、每秒成功创建数、CPU 时间与排队；跟踪资源清理后的 FD、进程、cgroup、TAP/IP 租约、mount、缓存占用。必要时采集 off-CPU/锁竞争、netlink/BPF 指标，验证论文中的争用是否真的在本机出现。

存储节省用实际文件系统分配、共享 extents 及未链接的 live filestore 计算；记录 FICLONE 成功率与 errno，不能用逻辑文件大小或简单相加 `du` 证明 CoW。内存使用报告 host 总量及 PSS/USS/共享页，不能相加各实例 RSS 当作独占物理内存。另报对象存储请求数/下载字节、Nydus 命中、首次缺页和后台读取成本。

实验在专用节点或隔离环境进行；不在生产节点执行全局 drop_caches。模型测试分为稳定的本地 mock/固定工具流程与真实模型 smoke；前者用于性能归因，后者验证 Harbor 行为，避免模型网络和计费干扰基准。

### 10.4 初步验收目标：基线完成后确认

以下是候选门槛，不是当前结果：初始化占比高的 warm-artifact 场景，客户端首条有意义动作 P50 至少改善 2 倍、P95 降低至少 30%；长执行反例的主要端到端指标退化不超过 5%；一小时 churn 后吞吐衰减不超过 10%，无归属于本次任务的资源持续增长。并发和容量相关门槛需按实际节点规格定标。

同时计算回本次数：`模板构建与初始化成本 / (普通冷启动成本 - 模板启动成本)`，分母非正时明确没有该项收益。再叠加常驻 seed 内存、缓存和写放大成本，而非只比较最热缓存下一次 create。任何达不到目标的负载保留在报告中，决定继续使用 image 创建还是模板恢复。

## 11. 功能、故障和集群验收

| 测试组 | 必须验证的行为 |
| --- | --- |
| 身份和权限 | 不同租户不可列举、启动或删除对方模板；alias/revision/snapshot 都不能绕过授权；日志不泄漏 secret |
| 发布一致性 | 同名并发构建、重试、超时、worker/coordinator 重启；在捕获、pin、写 revision、切 alias 各中断点不出现可启动的半成品 |
| 副本隔离 | 源与多个副本的文件、内存、PID/FD 状态符合契约；网络、token 和随机性测试；受限源生成的模板按策略限制新实例出站；任一副本写入或删除不影响其他副本 |
| 引用与回收 | 删除模板与并发 create 竞争；副本正在后台读页时删除；builder 失败/取消；直接 delete_snapshot 被占用保护；最终无孤儿记录和资源 |
| 存储和兼容 | 节点重启、缓存淘汰、对象下载失败、缺失/损坏 manifest、runtime 不匹配、Local-only 节点不可用、FICLONE EXDEV/不支持明确报错 |
| SDK/CLI | 保留旧 create(snapshot_id)/from_snapshot/fork 行为；分页和错误类型稳定；Ctrl-C watch 不意外撤销服务端任务，显式 cancel 可追踪清理 |
| Harbor | 新建集成分支安装候选 SDK；Claude、DSH、Codex 各跑 checkpoint/restore，验证恢复后句柄、日志、文件和独立 verifier 继续工作 |

Harbor 的任务 checkpoint 保存任务进度，Template 保存可共享初始化状态；两条路径都用 SDK，但不用模板 alias 替代某次任务的 checkpoint ID。测试独立 verifier 时明确它自己的镜像/模板与实例生命周期，不能误将 agent 的运行实例直接当作 verifier。

代码回归通过后，在专用 profile 做单节点和跨节点集成，再做小流量试用。目录与 builder 可独立开关；关闭新建功能时保留既有 revision 引用、运行实例及回收协调，不通过强杀正在运行的 sandbox 实现回滚。全过程不改现有 Harbor 交付分支，不原地切换其 SDK 版本；新 bundle 按现有 candidate、校验、发布流程交付。

## 12. 建议启动时的第一批任务

1. 与 Agent DX 维护者确定 Environment Template 的目录归属、持久引用与兼容检查；形成一份可评审的 schema/API RFC，固定 revision 与删除语义。
2. 在独立测试 profile 核验实际 bundle、配置和 FICLONE 路径，建立 image/full/reflink 三组基线。优先解释现有路径的耗时，而不是先增加另一种 runtime。
3. 第一批 PR 实现 snapshot 登记为 template、list/get/delete、明确 template 参数启动和回收测试；随后接镜像初始化与 BuildKit。
4. 建立同一套 catalog/build/restore trace 和资源账本。只有当数据证明主要时间仍在控制路径、内存恢复或单 seed 串行点，才进入相应 runtime 优化。

本计划的直接收益应是：同事能够通过统一 server address/token 发现并复用组织内的初始化环境，而无需知道节点缓存和 snapshot 存放路径；同时让每一项性能优化都有独立基线、可验证收益和回滚边界。

## 13. 来源与进一步阅读

### 论文

- Chai et al., OSDI 2025：[主页](https://www.usenix.org/conference/osdi25/presentation/chai-xiaohu)、[完整 PDF](https://www.usenix.org/system/files/osdi25-chai-xiaohu.pdf)。表中具体数字来自用户提供的同名本地 PDF；本地文件位于 `AKernel_Docs/References/Chai et al_2025_Fork in the Road.pdf`。
- [AFaaS 公开 traces](https://github.com/antgroup/AFaaS)。可用于构造请求/函数冷热分布，不等于公开了全部生产实现。

### AgentENV：固定提交 00627594cc01546d6d0c3434b5bd477bb2ca1e8d

- [模板创建、列举与发布](https://github.com/kvcache-ai/AgentENV/blob/00627594cc01546d6d0c3434b5bd477bb2ca1e8d/src/api/impls/template.rs)、[sandbox 创建](https://github.com/kvcache-ai/AgentENV/blob/00627594cc01546d6d0c3434b5bd477bb2ca1e8d/src/api/impls/sandbox.rs)。
- [snapshot catalog](https://github.com/kvcache-ai/AgentENV/blob/00627594cc01546d6d0c3434b5bd477bb2ca1e8d/src/snapshot/catalog.rs)、[snapshot 后端](https://github.com/kvcache-ai/AgentENV/blob/00627594cc01546d6d0c3434b5bd477bb2ca1e8d/src/snapshot/backends/mod.rs)、[image catalog](https://github.com/kvcache-ai/AgentENV/blob/00627594cc01546d6d0c3434b5bd477bb2ca1e8d/src/image/catalog.rs)。
- [模板使用文档](https://kvcache-ai.github.io/AgentENV/latest/concepts/templates/creating.html)、[BuildKit 架构](https://kvcache-ai.github.io/AgentENV/latest/internals/buildkit-template-builds.html)。latest 文档可能变化，行为核对以本文提交为准。

### AKernel / Agent DX / sandboxd

- [AKernel SDK C/R 与生命周期 PR #128](https://github.com/inclusionAI/AKernel/pull/128)、[SDK 当前固定实现](https://github.com/inclusionAI/AKernel/blob/5ded29d5809f7f279c7ae122b3312d6912207fc6/sdk/python/akernel_sdk/sandbox.py)。
- [ADX snapshot 持久目录](https://github.com/openJiuwen-ai/agent-dx/blob/555c7478b38b59246005380355a50cbeca5db475/platform/coordinator/src/storage/snapshots.rs)、[snapshot HTTP 生命周期契约](https://github.com/openJiuwen-ai/agent-dx/blob/555c7478b38b59246005380355a50cbeca5db475/gateway/apiserver/docs/environment-lifecycle-api.md#L51)。
- [sandboxd C/R 完整契约](https://github.com/inclusionAI/sandboxd/blob/91d9d05edb1b5ea36509a9e2504729daf14cde38/doc/checkpoint-restore.md)、[runsc 恢复路径](https://github.com/inclusionAI/sandboxd/blob/91d9d05edb1b5ea36509a9e2504729daf14cde38/pkg/runtime/runsc/handler.go#L213)。
- [网络池约束](https://github.com/inclusionAI/sandboxd/blob/91d9d05edb1b5ea36509a9e2504729daf14cde38/doc/runtime.md#L111)、[资源并行准备](https://github.com/inclusionAI/sandboxd/blob/91d9d05edb1b5ea36509a9e2504729daf14cde38/internal/server/start_resources.go#L34)。
- [gVisor filestore FICLONE 实现](https://github.com/akernel-dev/gvisor/blob/cacbe3be37ecc312f765ed76fed9ace0734dd11f/runsc/container/filestore_snapshot.go#L172)、[冻结窗口中的保存](https://github.com/akernel-dev/gvisor/blob/cacbe3be37ecc312f765ed76fed9ace0734dd11f/pkg/sentry/kernel/filestore_snapshot.go#L25)。

