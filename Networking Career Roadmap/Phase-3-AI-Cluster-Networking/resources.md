# Phase 3: Resources

## Core
1. Hugging Face, [*The Ultra-Scale Playbook*](https://huggingface.co/spaces/nanotron/ultrascale-playbook): parallelism and collectives explained with diagrams
2. Zhu et al., "Congestion Control for Large-Scale RDMA Deployments" (DCQCN), SIGCOMM 2015
3. Gangidi et al., "RDMA over Ethernet for Distributed AI Training at Meta Scale", SIGCOMM 2024

## Reference
- Guo et al., "RDMA over Commodity Ethernet at Scale", SIGCOMM 2016: PFC deadlocks and storms in production
- [NCCL user guide](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/)
- [perftest](https://github.com/linux-rdma/perftest) and rdma-core (for Soft-RoCE / `rdma_rxe`)
- [Ultra Ethernet Consortium](https://ultraethernet.org): read the spec overview, not the whole spec
- Juniper's AI data-center validated design with Apstra (search juniper.net for "AI data center JVD")
- Nvidia DGX SuperPOD reference architecture: a rail-optimized example
