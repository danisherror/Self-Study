# Phase 4: Self-Test Questions

**R** = recall · **E** = explain · **T** = troubleshoot · **D** = design

---

## Go

**1. (E)** Goroutine vs OS thread? Unbuffered vs buffered channel? When would you use a mutex instead of a channel?
<details><summary>Answer</summary>
Goroutines are cheap (KB-sized stacks) and the Go runtime multiplexes them onto OS threads (the M:N model). An **unbuffered** channel is a synchronous handoff: the sender blocks until a receiver takes the value. A **buffered** channel lets the sender continue until the buffer is full. Use a mutex to protect shared state (e.g. a map of results). Use channels to pass ownership of data or to signal between goroutines.
</details>

**2. (E)** What is `context.Context` for?
<details><summary>Answer</summary>
It carries cancellation, deadlines and timeouts (plus request-scoped values) across API boundaries and goroutines. With one `ctx` timeout per device in a poller, a single hung switch can't stall the whole run.
</details>

**3. (R)** How do you wrap and inspect errors in Go?
<details><summary>Answer</summary>
Wrap with `fmt.Errorf("dial %s: %w", host, err)`. Test with `errors.Is(err, target)` for a specific value, or `errors.As(err, &typed)` to pull out an error of a given type.
</details>

**4. (T)** Your Go poller sometimes returns corrupted results. What tool do you run first?
<details><summary>Answer</summary>
`go test -race` (or `go run -race`), which finds data races, typically several goroutines writing to the same map or slice with no lock.
</details>

## Python

**5. (E)** When does asyncio help and when doesn't it? How do you limit concurrency?
<details><summary>Answer</summary>
It helps with **I/O-bound** work: SSH, NETCONF and HTTP to many devices. It does not help with CPU-bound work, which is blocked by the GIL; use multiprocessing for that. Limit concurrency with an `asyncio.Semaphore` around each device task, then `asyncio.gather` the tasks.
</details>

**6. (E)** What do type hints + mypy and pytest fixtures/parametrize buy you in network tooling?
<details><summary>Answer</summary>
Type checking catches wrong shapes (e.g. passing a dict where a Device was expected) before you run against production. Fixtures provide mocked devices and canned outputs. `parametrize` runs one test over many parser inputs or vendors, so you can test without a lab.
</details>

## Terraform

**7. (E)** What is Terraform state? Why use remote state with locking? What is drift?
<details><summary>Answer</summary>
State maps the resources in your config to real object IDs and attributes. Remote state with locking lets a team share it safely, so two applies can't run at once. **Drift** means the real infrastructure changed outside Terraform. `plan` shows it as a diff.
</details>

**8. (R)** What do `plan`, `apply`, `import`, providers and modules each do?
<details><summary>Answer</summary>

- `plan`: shows the changes needed to reach the declared state.
- `apply`: makes those changes.
- `import`: brings an existing object under management.
- **Providers:** plugins that talk to an API (AWS, NetBox, Apstra).
- **Modules:** reusable groups of resources.
</details>

**9. (E)** Why is managing Apstra with Terraform useful, if Apstra is already intent-based?
<details><summary>Answer</summary>
Apstra models intent *inside* the fabric. Terraform puts that intent in **Git**, which gives you review, history, CI and repeatable environments. It also lets one workflow cover Apstra together with cloud, DNS, IPAM and so on.
</details>

## Kubernetes networking

**10. (R)** What are the Kubernetes networking model's rules?
<details><summary>Answer</summary>
Every pod gets its own IP. Pods can reach all other pods without NAT, and nodes can reach all pods. The CNI plugin implements this.
</details>

**11. (E)** How does a ClusterIP Service actually work?
<details><summary>Answer</summary>
The ClusterIP is a virtual IP that no interface owns. kube-proxy watches the Service's endpoints and programs **iptables or IPVS DNAT** rules on every node, rewriting VIP:port to one backend pod's IP:port. Cilium can replace kube-proxy with eBPF.
</details>

**12. (E)** How does Calico use BGP?
<details><summary>Answer</summary>
Each node runs a BGP agent (BIRD) and advertises its pod CIDR blocks: node-to-node mesh by default, or peering with the ToR/leaf (or route reflectors) at scale. The fabric then routes to pods natively, with no overlay.
</details>

**13. (E)** MetalLB L2 mode vs BGP mode?
<details><summary>Answer</summary>
**L2 mode:** one node answers ARP for the service IP, which means failover but no load sharing. **BGP mode:** the nodes advertise the service /32 to the leaves, and the leaves ECMP across the nodes, which gives real load balancing and fast failover.
</details>

**14. (R)** NodePort vs LoadBalancer vs Ingress?
<details><summary>Answer</summary>

- **NodePort:** a high port opened on every node.
- **LoadBalancer:** an external IP (from a cloud LB or MetalLB) that forwards to the service.
- **Ingress:** HTTP(S) L7 routing (by host or path) through an ingress controller, usually itself exposed through a LoadBalancer.
</details>

## Cloud

**15. (E)** In AWS, what are a subnet, a route table, an IGW, a NAT GW, a security group vs a NACL, a TGW and Direct Connect?
<details><summary>Answer</summary>

- **Subnet:** scoped to one availability zone.
- **Route table:** per subnet.
- **IGW:** internet access for public subnets.
- **NAT GW:** outbound-only internet access for private subnets.
- **Security groups:** stateful, attached per instance or ENI. **NACLs:** stateless, per subnet.
- **Transit Gateway:** a hub router joining many VPCs and on-prem networks.
- **Direct Connect:** a private circuit to AWS, with BGP over it.
</details>
