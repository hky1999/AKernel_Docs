从 Computer Use到 Datacenter Use：如何让 AI Agent 像调用函数一样驱动数据中心？

Cloud computing paradigms continue to evolve, creating a sustained demand for more efficient cloud operating system in both academia and industry. For microservice-style workloads~\cite{10.1145/3767295.3769332,aws_microservices}, Kubernetes (K8s) ~\cite{kubernetes} is well suited to stable, long-running service replicas, where its hierarchical abstractions, declarative reconciliation, and persistent state updates naturally support infrequent lifecycle changes. As the serverless paradigm gains widespread adoption~\cite{jonas2019cloudprogrammingsimplifiedberkeley}, it motivates lightweight approaches (e.g., Dirigent~\cite{Dirigent}, Knative~\cite{knative}, OpenFaaS~\cite{open_containers_overview}) that reconstruct cluster management for stateless, ephemeral functions. More recently, state-of-the-art cloud operating systems such as SigmaOS~\cite{SigmaOS} and YuanRong~\cite{YuanRong} propose unified frameworks for diverse workloads, including both serverless and microservices.

AI applications are giving rise to a new computing paradigm, represented by workloads such as SWE-RL training~\cite{yu2025dapoopensourcellmreinforcement,10.1145/3779212.3790172}, AI agents~\cite{claude_code,manus,codex,318443}, LLM inference services~\cite{318447,3691938.3691945,10.1145/3600006.3613165}, and RAG applications~\cite{3495724.3496517}. As a major cloud provider, we characterize these AI workloads and summarize three distinctive behaviors that distinguish them from traditional cloud workloads (e.g., microservice, serverless). These characteristics introduce new challenges for existing cloud operating systems.

【用云范式的改变】
First, the primary consumer of cloud resources is shifting from human operators to autonomous agents.
Traditionally, developers and operators deploy long-running services or preconfigure triggers for FaaS workloads. 
Online requests are then routed to existing microservice replicas or trigger the on-demand allocation of serverless resources.
In contrast, AI agents can directly request cluster resources according to their current goals. 
An agent may launch an execution environment that runs for minutes or hours, use it to complete an RL rollout or evaluation task, and release the resources immediately afterward.
Each execution environment hosts an agent that interacts with an LLM to accomplish a designated task, enabling trajectory collection and execution-result evaluation.
Because agent behavior is inherently unpredictable, these execution environments must be isolated from one another using sandboxes, commonly called agent sandboxes.

【水平 scaling 问题，scale out】
Second, AI workloads require rapid horizontal scaling to tens of thousands of heterogeneous execution environments.
RL-rollout and evaluation workloads may need to cold-start a large number of containers within a short period, each with different images, dependencies, and evaluation harnesses.
Compared with FaaS workloads, which similarly emphasize cold-start performance, agent workloads differ by orders of magnitude in both workload diversity and image size.
A typical serverless function consists of a relatively small root filesystem and a small amount of user code, making techniques such as pre-warming practical.
In contrast, agent sandboxes can require multi-gigabyte images.
For workloads such as DeepSWE, an individual environment may occupy several gigabytes, while a training or evaluation campaign may involve tens or even hundreds of thousands of distinct environments. 
Pre-warming all such environments is therefore impractical, while simultaneously pulling and starting them can easily saturate the cluster network and storage system.

【垂直 scaling 问题，scale up】
Third, the resource demand of each agent sandbox fluctuates dramatically throughout its lifetime.
A typical agent repeatedly alternates between LLM calls and local tool execution. 
During an LLM call, the agent's execution environment often remains largely idle while waiting for the remote inference service to return. 
Once the response arrives, the agent may immediately become CPU-, memory-, or I/O-intensive while executing tools.
Evaluation workloads introduce additional phases: after the agent completes its task, a verifier may need to execute before the final evaluation result or reward can be produced.
Consequently, the resource demand of an agent instance changes significantly across different phases of its lifetime.
Efficiently serving a large number of such instances therefore requires a global scheduler that can continuously coordinate and redistribute cluster resources according to their rapidly changing demands.

我们需要一套 Agent-Native 的基础设施
向上为 Agent workload 屏蔽复杂的集群管理和状态管理细节，提供类似 POSIX 系统调用的 OS 原语；
向下统一管理集群、计算节点、分布式状态和沙箱运行时。
我们 提出 云操作系统 AKernel，同时服务 micro-service、afaas 以及 agent workload。
AKernel 提出 AProc 抽象，作为云操作系统资源管理与实例调度的基本单位。
参考传统操作系统，我们基于如下抽象解决 AProc 生命周期中的资源管理与调度问题，提高集群资源利用率。

第一，AProc：统一的云进程抽象。 
面向 microservice、FaaS 和 agent workload，AKernel 提出 AProc 作为资源管理与调度的基本单位，
借鉴传统操作系统的 spawn/exec 语义统一实例创建、执行和回收接口。
AProc 屏蔽底层不同 sandbox runtime，使 Agent 可以通过统一接口按需创建和驱动执行环境，


第二，按需实例启动：将 demand paging 思想扩展到 sandbox 冷启动。 
AKernel 从三个层次减少实例启动的数据准备开销：
1）Sandbox 实例采用 AFaaS 的 fork-based cold start，通过复用预初始化运行时快速创建隔离实例；
2）ROFS 通过基于 Nydus 协议实现的 distill-fs 按文件 lazy loading，并结合 Dragonfly 的集群缓存与 P2P 分发，实现类似 demand paging 和 page cache 的按需加载与跨实例去重；
3）RWFS 采用 FD-based 内存文件系统，为每个实例快速提供独立的可写文件系统。

第三，AScheduler：基于阻塞/唤醒语义进行全局资源调度。 
AKernel 将 LLM call 视为类似 I/O wait 的阻塞事件。
AProc 发起请求后进入 WAITING 状态，AScheduler 根据集群负载对其进行缩容或 checkpoint，并将释放出的 CPU 和内存资源重新分配给其他 AProc。
当 LLM response 返回时，若 AProc 已被 checkpoint，AScheduler 根据当前节点资源状态决定立即或延迟恢复，也可以将其迁移到其他节点上 resume，从而实现跨节点的细粒度资源复用。

AKernel 已作为 microservice 和 FaaS 的部署平台在 ACompany 运行五年，并自 2025 年起用于 RL 训练和模型评测。
目前，超过 40,000 台物理节点每天承载超过 100,000 个 agent sandboxes。实验结果表明，AKernel 可在 1 秒内并发启动超过 10,000 个容器实例。
