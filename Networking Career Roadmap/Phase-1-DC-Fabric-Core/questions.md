# Phase 1: Self-Test Questions

Answer each question out loud or on paper **before** you open the answer. Mark it ✅ / 🟡 / ❌.

Question levels: **R** = recall · **E** = explain · **T** = troubleshoot · **D** = design.

---

**1. (R)** Name EVPN route types 1–5 and what each one carries.
<details><summary>Answer</summary>

1. **Ethernet Auto-Discovery.** Per-ES: mass withdraw. Per-EVI: aliasing / load balancing.
2. **MAC/IP Advertisement.** Host MAC, optionally its IP, plus L2 VNI (and L3 VNI under symmetric IRB).
3. **Inclusive Multicast Ethernet Tag.** "I'm a VTEP for this VNI." Builds the ingress-replication flood list for BUM traffic.
4. **Ethernet Segment.** Discovers peers on a shared ES and drives DF election.
5. **IP Prefix.** Advertises subnets / external prefixes without stretching L2.
</details>

**2. (E)** What is the difference between symmetric and asymmetric IRB? Why does symmetric scale better?
<details><summary>Answer</summary>
Asymmetric: the ingress leaf routes *and* bridges, and the egress leaf only bridges. So every leaf must carry every VLAN/VNI, even ones with no local hosts. Symmetric: both the ingress and egress leaves route, and traffic between them uses a per-VRF **L3 VNI**. A leaf only needs the VLANs it has hosts for, plus one L3 VNI per VRF. That means less state and better scale. Type-2 routes then carry both the L2 and L3 VNI, plus the Router-MAC extended community.
</details>

**3. (E)** What is an anycast gateway, and what problem does it solve?
<details><summary>Answer</summary>
Every leaf has the same gateway IP **and** the same MAC for a VLAN. A host's first hop is always its local leaf, so traffic never hairpins to a central router. A VM can move to another rack without re-ARPing.
</details>

**4. (E)** ERB vs CRB: what are they, and which is the modern default?
<details><summary>Answer</summary>
**Edge-Routed Bridging:** routing (IRB) happens on the leaves. **Centrally-Routed Bridging:** routing happens on the spines, or a border pair. ERB is the default: optimal paths, smaller failure domains, and spines stay simple IP transit. CRB hairpins traffic through the spines and concentrates state there.
</details>

**5. (D)** A leaf has 48 × 25G server ports and 6 × 100G uplinks. What is the oversubscription? How would you reach 1:1?
<details><summary>Answer</summary>
Downlink: 48 × 25 = 1200G. Uplink: 6 × 100 = 600G. That is **2:1**. To reach 1:1 you need 1200G of uplink: 12 × 100G, 3 × 400G, or fewer server ports per leaf.
</details>

**6. (E)** Why use eBGP for the underlay (RFC 7938)? What ASN scheme is typical, and why give all spines the *same* ASN?
<details><summary>Answer</summary>
One protocol for underlay and overlay, strong policy control, failure isolation, simple operations, and proven at hyperscale. Typically each leaf (or leaf pair) gets a unique private ASN and **all spines in a tier share one ASN**. AS-path loop prevention then stops leaf→spine→leaf→spine "valley" paths and avoids BGP path hunting.
</details>

**7. (E)** If eBGP on directly connected links already reacts to link-down, why add BFD?
<details><summary>Answer</summary>
Link-down detection only catches *physical* loss of signal. BFD also catches unidirectional links, a hung control plane, failures in an intermediate optic or patch panel, and blackholing where the light stays on. And it detects them in milliseconds, compared with a default BGP hold time of 90 s on Junos.
</details>

**8. (T)** A leaf learns a remote loopback from both spines, but installs only one path. The spines use *different* ASNs. Why, and what is the fix?
<details><summary>Answer</summary>
By default BGP multipath requires identical AS paths, *including the neighbor AS*. Different spine ASNs make the paths differ. Fix: `multipath multiple-as` on Junos (or `bestpath as-path multipath-relax` elsewhere), or give the spines the same ASN.
</details>

**9. (R)** What is VXLAN's overhead, its UDP port, and the minimum underlay MTU for 1500-byte host frames?
<details><summary>Answer</summary>
The overhead is 50 bytes: outer Ethernet 14 + IP 20 + UDP 8 + VXLAN 8. The UDP destination port is **4789**. The underlay MTU must be at least **1550**. In practice, use jumbo frames (9000+) on every fabric link.
</details>

