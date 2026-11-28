# Phase 7: Capstone + Interview Prep (≈4 weeks)

**Outcome:** one public project that proves you can do everything an Apstra-style role needs, and you can talk about it under interview pressure.

## Capstone: "Mini Intent-Based Fabric Manager"
Build a small version of the closed loop Apstra runs, reusing everything from Phases 1–6:

```
Intent (NetBox / YAML) ──► Render (Go or Jinja2) ──► Validate (Batfish) ──► Deploy (pipeline, commit-confirmed)
        ▲                                                                           │
        │                                                                           ▼
 Agent explains / proposes fix ◄── Anomaly (stats) ◄── Expected vs actual ◄── Telemetry (gNMI → Prometheus)
```

- [ ] **Intent model:** a fabric, VNs, VRFs and a K8s cluster, declared in one place
- [ ] **Expected-state generator:** from intent, generate the list of BGP sessions, EVPN routes and LLDP neighbors that *should* exist (the core Apstra idea)
- [ ] **Validator:** continuously compares expected state with live telemetry, and raises a specific anomaly ("leaf3 missing type-3 from leaf1 for VNI 10010")
- [ ] **Agent:** an MCP tool `get_anomalies()` plus your Phase 5 tools; explains the root cause, and proposes a fix behind approval
- [ ] **Security:** the hardened configs from Phase 6, read-only agent by default
- [ ] **Docs:** an architecture diagram, a README, a 5–8 min demo video, and a blog post: "What I learned building a mini Apstra"

## Interview prep checklist
- [ ] Re-run *all* phase questions cold. Target ≥90% ✅.
- [ ] **System design drills** (45 min each, out loud, drawn on a whiteboard):
  - [ ] Design a fabric for 2,000 servers across 2 halls with DCI
  - [ ] Design a 1,024-GPU training backend network
  - [ ] Migrate a legacy 3-tier / MLAG data center to EVPN-VXLAN with no downtime
  - [ ] Design telemetry and alerting for 500 switches
  - [ ] Design a safe AI assistant that can change network config
- [ ] **Troubleshooting drills:** 10 broken-lab scenarios, timed
- [ ] **Customer framing:** explain intent-based networking to a non-technical manager in 2 minutes (Apstra roles are often customer-facing)
- [ ] **Story bank:** 5 STAR stories (a hard bug, a failure, a disagreement, learning fast, teaching someone)
- [ ] Résumé bullets rewritten from your proofs (numbers: convergence ms, eval score, number of devices)

## Exit gate
- [ ] Capstone public, with demo video
- [ ] All 5 design drills done at least once
- [ ] Applying
