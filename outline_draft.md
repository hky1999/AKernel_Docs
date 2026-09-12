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

面向这类 agent workload，我们 提出 云操作系统 AKernel，同时服务 micro-service、afaas 以及 agent workload。
AKernel 提出 AProc 抽象，作为云操作系统资源管理与实例调度的基本单位。
参考传统操作系统，我们基于如下抽象解决 AProc 生命周期中的资源管理与调度问题，提高集群资源利用率。

1. spawn/exec 语义，收敛 AProc 操作的标准接口
    统一管理多种沙箱运行时
    覆盖 faas、microservice 与 agent workload

2. on-demand paging 语义，通过按需拉取与去重，解决高并发下的实例冷启动问题 
    1. 基于 Rust FUSE 实现的 distill-fs，负责镜像的按需懒加载； 节点上的镜像组件不会在沙箱启动时预先下载完整镜像，而是在用户代码真正访问到镜像内具体文件时，才按需触发对应内容的拉取。大量从未被访问的文件层完全无需下载，从而大幅降低启动阶段的 I/O 开销。
    2. Dragonfly P2P 加速组件，保障镜像的分发效率。在集群内建立镜像缓存层，通过 P2P 网络在节点间分发镜像内容，将大部分下载流量消化在集群内部，避免所有节点同时向外部仓库发起请求。
    3. AFaaS 按需沙箱技术。基于 gVisor 演进的 nanovisor，提供轻量级且高安全隔离的沙箱运行时；

3. epoll 与 swapped out 语义，透明地劫持 llm call，结合 AProc 的资源使用状态进行集群范围内的资源调度。
    提出 AScheduler，作为 AProc 集群的调度面。
    
    AProc wait on llm call？ ca
