# Phase 3: AI Cluster Networking (≈6 weeks)

**Outcome:** you can explain why GPU training traffic breaks normal data-center assumptions, design a backend fabric for it (topology, lossless transport, load balancing), and reason about it in numbers.

## The 20%
- Distributed training: data, tensor and pipeline parallelism, and what traffic each one creates
- Collectives: all-reduce (ring and tree), all-gather, reduce-scatter, NCCL
- RDMA: verbs, queue pairs, **RoCEv2** vs InfiniBand
- Lossless Ethernet: **PFC, ECN, DCQCN**, buffer headroom, PFC deadlock and storms
- GPU fabric topologies: **rail-optimized** vs fat-tree; separate frontend, backend and storage networks
- Load balancing for elephant flows: ECMP collisions and polarization, DLB, flowlets, packet spraying
- Metrics: job completion time (JCT), tail latency, stragglers

## Skip for now
Deep GPU hardware (just know scale-up NVLink vs scale-out NICs), DPUs/SmartNICs, Slurm/Kubeflow internals, model serving, NVMe-oF, UEC spec details (read a summary only).

---

## Checkpoints

- [ ] **C1: Parallelism → traffic (week 1)**
  - Read the parallelism chapters of the Hugging Face *Ultra-Scale Playbook*.
  - **Proof:** a table with one row per parallelism type and columns for what is split, the collective it uses, how often it communicates, and whether it lives inside a node (NVLink) or across the fabric.

- [ ] **C2: Collective math (week 1–2)**
  - Derive why ring all-reduce sends ≈ 2(N−1)/N × S bytes per GPU.
  - Calculate: 70B parameters, BF16 gradients, data parallelism over 64 GPUs with 400G NICs. What is the time per all-reduce, assuming no overlap with compute?
  - **Proof:** `proofs/c2-allreduce-math.md`.

- [ ] **C3: RDMA hands-on (week 2–3)**
  - Set up Soft-RoCE (`rdma_rxe`) between two Linux VMs and run `ib_write_bw` / `ib_send_lat` from perftest.
  - Capture a packet and find UDP 4791 and the InfiniBand BTH header inside it.
  - **Proof:** the perftest output, plus an annotated packet capture.

- [ ] **C4: Lossless Ethernet (week 3–4)**
  - Read the DCQCN paper (SIGCOMM 2015) and "RDMA over Commodity Ethernet at Scale" (SIGCOMM 2016).
  - On paper or in a lab, write a Junos class-of-service config that classifies RoCE into one priority, enables PFC on it, and sets an ECN marking threshold *below* the PFC trigger.
  - **Proof:** the config, plus a teach-back on why ECN acts first and PFC is the last resort, and how a PFC deadlock happens.

- [ ] **C5: Topology design (week 4)**
  - Design a backend for 32 servers × 8 GPUs × 400G: rail-optimized, with leaf and spine counts, at 1:1.
  - Compare it with a plain fat-tree design, and add the frontend and storage networks.
  - **Proof:** a diagram plus a component count.

- [ ] **C6: Load-balancing simulator (week 5)**
  - In Python, hash K elephant flows onto M uplinks (random ECMP) and measure the worst link's load against ideal. Then compare flowlet-style rebalancing and per-packet spraying.
  - **Proof:** the notebook, plus a chart of max load vs K. Explain why spraying needs a transport that tolerates reordering (UEC).

- [ ] **C7: Real designs (week 6)**
  - Read Meta's "RDMA over Ethernet for Distributed AI Training at Meta Scale" (SIGCOMM 2024) and Juniper's AI data-center validated design (built with Apstra).
  - **Proof:** a one-page summary: their topology, their congestion approach, and what surprised you.

## Mini-project: "AI Backend Fabric Design Doc"
Write a 3–5 page design doc for a 256-GPU training cluster, as if for a customer. Cover the topology, the lossless config, load balancing, the monitoring metrics, the failure scenarios and the bill of materials. Your C2 math and C6 simulator are the supporting evidence.

## Exit gate
- [ ] ≥80% of [questions.md](questions.md) ✅ cold
- [ ] Design doc written
- [ ] You can answer "why does one bad optic slow down a 1,000-GPU job?" in 2 minutes
