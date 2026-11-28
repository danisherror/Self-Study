# Phase 1: Resources (use the top 3; the rest are for reference)

## Core
1. Dinesh G. Dutt, *Cloud Native Data Center Networking* (O'Reilly, 2019): Clos, BGP and EVPN chapters. Best single book for this phase.
2. Dinesh G. Dutt, *BGP in the Data Center* and *EVPN in the Data Center* (short, free O'Reilly reports)
3. [containerlab](https://containerlab.dev): the lab tool for every phase

## RFCs (read the intro and the key sections, not cover to cover)
- [RFC 7938](https://www.rfc-editor.org/rfc/rfc7938): BGP for routing in large-scale data centers
- [RFC 7348](https://www.rfc-editor.org/rfc/rfc7348): VXLAN
- [RFC 7432](https://www.rfc-editor.org/rfc/rfc7432): BGP MPLS-based EVPN (route types 1–4, multihoming)
- [RFC 8365](https://www.rfc-editor.org/rfc/rfc8365): EVPN as a network virtualization overlay (VXLAN)
- [RFC 9135](https://www.rfc-editor.org/rfc/rfc9135): integrated routing and bridging (symmetric/asymmetric IRB)
- [RFC 9136](https://www.rfc-editor.org/rfc/rfc9136): IP prefix advertisement (type 5)

## Juniper / Apstra
- [Juniper Apstra documentation](https://www.juniper.net/documentation/product/us/en/juniper-apstra/)
- Juniper's EVPN-VXLAN data center architecture guide (on juniper.net/documentation)
- Juniper Learning Portal: free "Open Learning" courses, including Apstra and Junos
- [Juniper vLabs](https://jlabs.juniper.net/vlabs/): free browser-based Junos and Apstra sandboxes

## Already in this repo
- `../../Papers/`: Al-Fares 2008 (fat-tree), VL2, Jupiter Rising (Google's Clos at scale)
- `../../Systems foundations/Advanced Computer Networks/`: its EVPN containerlab project is the same lab as C2–C4
