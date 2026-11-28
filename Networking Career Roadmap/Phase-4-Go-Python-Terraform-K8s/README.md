# Phase 4: Go, Python, Terraform, Kubernetes (≈6 weeks; can overlap Phases 2–3)

**Outcome:** you write production-quality network tools in Go and Python, manage infrastructure (including Apstra) declaratively with Terraform, and connect Kubernetes clusters to your fabric with BGP.

## The 20%
- **Go:** goroutines, channels, `context`, error wrapping, modules, testing, `-race`
- **Advanced Python:** asyncio, type hints + mypy, pytest, packaging with `pyproject.toml`
- **Terraform:** state, plan/apply, providers, modules, drift; the **Apstra Terraform provider**
- **Kubernetes networking:** pod and Service model, kube-proxy, CNI, **Calico BGP**, **MetalLB BGP mode**
- **Cloud networking:** AWS VPC, Transit Gateway, Direct Connect (concepts and one design)

## Skip for now
Rust, C/sanitizers, formal methods/TLA+, service mesh internals, Helm deep-dives, Azure/GCP (AWS concepts transfer).

> Use your existing [Go for Systems](../../Systems%20foundations/Go%20for%20Systems%20/Syllabus.md) syllabus for depth. This phase only needs the networking-tool slice of Go.

---

## Checkpoints

- [ ] **C1: Go fundamentals (week 1–2)**
  - Do the Tour of Go, then *Learn Go with Tests* (the sections up to concurrency).
  - **Proof:** exercises committed, with `go test -race ./...` passing.

- [ ] **C2: Go network tool (week 2)**
  - Build a CLI that checks TCP/179 (BGP) and SSH reachability for every device in NetBox concurrently. Use a worker pool, a `context` timeout per device, a table or JSON output, and unit tests.
  - **Proof:** a repo with a README and tests.

- [ ] **C3: Async Python (week 3)**
  - Rewrite the Phase 2 C3 PyEZ inventory with asyncio (e.g. scrapli async, or asyncssh), limited by a semaphore. It must pass mypy and have pytest tests with a mocked device.
  - **Proof:** before/after run times for 20+ lab devices.

- [ ] **C4: Terraform core (week 4)**
  - Manage NetBox objects, or an AWS VPC, with Terraform. Use a remote/backend state, `plan` then `apply`, edit something by hand, and detect the drift.
  - **Proof:** the HCL, plus a `plan` output showing the drift.

- [ ] **C5: Apstra Terraform provider (week 4)**
  - Read the provider docs and examples. Write HCL that would create a routing zone, a virtual network and a connectivity template. Apply it if you have Apstra access (vLabs).
  - **Proof:** the HCL, plus notes on which Apstra objects map to which resources.

- [ ] **C6: Kubernetes packet path (week 5)**
  - Create a `kind` cluster. Trace pod → ClusterIP Service → pod: find the iptables/IPVS rules kube-proxy created.
  - **Proof:** a diagram plus the rules, annotated.

- [ ] **C7: Kubernetes ↔ fabric BGP (week 5–6)**
  - Peer Calico (or MetalLB in BGP mode) with a leaf in your containerlab fabric. Expose a LoadBalancer Service and reach it from a host in another rack via ECMP.
  - **Proof:** the leaf's route table showing the service /32 with multiple next hops.

- [ ] **C8: Cloud hybrid design (week 6)**
  - Draw an on-prem fabric connected to AWS: Direct Connect, Transit Gateway, VPCs per environment. Include the BGP sessions and the route filtering.
  - **Proof:** a diagram plus a one-page explanation.

## Mini-project: "K8s on the Fabric"
Add a Kubernetes cluster to Fabric-in-a-Box. Its nodes peer with the leaves over BGP, services get advertised into an EVPN VRF, and everything is deployed with Terraform and Ansible.

## Exit gate
- [ ] ≥80% of [questions.md](questions.md) ✅ cold
- [ ] Go tool and K8s-on-fabric demo committed
- [ ] You can explain how a LoadBalancer IP gets from a pod to a host in another rack