**10. (E)** How is BUM traffic handled in an EVPN-VXLAN fabric without underlay multicast?
<details><summary>Answer</summary>
**Ingress replication.** Each VTEP learns, from type-3 routes, which remote VTEPs participate in a VNI. It sends a unicast copy of each BUM frame to each of them. ARP suppression (a proxy-ARP built from type-2 MAC/IP routes) cuts most ARP flooding.
</details>

**11. (E)** In ESI-LAG multihoming, what are the ESI, the DF, mass withdraw and aliasing?
<details><summary>Answer</summary>
- **ESI:** the identifier shared by all leaves attached to the same multihomed link bundle.
- **DF (Designated Forwarder):** the one leaf per ES and VLAN that forwards BUM traffic *to* the host, so the host never receives duplicates. It is elected using type-4 routes.
- **Mass withdraw:** if a leaf loses its ES link, it withdraws one per-ES type-1 route, and remote VTEPs drop that next hop for *all* MACs at once.
- **Aliasing:** remote VTEPs load-balance to every leaf on the ES, even leaves that never advertised a given MAC.
</details>

**12. (D)** When do you need a 5-stage Clos (superspine)? What is a collapsed spine for?
<details><summary>Answer</summary>
You need 5-stage when the leaf count exceeds the spine port count. You then build pods (3-stage each) joined by a superspine layer. A collapsed spine is for small sites: two switches act as both spine and leaf, with access switches or servers attached via ESI-LAG.
</details>

**13. (R)** On Junos, what do `commit check`, `commit confirmed 5`, `rollback 1` and `show | compare` each do?
<details><summary>Answer</summary>

- `commit check`: validates the candidate config without applying it.
- `commit confirmed 5`: applies the config, and rolls it back automatically in 5 minutes unless you commit again. It is your safety net against locking yourself out.
- `rollback 1`: loads the previous committed config into the candidate. You still have to commit it.
- `show | compare`: shows the diff between candidate and active config.
</details>

**14. (E)** In Apstra, what are a logical device, a device profile, an interface map, a rack type, a template and a blueprint? Put them in order.
<details><summary>Answer</summary>

- **Logical device:** abstract port layout and roles (e.g. "48 × 25G + 6 × 100G").
- **Device profile:** real hardware capabilities.
- **Interface map:** binds a logical device to a device profile.
- **Rack type:** leaves, servers and links per rack, built from logical devices.
- **Template:** fabric-wide design, made of rack types, spine count and ASN / overlay policy.
- **Blueprint:** a live instance of a template with resources (IPs, ASNs, VNIs) assigned, which is where you operate.

Order: logical device → interface map → rack type → template → blueprint.
</details>

**15. (E)** Why does Apstra store everything in a graph? What does "closed-loop intent" mean?
<details><summary>Answer</summary>
A fabric *is* a graph: devices, interfaces, links, VNs, policies and their relationships. Storing intent as a graph lets Apstra generate configs from queries and derive the **expected** operational state (e.g. "this BGP session should be up", "this VN should exist on these leaves"). It then compares the expected state with live telemetry. Closed loop means: intent → config → expected state → continuous validation → anomaly / root cause, not "push config and hope".
</details>

**16. (T)** Two hosts in VLAN 10 on the *same* leaf can ping each other, but not hosts in VLAN 10 on a *remote* leaf. Give your troubleshooting order.
<details><summary>Answer</summary>

1. Check underlay reachability between VTEP loopbacks (sourced from the loopback).
2. Check the BGP EVPN session is up and routes are being exchanged.
3. Check the type-3 route from the remote VTEP was received, so it is in the flood list.
4. Check the VLAN→VNI mapping and route targets match on both leaves.
5. Check underlay MTU: ping with DF set at size 1600+.
6. Check the type-2 route for the remote MAC is installed.
7. Check the remote VTEP appears in the VXLAN tunnel / remote-VTEP table.
</details>

**17. (D)** Why prefer type-5 routes over stretching a VLAN for connectivity between data centers?
<details><summary>Answer</summary>
Type-5 routes advertise IP prefixes. They keep failure domains separate (no BUM flooding or broadcast storms across the WAN), reduce MAC state, and allow summarization. Only stretch L2 when an application truly needs it.
</details>

**18. (T)** After a change, VLAN 10 works but large file transfers between racks stall while small pings succeed. What is your first suspect?
<details><summary>Answer</summary>
An MTU / fragmentation problem on an underlay link, for example an interface left at 1500. Test with `ping` using do-not-fragment, from size 1400 upward, between VTEP loopbacks.
</details>
