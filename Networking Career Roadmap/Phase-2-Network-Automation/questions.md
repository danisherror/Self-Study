# Phase 2: Self-Test Questions

**R** = recall · **E** = explain · **T** = troubleshoot · **D** = design

---

**1. (R)** Compare NETCONF, RESTCONF and gNMI: transport, encoding, and what each is best at.
<details><summary>Answer</summary>

| | Transport | Encoding | Best at |
|---|---|---|---|
| NETCONF | SSH (port 830) | XML | Transactional config: candidate, validate, commit |
| RESTCONF | HTTPS | XML or JSON | Simple REST-style CRUD on YANG data |
| gNMI | gRPC over HTTP/2 | Protobuf / JSON | Streaming telemetry, plus Get/Set |

All three are model-driven, using YANG.
</details>

**2. (R)** What are a YANG container, list, key, leaf, leaf-list, grouping and augment?
<details><summary>Answer</summary>

- **Container:** groups nodes together.
- **List:** repeated entries, each identified by a **key** (e.g. interface `name`).
- **Leaf:** a single value.
- **Leaf-list:** a list of values.
- **Grouping:** a reusable block, pulled in with `uses`.
- **Augment:** adds nodes into another module's tree.

`config false` marks operational state (read-only).
</details>

**3. (E)** OpenConfig vs vendor-native YANG: trade-offs?
<details><summary>Answer</summary>
OpenConfig is vendor-neutral: one model across Junos, EOS and SONiC. It is operator-driven and strong for telemetry, but its feature coverage lags. Native models cover every feature but lock you to the vendor. In practice, use OpenConfig where it exists and native models for the gaps.
</details>

**4. (E)** What are the candidate and running datastores? Why does the candidate matter for safety?
<details><summary>Answer</summary>
Changes accumulate in the candidate, get validated, then commit atomically to running: all-or-nothing. Combined with confirmed-commit, a bad change reverts automatically. Without a candidate, each edit takes effect immediately, which can leave the device half-configured.
</details>

**5. (E)** What does idempotent mean, and why does it matter for network automation?
<details><summary>Answer</summary>
Running the same automation twice gives the same end state, and the second run changes nothing. It makes runs safe to repeat, makes drift visible (a change on the second run means someone touched the device), and allows declarative "make it so" workflows.
</details>

**6. (E)** Why have a source of truth (NetBox)? What goes in it, and what doesn't?
<details><summary>Answer</summary>
It holds intent in one authoritative place: devices, interfaces, IPs, ASNs, VLANs/VNIs, cabling. Configs are *derived* from it, so they stay consistent and drift can be detected. Operational state (current BGP status, counters) does **not** go in. That belongs to telemetry and monitoring.
</details>

**7. (E)** Why separate data (YAML / NetBox) from templates (Jinja2)?
<details><summary>Answer</summary>
One template serves every device of a role. Changing a fact means editing data, not logic. Data can be validated with a schema, and templates can be tested once. It is the same idea as Apstra's split between "intent" and "rendering".
</details>

**8. (E)** What does Batfish do, and what can't it catch?
<details><summary>Answer</summary>
It parses configs into a vendor-neutral model, computes the control plane and data plane *offline*, and answers questions about them: reachability, BGP sessions, ACL behaviour, undefined references. It can't see runtime facts: hardware faults, software bugs, actual link state, timing, or traffic load. It is also limited by how well it parses each vendor's syntax.
</details>

**9. (D)** List the five pre/post-change checks you'd run on a fabric.
<details><summary>Answer</summary>

1. BGP neighbor count and state per device
2. EVPN route counts (type 2, 3 and 5) per VNI/VRF
3. Interface up/down and error counters on fabric links
4. An LLDP neighbor topology that matches intent
5. End-to-end reachability tests (loopbacks, plus sample hosts per VN)

Compare post-change results against pre-change, not just against "up".
</details>

**10. (R)** What do Netmiko, NAPALM and Nornir each do?
<details><summary>Answer</summary>

- **Netmiko:** SSH/CLI driver (screen scraping).
- **NAPALM:** vendor-neutral getters (`get_bgp_neighbors`, ...), plus config merge/replace with diff and rollback.
- **Nornir:** a Python framework for inventory and concurrency that runs tasks (NAPALM, Netmiko, your own code) across many devices in parallel.
</details>

**11. (E)** Config *replace* vs *merge*: when would you use each?
<details><summary>Answer</summary>
**Replace** installs the full intended config and removes anything else. It is declarative and kills drift, but it is dangerous if your template is incomplete. **Merge** only adds or changes what you send. It is safer for small changes, but leftover config builds up. Mature pipelines aim for replace, with good templates and a diff review.
</details>

**12. (T)** Ansible reports "ok/changed, no failures", but traffic is broken afterwards. Why is that possible, and what should the pipeline have done?
<details><summary>Answer</summary>
Ansible only reports that it pushed config successfully, not that the network is correct. The pipeline should have run Batfish before pushing, run post-checks after pushing (BGP, EVPN routes, reachability), and automatically rolled back (commit confirmed, or `rollback 1`) when they failed.
</details>

**13. (D)** Sketch a CI/CD pipeline for fabric changes and say what each stage stops.
<details><summary>Answer</summary>

1. Lint / schema-check the data: stops typos and bad types.
2. Render configs: stops template errors.
3. Diff against current config, with human review: stops surprises.
4. Batfish: stops broken routing or reachability.
5. Approval: stops unreviewed production changes.
6. Deploy with commit confirmed: limits the blast radius.
7. Post-checks: catch runtime problems.
8. Auto-rollback: limits how long a failure lasts.
</details>

**14. (R)** In PyEZ, what do `Device`, `dev.facts`, Tables/Views and `Config` do?
<details><summary>Answer</summary>

- `Device`: the NETCONF session.
- `dev.facts`: model, version, serial and so on.
- Tables/Views: map RPC output to Python objects (e.g. `RouteTable`, `LLDPNeighborTable`).
- `Config`: load set/text/XML config, `diff()`, `commit_check()`, `commit(confirm=N)`, `rollback()`.
</details>
