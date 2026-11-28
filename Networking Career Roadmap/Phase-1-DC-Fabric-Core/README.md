# Phase 1: DC Fabric Core (≈8 weeks)

**Outcome:** you can design an EVPN-VXLAN spine-leaf fabric on paper, build it by hand in a lab, troubleshoot it, and map every piece onto Apstra's objects.

## The 20% (learn these deeply)
- Clos / spine-leaf design: 3-stage vs 5-stage, collapsed spine, oversubscription math
- eBGP underlay (RFC 7938): ASN scheme, ECMP, BFD
- EVPN-VXLAN: route types 1–5, symmetric IRB, anycast gateway, ESI-LAG multihoming, ERB vs CRB
- Junos basics: commit model, config hierarchy, `show | compare`, `commit confirmed`, rollback
- Apstra concepts: logical device → interface map → rack type → template → blueprint; routing zones, virtual networks, connectivity templates
- Apstra graph model + Intent-Based Analytics (IBA): what "closed-loop intent" means

## Skip for now (backlog)
Multi-vendor details (Arista/NX-OS/SONiC syntax), DCI, multicast/OISM, MPLS-based EVPN, the wider HPE portfolio (one evening's skim is enough), JNCIE-level depth.

---

## Checkpoints

- [ ] **C1: Clos math and design (week 1)**
  - Read Al-Fares (fat-tree) from `../../Papers/`, plus RFC 7938 sections 1–5.
  - Design a fabric for 32 racks × 40 servers × 25G, with 100G uplinks and a 3:1 or better oversubscription. How many spines, and how many uplinks per leaf? What is the largest you can grow before needing 5-stage?
  - **Proof:** `proofs/c1-design.md` with a diagram and every calculation shown.

- [ ] **C2: Underlay (week 2)**
  - Build 2 spines + 4 leaves in containerlab (FRR or vJunos). eBGP on every link, loopbacks advertised, ECMP on, BFD on.
  - Break it: shut a spine link and measure the outage with `ping -i 0.1`, with BFD and without it.
  - **Proof:** topology file + configs, plus a screenshot or text showing a remote loopback reached via **2 next hops**, plus your outage timings.

- [ ] **C3: L2 overlay (week 3)**
  - Add EVPN (iBGP or eBGP overlay) and VXLAN. Two hosts in VLAN 10 on leaf1 and leaf3 ping each other.
  - Capture the traffic on a spine link in Wireshark and label the outer MAC/IP, UDP 4789, the VNI and the inner frame.
  - **Proof:** an annotated pcap screenshot, plus the type-2 and type-3 routes, each explained in one line.

- [ ] **C4: L3 overlay, symmetric IRB (week 4)**
  - Add VLAN 20 in the same VRF, an anycast gateway on all leaves, an L3 VNI, and a type-5 route for an "external" prefix.
  - **Proof:** `proofs/c4-life-of-a-packet.md`: host A (VLAN 10, leaf1) → host B (VLAN 20, leaf3), every lookup and every header, hop by hop.

- [ ] **C5: Multihoming (week 5)**
  - Dual-home a host to leaf3 and leaf4 with ESI-LAG. Fail one link and watch the type-1/type-4 routes and the DF election.
  - **Proof:** before/after route output, plus 5 lines on what "mass withdraw" and "aliasing" did.

- [ ] **C6: Junos operating model (week 5, in parallel)**
  - Practise `commit check`, `commit confirmed 2`, `rollback 1`, `show | compare`, `show | display set`, groups, and `apply-groups`.
  - **Proof:** a cheat sheet in your own words.

- [ ] **C7: Apstra objects (week 6)**
  - Use Juniper vLabs (Apstra sandbox) or the docs and the free Apstra courses.
  - Map your hand-built lab onto Apstra objects: which logical device, interface map, rack type, template, blueprint, routing zone, virtual network and connectivity template it would become.
  - **Proof:** a table with two columns: "my lab thing" → "Apstra object".

- [ ] **C8: Graph model, IBA and root cause (week 7)**
  - Explain how Apstra turns intent into config, then into expected telemetry, then validates it. What is stored in the graph? Write two example graph queries in words (e.g. "all leaf interfaces facing servers in VN 10").
  - **Proof:** a one-page teach-back.

- [ ] **C9: Troubleshooting drill (week 8)**
  - Have a friend break your lab, or script random breakage: VNI mismatch, MTU 1500 on one underlay link, wrong route-target, BGP down.
  - **Proof:** a log of each fault, how you found it, and the commands you used.

## Mini-project: "Fabric in a Box"
A public repo with: the containerlab topology, all configs, a README with your design diagram, your failure-test results (C2, C5) and the life-of-a-packet write-up (C4). You'll reuse it in every later phase.

## Exit gate
- [ ] ≥80% of [questions.md](questions.md) ✅ cold
- [ ] Mini-project pushed
- [ ] You can draw the fabric and explain a VLAN 10 → VLAN 20 packet out loud in 5 minutes, with no notes

**Optional external validation:** JNCIA-Junos, then JNCIS-DC (Juniper's data-center track).
