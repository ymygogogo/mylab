# MyLab · Kubernetes 实验笔记

## [Kubernetes DRA 场景与实战](labs/nvidia-dra/README.md)

用 kind 和 NVIDIA Mokka 在本地模拟两台 GPU 节点，无需物理 GPU。从申请一张 B200 开始，验证两个 Pod 如何共享同一张卡，再为 GPU 配对 RDMA 网卡，最后为整机训练申请 8 张 GPU 和 8 个计算端口。

[贡献约定](AGENTS.md)
