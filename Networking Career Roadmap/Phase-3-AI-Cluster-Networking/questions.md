# Phase 3: Self-Test Questions

**R** = recall · **E** = explain · **T** = troubleshoot · **D** = design

---

**1. (E)** Data, tensor and pipeline parallelism: what is split in each, and what traffic does each create?
<details><summary>Answer</summary>

- **Data parallel:** every GPU holds a full model copy and processes different data. Gradients are **all-reduced** every step. Large and periodic; crosses the scale-out fabric.
- **Tensor parallel:** each layer's matrices are split across GPUs. Communication happens inside every layer, so it is very frequent and latency-sensitive. It is kept **inside the NVLink domain**.
- **Pipeline parallel:** layers are split into stages, and activations and gradients pass point-to-point between stages.

(Expert parallelism in mixture-of-experts models adds **all-to-all** traffic.)
</details>

**2. (E)** Why does ring all-reduce send ≈ 2(N−1)/N × S bytes per GPU? When is tree better?
<details><summary>Answer</summary>
Ring all-reduce has two phases: reduce-scatter takes N−1 steps, then all-gather takes N−1 steps. Each step sends a chunk of size S/N, so the total is 2(N−1)·S/N. It is bandwidth-optimal, but latency grows linearly with N. Tree (or hierarchical) algorithms have logarithmic latency, which is better for small messages or very large N.
</details>

**3. (E)** How does AI training traffic differ from normal data-center traffic?
<details><summary>Answer</summary>
A few huge, long-lived flows (elephants) with **low entropy**, so ECMP hashing balances them poorly. They are synchronized: all GPUs burst at the same moment, which causes incast. And the job waits for the slowest flow, so **tail latency sets throughput**. Normal data-center traffic is many small, independent flows where averages are what matter.
</details>

**4. (R)** What does RDMA give you? What are a queue pair and an RC connection?
<details><summary>Answer</summary>
RDMA gives kernel bypass, zero-copy and CPU offload, for microsecond latency at line rate. A **queue pair** is a send queue plus a receive queue, the endpoint that verbs operate on. **RC (Reliable Connected)** is a QP type with reliable, in-order delivery between two QPs, handled by the NIC.
</details>

**5. (R)** RoCEv2 vs InfiniBand?
<details><summary>Answer</summary>
**RoCEv2** carries InfiniBand transport over **UDP/IP (destination port 4791)** on standard Ethernet. It is routable and uses Ethernet switches and tools, but it needs congestion control and PFC/ECN to behave. **InfiniBand** is its own fabric: credit-based link-level flow control (lossless by design), a subnet manager, and a separate switch ecosystem.
</details>

**6. (E)** Why has RoCE traditionally needed a (near-)lossless network?
<details><summary>Answer</summary>
Classic RoCE NICs use simple **go-back-N** retransmission. A single dropped packet forces everything after it to be resent, and throughput collapses even at low loss rates. Newer NICs and UEC-style transports with selective retransmit reduce this dependency.
</details>

**7. (E)** How does PFC work, and what are its three big risks?
<details><summary>Answer</summary>
IEEE 802.1Qbb: when the ingress buffer for one **priority** crosses its xoff threshold, the switch sends a PAUSE for that priority upstream. Headroom buffer absorbs the packets already in flight. The risks:
1. **Head-of-line blocking:** innocent flows that share the priority get paused too.
2. **Pause storms / spreading:** pauses cascade back through the fabric.
3. **Deadlock:** a cyclic buffer dependency (e.g. from routing loops or bounced paths) leaves everyone waiting forever.
</details>

**8. (E)** How do ECN and DCQCN work together? Why must the ECN threshold sit below the PFC threshold?
<details><summary>Answer</summary>
When a switch queue passes the ECN threshold (WRED-style), the switch marks packets CE. The receiver NIC sends a **CNP** back, and the sender NIC cuts its rate, then recovers gradually (DCQCN). ECN slows senders *end to end* before buffers fill. If PFC triggered first, you would get pauses (head-of-line blocking, storms) instead of smooth rate control. PFC should be the rare safety net.
</details>

**9. (D)** What is a rail-optimized topology, and why does it help?
<details><summary>Answer</summary>
GPU *i* of every server connects to leaf (rail) *i*. GPUs of the same rank across servers are one switch hop apart, and that is exactly where most data-parallel collective traffic flows. Traffic between rails moves inside the server over NVLink first (e.g. NCCL's PXN), so fewer flows cross the spine.
</details>

**10. (D)** Why build separate frontend, backend (GPU) and storage networks?
<details><summary>Answer</summary>
They have different requirements. The backend needs lossless, high-bandwidth, east-west RDMA with strict tuning. The frontend carries general north-south traffic (users, management, the internet). Storage has its own bursty patterns. Separating them isolates the lossless domain from noisy traffic and limits the blast radius.
</details>

**11. (E)** Why does ECMP struggle with AI traffic? Compare DLB, flowlets and packet spraying.
<details><summary>Answer</summary>
With few elephant flows, hashing collisions put two flows on one link (halving each one's throughput) while other links sit idle. Polarization occurs when every tier hashes the same way.
- **DLB (dynamic load balancing):** chooses an egress based on live link load or queue quality.
- **Flowlets:** re-pick the path during idle gaps in a flow, which avoids reordering.
- **Packet spraying:** spreads each packet across all paths for the best balance, but needs a NIC or transport that tolerates reordering.
</details>

**12. (E)** Why does one degraded link slow down a whole training job?
<details><summary>Answer</summary>
Collectives are synchronous. Every GPU waits for the all-reduce to finish before the next step. The slowest flow becomes the **straggler**, and the whole job's step time (and so its JCT) is set by it. That is why tail latency and per-link health matter more than average utilization.
</details>

**13. (R)** Scale-up vs scale-out?
<details><summary>Answer</summary>
**Scale-up:** GPUs inside a node or rack-scale domain joined by NVLink/NVSwitch (or UALink), with very high bandwidth and memory-semantic access. Tensor parallelism lives here. **Scale-out:** Ethernet/InfiniBand NICs connecting many such domains. Data and pipeline parallelism cross it.
</details>

**14. (R)** What is the Ultra Ethernet Consortium trying to fix?
<details><summary>Answer</summary>
RoCE's limits at AI scale. It defines a new transport with native multipath / packet spraying, tolerance for out-of-order delivery, selective retransmit and modern congestion control, which reduces the dependence on PFC and lossless tuning, while staying on standard Ethernet.
</details>

**15. (D)** 70B parameters, BF16 gradients, data parallelism over 64 GPUs, 400 Gb/s NICs, ring all-reduce, no overlap. About how long does the all-reduce take?
<details><summary>Answer</summary>
Gradients: 70B × 2 bytes = 140 GB. Per GPU: 2 × 63/64 × 140 ≈ 276 GB. At 400 Gb/s ≈ 50 GB/s, that is **≈ 5.5 s per step**. That is why real systems overlap communication with compute, shard with ZeRO/FSDP, and use hierarchical collectives.
</details>

**16. (E)** How does inference traffic differ from training traffic?
<details><summary>Answer</summary>
Inference is latency-sensitive per request, with smaller and less synchronized flows, more north-south traffic, and variable load. In disaggregated serving (separate prefill and decode), large KV-cache transfers move between nodes. Training means steady, huge, synchronized east-west collectives.
</details>
