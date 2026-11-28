# Networking Career Roadmap — Study Plan (Apstra / HPE-Juniper)

Built from two roadmap docs: [Core Topics](https://claude.ai/artifact/6Q6uxcv5EFkbJpw82vAJhm) and [Good-to-Know Topics](https://claude.ai/artifact/CJZ3rnYLbzotBaHCxREyNm).

**The 80/20 rule here:** the roadmap lists about 200 topics. This plan covers roughly 40 of them, the **bold items** plus what they depend on. Those 40 carry most of an Apstra / data-center fabric interview and job. Everything else waits in [Good-to-Know-Backlog.md](Good-to-Know-Backlog.md) until a project needs it.

**Goal:** design, build, automate, observe and secure an EVPN-VXLAN fabric, including AI-cluster fabrics, and explain every decision out loud.

---

## How to use this folder

1. Read [00-How-To-Study.md](00-How-To-Study.md) once. It describes the loop you repeat for every topic.
2. Work through the phases in order. Each phase folder has:
   - `README.md`: the 20% to learn, what to skip, **checkpoints** (each one ends in something you can show), a mini-project and an **exit gate**
   - `questions.md`: self-test questions, with answers hidden in collapsible blocks
   - `resources.md`: a short list. Use the first two or three items and ignore the rest until you're stuck.
3. Tick boxes in git as you go (`- [ ]` → `- [x]`). One commit per checkpoint gives you a dated record of your progress.
4. Use `templates/` for topic notes and the weekly review.

## The path

| # | Phase | Est. weeks* | Why it's in the 20% |
|---|-------|-------------|---------------------|
| 1 | [DC Fabric Core](Phase-1-DC-Fabric-Core/README.md): Clos, eBGP underlay, EVPN-VXLAN, Junos, Apstra | 8 | Every Apstra role assumes it |
| 2 | [Network Automation](Phase-2-Network-Automation/README.md): YANG/NETCONF, PyEZ, Jinja2/Ansible, NetBox, Batfish, CI/CD | 5 | Apstra *is* automation; you must know what it automates |
| 3 | [AI Cluster Networking](Phase-3-AI-Cluster-Networking/README.md): collectives, RDMA/RoCEv2, lossless Ethernet, rail topologies | 6 | Where demand most outpaces supply |
| 4 | [Go, Python, Terraform, Kubernetes](Phase-4-Go-Python-Terraform-K8s/README.md) | 6 | The tooling language of the field, plus the Apstra Terraform provider |
| 5 | [Telemetry, Stats & AI Agents](Phase-5-Telemetry-Stats-AI-Agents/README.md): gNMI, Prometheus, anomaly detection, RAG, MCP | 5 | Closed-loop validation, the "intent-based" half of Apstra |
| 6 | [Routing Security & Post-Quantum Crypto](Phase-6-Routing-Security-PQC/README.md) | 3 | Sets you apart from other candidates |
| 7 | [Capstone + Interview Prep](Phase-7-Capstone/README.md) | 4 | Proves it all in one demo |

\*At about 10–12 hours a week, the plan takes about 37 weeks. Phase 4 can overlap Phases 2–3: do Go on the side.

## Progress tracker

- [ ] Phase 1: exit gate passed (date: ____ )
- [ ] Phase 2: exit gate passed (date: ____ )
- [ ] Phase 3: exit gate passed (date: ____ )
- [ ] Phase 4: exit gate passed (date: ____ )
- [ ] Phase 5: exit gate passed (date: ____ )
- [ ] Phase 6: exit gate passed (date: ____ )
- [ ] Phase 7: capstone demo published (date: ____ )

## Links to the rest of this repo

- [Systems foundations/Advanced Computer Networks](../Systems%20foundations/Advanced%20Computer%20Networks/Syllabus.md): TCP, congestion control, and its EVPN lab overlaps Phase 1
- [Systems foundations/Go for Systems](../Systems%20foundations/Go%20for%20Systems%20/Syllabus.md): use it for Phase 4
- [Papers/](../Papers/): Al-Fares (fat-tree), VL2 and Jupiter Rising are the reading for Phase 1, checkpoint C1

## Lab note for a Mac (Apple Silicon)

vJunos-switch and vJunosEvolved need an **x86 Linux host with KVM / nested virtualization**. They won't run natively on an M-series Mac. You have three options:
- **FRRouting** in containerlab (runs anywhere; full EVPN-VXLAN), good for learning the protocols
- An x86 cloud VM with nested virtualization for real Junos images
- **Juniper vLabs** (free, browser-based) for Junos and Apstra sandboxes
