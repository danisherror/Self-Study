# Phase 6: Self-Test Questions

**R** = recall · **E** = explain · **T** = troubleshoot · **D** = design

---

**1. (E)** Prefix hijack vs route leak?
<details><summary>Answer</summary>
**Hijack:** an AS originates a prefix it doesn't own (or a more-specific of it), by accident or on purpose. **Leak:** an AS re-advertises routes beyond their intended scope, e.g. passing one provider's routes to another provider. The origin is correct, but the path violates routing policy.
</details>

**2. (E)** How does RPKI route-origin validation work? What are the three states?
<details><summary>Answer</summary>
Resource holders publish **ROAs** (prefix, max-length, authorized origin ASN), signed through the RIR certificate hierarchy. A relying-party validator (e.g. Routinator) fetches and verifies them, then feeds validated payloads to routers over the **RTR** protocol. The router checks each route's origin AS and prefix length, giving one of three states: **Valid**, **Invalid** or **NotFound**. Common policy: drop Invalid, accept the rest.
</details>

**3. (E)** What doesn't ROV stop? What helps?
<details><summary>Answer</summary>
ROV checks only the *origin*. A **forged-origin** hijack, where the attacker prepends the real origin AS, passes it, and so do **route leaks**. **ASPA** (provider authorization) checks that the AS path is plausible against customer→provider relationships, which catches leaks and many path forgeries. BGPsec signs full paths but is barely deployed.
</details>

**4. (T)** Your ROA for 203.0.113.0/24 has maxLength /24, and you start announcing a /25 for traffic engineering. What happens?
<details><summary>Answer</summary>
The /25 is **Invalid** (longer than maxLength), so networks doing ROV drop it. Create a ROA that covers the /25. Prefer specific ROAs over loosening maxLength: RFC 9319 advises against maxLength because it makes forged-origin sub-prefix hijacks possible.
</details>

**5. (R)** What do GTSM, TCP-AO and max-prefix each protect against?
<details><summary>Answer</summary>

- **GTSM (RFC 5082):** the peer sends with TTL 255, and the receiver accepts only TTL 254–255 (for a directly connected peer). Spoofed BGP packets from far away arrive with a lower TTL and are dropped.
- **TCP-AO (RFC 5925):** authenticates the BGP TCP session with stronger algorithms than MD5, and supports key rollover.
- **Max-prefix:** tears down or warns on a session if the peer suddenly sends far more routes than expected, as in a leak or full-table mistake.
</details>

**6. (E)** What does a Junos lo0 filter protect, and why the policers?
<details><summary>Answer</summary>
A filter on lo0 applies to all traffic destined to the **routing engine**, whatever interface it arrives on. It allows only the protocols and sources you expect and drops the rest. Policers cap even *allowed* traffic (ICMP, BGP, SSH) so a flood can't starve the CPU and bring down routing protocols.
</details>

**7. (E)** How do Shor's and Grover's algorithms affect today's cryptography?
<details><summary>Answer</summary>
**Shor** breaks RSA, Diffie-Hellman and elliptic-curve crypto (ECDH, ECDSA) once a large enough quantum computer exists, so key exchange and signatures must be replaced. **Grover** gives roughly a square-root speed-up on brute force, which in effect halves symmetric key strength. AES-256 and SHA-384 or larger remain fine.
</details>

**8. (R)** Name the three NIST PQC standards and their roles.
<details><summary>Answer</summary>

- **FIPS 203, ML-KEM** (from Kyber): key encapsulation, used for key exchange.
- **FIPS 204, ML-DSA** (from Dilithium): signatures.
- **FIPS 205, SLH-DSA** (from SPHINCS+): stateless hash-based signatures, a conservative backup.
</details>

**9. (E)** Why use *hybrid* key exchange (e.g. X25519MLKEM768) instead of pure post-quantum?
<details><summary>Answer</summary>
Hedging. The session stays secure if *either* the classical or the post-quantum algorithm holds. The PQ algorithms are new and could have flaws or implementation bugs, while X25519 is well understood. The cost is a bigger handshake (an ML-KEM-768 key share is about 1.2 KB).
</details>

**10. (E)** What is "harvest now, decrypt later", and why does it make key exchange more urgent than signatures?
<details><summary>Answer</summary>
Attackers can record encrypted traffic today and decrypt it once quantum computers arrive. Confidentiality of long-lived data is therefore already at risk, so key exchange must migrate first. Signatures only need to resist forgery *at the moment they are verified*, so they can migrate later.
</details>

**11. (E)** What is crypto agility, and why does it matter for network gear?
<details><summary>Answer</summary>
Crypto agility is the ability to inventory every place crypto is used and swap algorithms through config or software updates, without replacing hardware or redesigning the network. Network devices live 7–10+ years and MACsec/IPsec often run in ASICs or NICs, so gear bought now must be able to support PQC later.
</details>

**12. (R)** MACsec vs IPsec?
<details><summary>Answer</summary>
**MACsec (802.1AE):** L2, hop by hop, line-rate in hardware. It encrypts each link (e.g. between data centers or on campus uplinks) and is decrypted at every hop. **IPsec:** L3, end to end across routed networks, used for site-to-site VPNs. Quantum-safe variants of both depend on PQ or hybrid key exchange (IKEv2 hybrid / post-quantum pre-shared keys; MKA with PPKs).
</details>
