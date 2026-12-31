![AI Infrastructure / Cloud Native — GPU clusters, Kubernetes, and model serving](./assets/profile-banner.svg)

I design infrastructure for research workloads, from GPU cluster topology and operating baselines to the cloud control plane that researchers use to submit jobs, serve models, and track usage.

## Selected work

### GPU cluster infrastructure
An architecture and delivery reference for separate training, inference, and validation pools. It covers rail-optimized InfiniBand, Kubernetes and Volcano scheduling, Lustre storage, observability, and staged acceptance.

**Design focus:** keep training collectives, storage, and management traffic on separate paths; measure single-node and fabric performance before scaling up.

### Research tenant platform
An Alibaba Cloud ACK reference design that separates the cloud tenant control plane from on-premises GPU execution. The local demo covers training submissions, simulated inference, scoped API keys, and separate GPU-hour and token usage.

**Design focus:** make job submission idempotent and distinguish cloud infrastructure cost from tenant metering.

---

这些是架构设计与交付参考项目。租户控制台 Demo 已在本地验证；没有将 Demo 或规划数据描述为生产运行结果。源代码仓库保持私有。
