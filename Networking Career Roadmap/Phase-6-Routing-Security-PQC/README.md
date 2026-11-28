# Phase 6: Routing Security & Post-Quantum Crypto (≈3 weeks)

**Outcome:** you can harden a fabric's control plane and BGP edge, run RPKI route-origin validation, and explain how post-quantum crypto affects network gear.

## The 20%
- **Routing security:** RPKI/ROV, ASPA (concept), BGP hygiene (prefix filters, max-prefix, GTSM, TCP-AO)
- **Control-plane protection:** Junos lo0 firewall filters, policers / CoPP
- Segmentation basics: VRFs as security boundaries in EVPN
- **Post-quantum:** NIST ML-KEM, ML-DSA, SLH-DSA; **hybrid key exchange** in TLS 1.3 / IKEv2; "harvest now, decrypt later"; crypto agility
- MACsec vs IPsec (where each applies)

## Skip for now
BGPsec internals, QKD, fuzzing, NGFW/SRX policy depth, SIEM/SOC tooling.

---

## Checkpoints

- [ ] **C1: RPKI/ROV lab (week 1)**
  - Run Routinator (or another relying-party validator) in containerlab, connect your edge router to it over RTR, and drop *invalid* routes.
  - Simulate a hijack: a second AS originates your prefix and gets rejected.
  - **Proof:** the validation state of each route, before and after the hijack.

- [ ] **C2: BGP edge hygiene template (week 1)**
  - Write one Junos peer template with inbound/outbound prefix filters, max-prefix, GTSM (TTL security), TCP-AO or MD5 authentication, and bogon filtering.
  - **Proof:** the template, with a comment beside each line naming the threat it stops.

- [ ] **C3: Protect the routing engine (week 2)**
  - Write a lo0 filter that permits only BGP and BFD from known peers, SSH/NETCONF/gNMI from the management subnet, and NTP/SNMP from their servers, with policed ICMP. Everything else is discarded and counted.
  - **Proof:** the filter, plus an nmap scan from an untrusted host showing everything closed.

- [ ] **C4: Post-quantum hands-on (week 2–3)**
  - With OpenSSL 3.5+ (which has native ML-KEM / ML-DSA), make a TLS 1.3 connection that uses a hybrid group (e.g. `X25519MLKEM768`), and capture the larger ClientHello.
  - **Proof:** the command, the handshake capture, and a comparison of key share sizes.

- [ ] **C5: Crypto inventory (week 3)**
  - List every place crypto appears in your fabric: SSH, NETCONF/TLS, gNMI TLS, BGP authentication, MACsec, IPsec, SNMPv3, the Apstra UI/API, and certificates.
  - **Proof:** a table with columns for the algorithm used today, the quantum risk (high for key exchange, lower for signatures), and the migration path.

## Mini-project: "Hardened Fabric"
Add the C2 and C3 configs to Fabric-in-a-Box via your pipeline (Phase 2), with Batfish checks that confirm the filters don't break BGP. Add the crypto inventory as a doc.

## Exit gate
- [ ] ≥80% of [questions.md](questions.md) ✅ cold
- [ ] Hardened fabric merged through the pipeline
- [ ] You can explain "why key exchange first?" for PQC in 60 seconds
