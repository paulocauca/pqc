# Post-Quantum Cryptography (PQC) - Daily Study & Monitoring

Welcome to the **Post-Quantum Cryptography (PQC)** repository. This repository is dedicated to the systematic study, daily monitoring, and mastery of PQC concepts, focusing on their mathematical foundations, security strengths, and practical cybersecurity applicability for the modern internet.

---

## 🎯 Repository Goals

The main objectives of this repository are:
1. **Master the Standards:** To deeply understand and analyze the official NIST Post-Quantum Cryptography Standards (FIPS 203, FIPS 204, and FIPS 205).
2. **Track the Frontier:** To monitor daily news, scientific papers, and industry shifts regarding quantum-resistant migration, security vulnerabilities, and network protocol integrations (e.g., TLS, SSH, VPNs).
3. **Dual-Language Education:** To build a high-quality, comprehensive study resource in both **English** and **Portuguese (pt-BR)** to bridge the knowledge gap for security professionals.
4. **Practical Application:** To analyze and document how these algorithms apply to securing communication, databases, and enterprise platforms in the real world.

---

## 📅 Latest Study Material

Here are the direct links to the latest study sheets and news digests:

*To see the full learning progression, view the [Study Timeline](./timeline).*
- **English (EN):** [Day 79 - Post-Quantum Automated Certificate Management (ACME draft-ar-acme-pqc-tlsjws-02, RFC 9964 & RFC 9883): Deprecating ES256, AKP JWS Rollovers, and PKCS#10 ML-KEM Proof-of-Possession (2026-12-07)](en/2026-12-07-pqc_acme_rfc9964_rfc9883_pkcs10_automation.pdf)
- **Português (PT-BR):** [Dia 79 - Gerenciamento Automatizado de Certificados Pós-Quântico (ACME draft-ar-acme-pqc-tlsjws-02, RFC 9964 e RFC 9883): Depreciação do ES256, Rollover JWS com AKP e Proof-of-Possession ML-KEM no PKCS#10 (2026-12-07)](pt-BR/2026-12-07-pqc_acme_rfc9964_rfc9883_pkcs10_automation.pdf)
- **English (EN):** [Day 79 - Post-Quantum Automated Certificate Management (ACME draft-ar-acme-pqc-tlsjws-02, RFC 9964 & RFC 9883): Deprecating ES256, AKP JWS Rollovers, and PKCS#10 ML-KEM Proof-of-Possession (2026-12-07)](en/2026-12-07-pqc_acme_rfc9964_rfc9883_pkcs10_automation.pdf)
- **Português (PT-BR):** [Dia 79 - Gerenciamento Automatizado de Certificados Pós-Quântico (ACME draft-ar-acme-pqc-tlsjws-02, RFC 9964 e RFC 9883): Depreciação do ES256, Rollover JWS com AKP e Proof-of-Possession ML-KEM no PKCS#10 (2026-12-07)](pt-BR/2026-12-07-pqc_acme_rfc9964_rfc9883_pkcs10_automation.pdf)

*To see the full learning progression, view the [Study Timeline](./timeline).*

---

## 📚 Credits & Original Material

We acknowledge the original research, standards, and drafts provided by the **National Institute of Standards and Technology (NIST)** and the cryptography community:

### Official NIST FIPS Standards (Stored in `resources/`)
*   **FIPS 203 (ML-KEM):** [Module-Lattice-Based Key-Encapsulation Mechanism Standard](./resources/NIST.FIPS.203.pdf) — Derived from CRYSTALS-Kyber. Used for secure key exchange.
*   **FIPS 204 (ML-DSA):** [Module-Lattice-Based Digital Signature Standard](./resources/NIST.FIPS.204.pdf) — Derived from CRYSTALS-Dilithium. Used for general-purpose digital signatures.
*   **FIPS 205 (SLH-DSA):** [Stateless Hash-Based Digital Signature Standard](./resources/NIST.FIPS.205.pdf) — Derived from SPHINCS+. Used as a robust alternative signature scheme.

### Daily Tracking News & Resources (2026-07-09)
* [TLS 1.3 Hybrid Key Exchange using X25519Kyber768 / ML-KEM](https://www.netmeister.org/blog/tls-hybrid-kex.html) (October 2024)
* [Post-Quantum Hybrid Key Exchange for TLS 1.3 - Inside.java](https://inside.java/2026/02/17/tls-post-quantum-hybrid-key-exchange) (February 2026)
* [Hybrid Key Exchange Today: Why X25519 + ML-KEM Is the Interim Default - NetGuardia](https://netguardia.com/privacy/encryption/hybrid-key-exchange-today-why-x25519-ml-kem-is-the-interim-default) (April 2026)
* [Hybrid KEM: Running X25519 and ML-KEM Together in TLS - AfterRSA](https://www.afterrsa.com/atlas/pqc/hybrid-kem) (April 2026)

### Daily Tracking News & Resources (2026-07-10)
* [OpenSSH Post-Quantum Cryptography](https://www.openssh.org/pq.html) (2025/2026)
* [Ubuntu 26.04 Post-Quantum SSH Hardening](https://computingforgeeks.com/ubuntu-2604-post-quantum-ssh-hardening/) (April 2026)
* [OpenSSH 9.9 released with mlkem768x25519-sha256 - 4sysops](https://4sysops.com/archives/openssh-99-new-features-enhanced-security-with-post-quantum-key-exchange-mlkem768x25519-sha256-and-dsa-removal) (November 2024)

### Daily Tracking News & Resources (2026-07-11)
* [WireGuard Protocol and Cryptography Documentation](https://www.wireguard.com/protocol/) (2025/2026)
* [Post-quantum WireGuard - Cryptology ePrint Archive](https://eprint.iacr.org/2020/379) (Hülsing et al., 2020)
* [VPN Protocols in 2026: Deep Dive into WireGuard, OpenVPN, IKEv2, and Next-Gen Standards](https://tunnelpicks.net/blog/vpn-protocols-2026-wireguard-openvpn-ikev2) (June 2026)
* [Post-Quantum Networking: WireGuard PQC and the Future of the VPN](https://www.fosslinux.com/156600/post-quantum-networking-wireguard-pqc-and-the-future-of-the-vpn.htm) (June 2026)

### Daily Tracking News & Resources (2026-07-12)
* [Post-Quantum Cryptography in 2026: Where Browsers, CAs, and Enterprises Actually Stand - TigerTrust](https://www.tigertrust.io/blog/post-quantum-cryptography-2026-status) (Marcus Webb, March 2026)
* [Quantum-Secure Internet: Post-Quantum Cryptography, National Rollouts, and the Future of Digital Trust - RI Study Post](https://www.ristudypost.com/2026/01/quantum-secure-internet-post-quantum.html) (January 2026)
* [Post-Quantum Cryptography in 2026 - PQC Standards, Lattice-Based Encryption, and Quantum-Safe Security - Internet Pros](https://internet-pros.com/blog/post-quantum-cryptography-pqc-2026/) (2026)

### Daily Tracking News & Resources (2026-07-13)
* [NIST FIPS 204: Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final) (NIST, August 2024)
* [NIST FIPS 205: Stateless Hash-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/205/final) (NIST, August 2024)
* [Post-Quantum Cryptography 2026: The Age of Deployment - CIR Report](https://www.cir-inc.com/product/post-quantum-cryptography-2026) (July 2026)
* [Encryption Consulting - The PQC Signature Selection Playbook & Firmware Signatures](https://www.encryptionconsulting.com/) (2025/2026)

### Daily Tracking News & Resources (2026-07-14)
* [RFC 9370: Multiple Key Exchanges in IKEv2](https://www.rfc-editor.org/rfc/rfc9370.html) (IETF, May 2023)
* [IETF Draft: Post-quantum Hybrid Key Exchange with ML-KEM in IKEv2](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-mlkem/) (Kampanakis, September 2025)
* [Cloudflare: Cloudflare One goes Post-Quantum with Hybrid ML-KEM IPsec](https://blog.cloudflare.com/post-quantum-sase/) (Cloudflare, 2026)
* [Integrating PQC into StrongSwan: ML-KEM integration for IPsec/IKEv2](https://semiiphub.com/pulse/expert-perspectives/integrating-pqc-into-strongswan-ml-kem-integration-for-ipsec-ikev2) (December 2025)

### Daily Tracking News & Resources (2026-07-16)
[TigerTrust Blog: Post-Quantum Cryptography in 2026](https://www.tigertrust.io/blog/post-quantum-cryptography-2026-status)

### Daily Tracking News & Resources (2026-07-17)
*   [TigerTrust: PQC in 2026](https://www.tigertrust.io/blog/post-quantum-cryptography-2026-status)\n*   [RI Study Post: Quantum-Secure Internet](https://www.ristudypost.com/2026/01/quantum-secure-internet-post-quantum.html)\n*   [NIST PQC Project](https://csrc.nist.gov/projects/post-quantum-cryptography)

### Daily Tracking News & Resources (2026-07-18)
[Cloudflare: Post-Quantum Cryptography Crosses the 50% Threshold](https://shattered.io/post-quantum-cryptography-2026/) | [Arxiv: Measurement Study of Post-Quantum Readiness of Internet: 2026](https://arxiv.org/html/2606.16473)

### Daily Tracking News & Resources (2026-07-19)
*   [Measurement Study of Post-Quantum Readiness of Internet: 2026 (arxiv.org)](https://arxiv.org/html/2606.16473)\n*   [Post-Quantum Cryptography 2026: Real Status of PQC Adoption (tigertrust.io)](https://www.tigertrust.io/blog/post-quantum-cryptography-2026-status)\n*   [The State of Post-Quantum Cryptography Adoption in 2026 (cybertechnologyinsights.com)](https://cybertechnologyinsights.com/whitepaper/the-state-of-post-quantum-cryptography-adoption-in-2026/)

### Daily Tracking News & Resources (2026-07-20)
*   [TigerTrust - Post-Quantum Cryptography in 2026: Where Browsers, CAs, and Enterprises Actually Stand](https://www.tigertrust.io/blog/post-quantum-cryptography-2026-status)

### Daily Tracking News & Resources (2026-07-21)
- [Post-Quantum Cryptography 2026: Real Status of PQC Adoption](https://www.tigertrust.io/blog/post-quantum-cryptography-2026-status)\n- [Measurement Study of Post-Quantum Readiness of Internet: 2026](https://arxiv.org/html/2606.16473)\n- [The State of Post-Quantum Cryptography Adoption in 2026](https://cybertechnologyinsights.com/whitepaper/the-state-of-post-quantum-cryptography-adoption-in-2026/)

### Daily Tracking News & Resources (2026-07-23)
- [Post-Quantum Cryptography (PQC) Network Instrument: Measuring PQC Adoption Rates and Identifying Migration Pathways](https://arxiv.org/html/2408.00054v3)

### Daily Tracking News & Resources (2026-07-23)
- [Post-Quantum Cryptography (PQC) Network Instrument: Measuring PQC Adoption Rates and Identifying Migration Pathways](https://arxiv.org/html/2408.00054v3)

### Daily Tracking News & Resources (2026-07-24)
- [TigerTrust: Post-Quantum Cryptography in 2026](https://www.tigertrust.io/blog/post-quantum-cryptography-2026-status)\n- [NIST PQC Project](https://csrc.nist.gov/projects/post-quantum-cryptography)\n- [Science of Security Virtual Organization: Measuring PQC Adoption](https://sos-vo.org/node/109281)

### Daily Tracking News & Resources (2026-07-25)
[Post-Quantum Cryptography 2026: Real Status of PQC Adoption](https://www.tigertrust.io/blog/post-quantum-cryptography-2026-status)

### Daily Tracking News & Resources (2026-07-26)
- [TigerTrust: Post-Quantum Cryptography in 2026](https://www.tigertrust.io/blog/post-quantum-cryptography-2026-status)\n- [IEEE Spectrum: The Urgency of Post Quantum Cryptography Adoption](https://spectrum.ieee.org/post-quantum-cryptography-standards-nist)

### Daily Tracking News & Resources (2026-07-27)
[Post-Quantum Cryptography in Practice: A Literature Review of Protocol-Level Transitions and Readiness](https://eprint.iacr.org/2025/1668)

### Daily Tracking News & Resources (2026-07-28)
[1] Measurement Study of Post-Quantum Readiness of Internet: 2026 (arxiv.org) [2] The State of Post-Quantum Cryptography Adoption in 2026 (cybertechnologyinsights.com)

### Daily Tracking News & Resources (2026-07-29)
[From Early Warning Signs to the Workbench: the PQC Update 2026 Shows that the Post-Quantum Era Has Begun](https://www.cybersecurity.blog.aisec.fraunhofer.de/en/from-early-warning-signs-to-the-workbench-the-pqc-update-2026-shows-that-the-post-quantum-era-has-begun)

### Daily Tracking News & Resources (2026-09-16)
- No new references today.

### Daily Tracking News & Resources (2026-09-17)
* NIST SP 800-208: Recommendation for Stateful Hash-Based Signature Schemes\n* RFC 8391: XMSS: eXtended Merkle Signature Scheme\n* FIPS 205: Stateless Hash-Based Digital Signature Standard

### Daily Tracking News & Resources (2026-09-18)
* [Cloudflare Blog: Don't let the quantum apocalypse catch you unprepared](https://blog.cloudflare.com/post-quantum-timing/)

### Daily Tracking News & Resources (2026-09-19)
- [NIST FIPS 204: Module-Lattice-based Digital Signature Standard (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final)
- [NIST FIPS 205: Stateless Hash-based Digital Signature Standard (SLH-DSA)](https://csrc.nist.gov/pubs/fips/205/final)
- [Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile](https://datatracker.ietf.org/doc/html/rfc5280)


### Daily Tracking News & Resources (2026-09-20)
[No new references for today]

### Daily Tracking News & Resources (2026-09-21)
- [IETF Draft: DNSSEC signing with P-curves](https://datatracker.ietf.org/doc/draft-ietf-dnsop-dnssec-pcurves/)\n- NIST Post-Quantum Cryptography Project

### Daily Tracking News & Resources (2026-09-22)
*   NISTIR 8413: Status Report on the Third Round of the NIST Post-Quantum Cryptography Standardization Process\n*   ETSI TR 103 619: Cryptographic Suites

### Daily Tracking News & Resources (2026-09-24)
- 

### Daily Tracking News & Resources (2026-09-25)
- RFC 7519: JSON Web Token (JWT)\n- NIST FIPS 204: Module-Lattice-Based Digital Signature Standard (ML-DSA)\n- IETF Drafts on PQC for JOSE

### Daily Tracking News & Resources (2026-10-18)
[1] Linux Kernel Mailing List Archives. (2026). *ML-DSA Integration Efforts*. Retrieved from https://lkml.org/

### Daily Tracking News & Resources (2026-10-19)
- [NIST PQC Standardization](https://csrc.nist.gov/projects/post-quantum-cryptography)\n- [liboqs: Open Quantum Safe](https://openquantumsafe.org/)

### Daily Tracking News & Resources (2026-10-23)
N/A

### Daily Tracking News & Resources (2026-10-25)
- [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

### Daily Tracking News & Resources (2026-10-26)
- [NIST FIPS 205 (Draft): Stateless Hash-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/205/ipd)

### Daily Tracking News & Resources (2026-10-28)
*   [NIST Computer Security Resource Center: Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)\n*   [ETSI Quantum-Safe Cryptography (QSC)](https://www.etsi.org/technologies/quantum-safe-cryptography)\n*   [Open Quantum Safe Project](https://openquantumsafe.org/)

### Daily Tracking News & Resources (2026-10-30)
* [NIST Post-Quantum Cryptography Project](https://csrc.nist.gov/projects/post-quantum-cryptography)

### Daily Tracking News & Resources (2026-11-01)
N/A

### Daily Tracking News & Resources (2026-11-02)
- [draft-ietf-tls-pqc-kem](https://datatracker.ietf.org/doc/draft-ietf-tls-pqc-kem/)\n- [draft-ietf-ipsecme-pqc-ikev2](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-pqc-ikev2/)\n- [draft-ietf-dnsop-pqc-dnssec](https://datatracker.ietf.org/doc/draft-ietf-dnsop-pqc-dnssec/)

### Daily Tracking News & Resources (2026-11-05)
*   [IACR ePrint Archive](https://eprint.iacr.org/)
*   [NIST Computer Security Resource Center](https://csrc.nist.gov/projects/post-quantum-cryptography)

### Daily Tracking News & Resources (2026-11-12)
- No references for today.

### Daily Tracking News & Resources (2026-11-13)
[1] NIST. Post-Quantum Cryptography. https://csrc.nist.gov/projects/post-quantum-cryptography

### Daily Tracking News & Resources (2026-11-15)
[HACL* Project](https://hacspec.github.io/)

### Daily Tracking News & Resources (2026-11-16)
* [IAB Workshop Report: Post-Quantum Authentication — Lessons from Prague (IETF Blog)](https://ietf.org/blog/iab-pq-workshop-impressions)
* [IETF Draft: Use of Composite ML-DSA in TLS 1.3 (draft-ietf-tls-composite-mldsa)](https://datatracker.ietf.org/doc/html/draft-ietf-tls-composite-mldsa-00)
* [IETF Draft: Use of SLH-DSA in TLS 1.3 (draft-reddy-tls-slhdsa)](https://datatracker.ietf.org/doc/html/draft-reddy-tls-slhdsa-02)
* [IETF Draft: PQ/T Hybrid Authentication with Dual Certificates in TLS 1.3 (draft-yusef-tls-pqt-dual-certs)](https://ietf.org/archive/id/draft-yusef-tls-pqt-dual-certs-03.html)

### Daily Tracking News & Resources (2026-11-17)
* [ArXiv Preprint: Empirical Study of Post-Quantum Cryptography Adoption Status in SSH Infrastructure (Haque et al., Bitsight Technologies, Nov 2026)](https://arxiv.org/html/2611.09703v1)
* [OpenSSH Post-Quantum Cryptography Specifications & ML-KEM Integration](https://www.openssh.org/pq.html)
* [IAB Workshop Report: Post-Quantum Authentication — Lessons from Prague (IETF Blog, Nov 2026)](https://www.ietf.org/blog/iab-pq-workshop-impressions/)

### Daily Tracking News & Resources (2026-11-18)
- [Empirical Assessment of Post-Quantum Cryptography Adoption Status in TLS (Haque et al., Bitsight Technologies, arXiv:2611.09707v1, Nov 2026)](https://arxiv.org/html/2611.09707v1)
- [Post-Quantum TLS Finished the Easy Half (Communications of the ACM / ACM IMC 2026 Study by Wickramasinghe et al.)](https://cacm.acm.org/news/post-quantum-tls-finished-the-easy-half)
- [Post-Quantum Cryptography Beyond TLS: Remain Quantum Safe (Akamai Security Research)](https://akamai.com/blog/security/post-quantum-cryptography-beyond-tls)

### Daily Tracking News & Resources (2026-11-19)
- **arXiv Preprint (cs.CR / cs.NI):** [Enc53: DNSSEC-Anchored Stateless Tickets for Post-Quantum Authoritative DNS (Tran, Muid & Chung, 2026)](https://arxiv.org/abs/2609.14210)
- **IETF Draft (UTA Working Group):** [Post-Quantum Cryptography Recommendations for TLS-based Applications (draft-ietf-uta-pqc-app-03)](https://datatracker.ietf.org/doc/html/draft-ietf-uta-pqc-app-03)
- **IETF RFC 9539:** [Unilateral Opportunistic Deployment of Encrypted Recursive-to-Authoritative DNS](https://www.rfc-editor.org/rfc/rfc9539.html)

### Daily Tracking News & Resources (2026-11-20)
- [IETF / IAB Blog: Post-Quantum Authentication — Lessons from Prague (Yaroslav Rosomakho & Nick Sullivan, Nov 12, 2026)](https://ietf.org/blog/iab-pq-workshop-impressions)
- [RFC 9980: Post-Quantum Cryptography in OpenPGP (IETF Standards Track, Composite ML-KEM/ML-DSA & Standalone SLH-DSA)](https://datatracker.ietf.org/doc/html/rfc9980)
- [CACM / ACM IMC 2026: Post-Quantum TLS Finished the Easy Half (2 Billion Handshakes Telemetry, arXiv:2607.29005)](https://cacm.acm.org/news/post-quantum-tls-finished-the-easy-half)

### Daily Tracking News & Resources (2026-11-21)
- [Signal Official Blog: Signal Protocol and Post-Quantum Ratchets (SPQR & Triple Ratchet)](https://signal.org/blog/spqr/)
- [Signal Technical Specification: The ML-KEM Braid Protocol (Rolfe Schmidt, Rev 1)](https://signal.org/docs/specifications/mlkembraid/)
- [Eurocrypt 2025 / IACR ePrint 2025/078: Migrating Protocols to the Post-Quantum Setting: The Case of Signal's Double Ratchet](https://eprint.iacr.org/2025/078)
- [arXiv:2603.28728: Study of Post Quantum Status of Widely Used Protocols (TLS, IPsec, BGP, DNSSEC, SSH, QUIC, OIDC, OpenVPN, Signal)](https://arxiv.org/pdf/2603.28728)

### Daily Tracking News & Resources (2026-11-22)
- [IETF EMU Working Group: Post-Quantum Enhancements to TLS-Based EAP Methods (draft-ietf-emu-pqc-eap-tls-03, Oct 2026)](https://datatracker.ietf.org/doc/draft-ietf-emu-pqc-eap-tls/)
- [IETF RFC 9191: Handling Large Certificates and Long Certificate Chains in TLS-Based EAP Methods](https://www.rfc-editor.org/rfc/rfc9191)
- [IETF RFC 9190: EAP-TLS 1.3: Using the Extensible Authentication Protocol with TLS 1.3](https://www.rfc-editor.org/rfc/rfc9190)
- [IETF RFC 9930: Tunnel Extensible Authentication Protocol (TEAP) Version 1 (Feb 2026)](https://www.rfc-editor.org/rfc/rfc9930)

### Daily Tracking News & Resources (2026-11-23)
- [ACM HotNets '26 (ETH Zürich): Routing Security in the Post-Quantum Future (Nov 2026)](https://netsec.ethz.ch/publications/papers/2026_hotnets_routing.pdf)
- [arXiv:2603.06968: pqRPKI: A Practical RPKI Architecture for the Post-Quantum Era (2026)](https://arxiv.org/html/2603.06968)
- [IAB Post-Quantum Authentication Workshop (Cisco CX): Post-Quantum Authentication for BGPsec/RPKI, SRv6, and Agentic AI NetOps in Carrier Networks (Oct 2026)](https://www.ietf.org/slides/slides-pqws-s29-01.pdf)
- [IETF SIDROPS WG: Post-Quantum Signature Algorithm Profile and Migration Considerations for the RPKI (draft-yoshikawa-sidrops-pqc-rpki)](https://datatracker.ietf.org/doc/draft-yoshikawa-sidrops-pqc-rpki/)

### Daily Tracking News & Resources (2026-11-24)
- [IETF RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3 (Aug 2026)](https://datatracker.ietf.org/doc/html/rfc10024)
- [IETF Draft (draft-rosomakho-tls-ecdhe-mlkem512-01): Post-quantum hybrid ECDHE-MLKEM512 Key Agreement for TLSv1.3 (Nov 2026)](https://datatracker.ietf.org/doc/html/draft-rosomakho-tls-ecdhe-mlkem512-01)
- [Zscaler Architecture Series: Future-Proofing Enterprise Traffic — How to Govern and Inspect Post-Quantum TLS 1.3 (Nov 12, 2026)](https://www.zscaler.com/blogs/product-insights/future-proofing-enterprise-traffic-how-govern-and-inspect-post-quantum)
- [Red Hat Security: 2026 Update — The Road to Quantum-Safe Cryptography in Red Hat OpenShift & Service Mesh (Sep 2026)](https://www.redhat.com/en/blog/road-to-quantum-safe-cryptography-red-hat-openshift)
- [arXiv:2611.27735: Post-Quantum Migration in Brownfield 5G Core Networks: Verified Hybrid Key Establishment, Performance, and Rollback (Nov 2026)](https://arxiv.org/html/2611.27735)

### Daily Tracking News & Resources (2026-11-25)
- [IETF RFC 9980: Post-Quantum Cryptography in OpenPGP (June 2026)](https://www.rfc-editor.org/info/rfc9980)
- [IETF RFC 9936: Use of ML-KEM in the Cryptographic Message Syntax (CMS) (March 2026)](https://www.rfc-editor.org/info/rfc9936)
- [IETF RFC 10073: Composite ML-DSA for Use in X.509 Public Key Infrastructure and CMS (November 2026)](https://datatracker.ietf.org/doc/draft-ietf-lamps-pq-composite-sigs/)
- [IETF RFC 9882: Use of the ML-DSA Signature Algorithm in the Cryptographic Message Syntax (CMS)](https://www.rfc-editor.org/rfc/rfc9882)

### Daily Tracking News & Resources (2026-11-26)
- [IETF KITTEN WG Draft: Post-quantum Key Encapsulation with ML-KEM in Public Key Cryptography for Initial Authentication in Kerberos (PKINIT) (draft-bokovoy-kitten-pkinit-pqc-01)](https://datatracker.ietf.org/doc/draft-bokovoy-kitten-pkinit-pqc/)
- [RFC 9935: Internet X.509 Public Key Infrastructure - Algorithm Identifiers for ML-KEM](https://www.rfc-editor.org/rfc/rfc9935)
- [RFC 9882: Use of the ML-DSA Signature Algorithm in the Cryptographic Message Syntax (CMS)](https://www.rfc-editor.org/rfc/rfc9882)
- [Red Hat / Fedora COPR: Experimental Kerberos v5 (krb5) Post-Quantum PKINIT Packages](https://copr.fedorainfracloud.org/coprs/jrische/krb5-pqc/)

### Daily Tracking News & Resources (2026-11-27)
- [IETF PLANTS WG: Merkle Tree Certificates (draft-ietf-plants-merkle-tree-certs-08, Nov 2026)](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)
- [IETF PLANTS WG: Architecture and Guarantees for Merkle Tree Certificates (draft-sanketh-plants-mtc-architecture-00, Nov 2026)](https://datatracker.ietf.org/doc/html/draft-sanketh-plants-mtc-architecture-00)
- [Cloudflare Research: Building a Post-Quantum Certificate Authority with Merkle Tree Certificates (Sep 2026)](https://blog.cloudflare.com/pq-ca-with-mtcs/)
- [Let's Encrypt Engineering: A Post-Quantum Future for Let's Encrypt with Merkle Tree Certificates (2026)](https://letsencrypt.org/2026/06/03/pq-certs)

### Daily Tracking News & Resources (2026-11-28)
- [IETF Datatracker: ML-KEM and Hybrid Cipher Suites for Messaging Layer Security (draft-ietf-mls-pq-ciphersuites-08)](https://datatracker.ietf.org/doc/draft-ietf-mls-pq-ciphersuites/08/)
- [IETF Internet-Draft: A Hybrid Post-Quantum KEM for the Messaging Layer Security (MLS) Protocol (draft-adyta-mls-pq-00)](https://www.ietf.org/archive/id/draft-adyta-mls-pq-00.html)
- [IACR ePrint 2026/034: Amortized Post-Quantum (APQ) Combiners for Messaging Layer Security (MLS) in OpenMLS](https://eprint.iacr.org/2026/034.pdf)
- [QuantaKrypto Analysis: IETF Advances Post-Quantum MLS Cipher Suites to Last Call (November 2026)](https://quantakrypto.com/news/2026-11-20/ietf-post-quantum-mls-cipher-suites)

### Daily Tracking News & Resources (2026-11-29)
- [IETF draft-vitap-ml-dsa-webauthn-05: ML-DSA for Web Authentication (WebAuthn / CTAP2)](https://datatracker.ietf.org/doc/html/draft-vitap-ml-dsa-webauthn-05)
- [IETF JOSE WG draft-ietf-jose-pq-composite-sigs-06: PQ/T Hybrid Composite Signatures for JOSE and COSE](https://datatracker.ietf.org/doc/html/draft-ietf-jose-pq-composite-sigs-06)
- [IETF COSE WG draft-mott-cose-sqisign-09: COSE and JOSE Registrations for SQIsign](https://datatracker.ietf.org/doc/html/draft-mott-cose-sqisign-09)

### Daily Tracking News & Resources (2026-11-30)
- [IETF LAKE WG: draft-ietf-lake-pqsuites-02 — Quantum-Resistant Cipher Suites for LAKE (Nov 2026)](https://datatracker.ietf.org/doc/draft-ietf-lake-pqsuites/)
- [IETF LAKE WG: draft-ietf-lake-authkem-edhoc-01 — KEM-based Authentication for EDHOC / LAKE Method 5 (Sep/Nov 2026)](https://datatracker.ietf.org/doc/html/draft-ietf-lake-authkem-edhoc-01)
- [IETF 127 LAKE WG Presentation: Quantum-Resistant Cipher Suites for LAKE & DTLS 1.3 vs. LAKE Benchmarks (Nov 2026)](https://datatracker.ietf.org/meeting/127/materials/slides-127-lake-05-draft-ietf-lake-pqsuites-00)
- [RFC 9528: Ephemeral Diffie-Hellman Over COSE (EDHOC) & RFC 9935: X.509 ML-KEM Algorithm Identifiers](https://www.rfc-editor.org/rfc/rfc9528)

### Daily Tracking News & Resources (2026-12-01)
- [IETF RFC 9935: Internet X.509 Public Key Infrastructure - Algorithm Identifiers for ML-KEM (March 2026)](https://www.rfc-editor.org/info/rfc9935)
- [IETF LAMPS WG draft-liu-lamps-cmp-pqc-algorithms-00: Post-Quantum Algorithm Profiles for the Certificate Management Protocol (CMP)](https://datatracker.ietf.org/doc/draft-liu-lamps-cmp-pqc-algorithms/)
- [IETF RFC 9810: Internet X.509 Public Key Infrastructure -- Certificate Management Protocol (CMPv3)](https://www.rfc-editor.org/info/rfc9810)
- [IETF RFC 9936: Use of ML-KEM in the Cryptographic Message Syntax (CMS)](https://www.rfc-editor.org/info/rfc9936)

### Daily Tracking News & Resources (2026-12-02)
- **IETF HPKE Working Group (`draft-ietf-hpke-pq-05`):** [Post-Quantum and Post-Quantum/Traditional Hybrid Algorithms for HPKE](https://datatracker.ietf.org/doc/html/draft-ietf-hpke-pq-05)
- **IETF Individual Draft (`draft-reddy-hpke-hqc-01`):** [Hamming Quasi-Cyclic (HQC) Key Encapsulation Mechanisms for Hybrid Public Key Encryption (HPKE)](https://datatracker.ietf.org/doc/html/draft-reddy-hpke-hqc-01)
- **IRTF CFRG (`draft-irtf-cfrg-concrete-hybrid-kems-04`):** [Concrete Hybrid PQ/T Key Encapsulation Mechanisms (MLKEM768-P256, MLKEM768-X25519 / X-Wing, MLKEM1024-P384)](https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-concrete-hybrid-kems-04)
- **IETF COSE Working Group (`draft-ietf-cose-hpke-pq-pqt-00`):** [COSE HPKE PQ & PQ/T Algorithm Registrations](https://datatracker.ietf.org/doc/html/draft-ietf-cose-hpke-pq-pqt-00)

### Daily Tracking News & Resources (2026-12-03)
- [IETF SSHM WG draft-ietf-sshm-composite-sigs-01: Post-Quantum Composite Signatures in SSH (Damien Miller, OpenSSH, Nov 2026)](https://www.ietf.org/ietf-ftp/internet-drafts/draft-ietf-sshm-composite-sigs-01.html)
- [IETF Draft draft-sfluhrer-ssh-mldsa-08: SSH Support of ML-DSA (Fluhrer et al., Aug 2026)](https://datatracker.ietf.org/doc/html/draft-sfluhrer-ssh-mldsa)
- [IETF Draft draft-becker-cnsa2-ssh-profile-07: Commercial National Security Algorithm (CNSA) Suite 2.0 Profile for SSH (Oct 2026)](https://datatracker.ietf.org/doc/html/draft-becker-cnsa2-ssh-profile)
- [RFC 10042: Post-Quantum/Traditional Hybrid Key Exchange with ML-KEM for Use in SSH (Aug 2026)](https://datatracker.ietf.org/doc/rfc10042/)

### Daily Tracking News & Resources (2026-12-04)
- [NSA Cybersecurity Advisory: Immediate Actions to Push Toward Post-Quantum (Dec 2026)](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
- [Cloudflare Blog: Post-quantum cryptography is still safe & Project Quantum Leap (Dec 2026)](https://blog.cloudflare.com/project-quantum-leap/)
- [UK NCSC Statement on Recent Post-Quantum Cryptography Research (Dec 2026)](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research)
- [CyberScoop: NSA urges faster move to quantum-resistant encryption (Dec 2026)](https://cyberscoop.com/nsa-post-quantum-cryptography-advisory/)
- [ISOC Pulse: Post-Quantum TLS Is Reaching the Web, but Adoption Is More Concentrated Than It Looks (Nov 2026)](https://pulse.internetsociety.org/en/blog/2026/11/post-quantum-tls-is-reaching-the-web-but-adoption-is-more-concentrated-than-it-looks)
- [Teleport Blog: Update on Post-Quantum Cryptography Support in Teleport (Dec 2026)](https://goteleport.com/blog/post-quantum-cryptography-support/)

### Daily Tracking News & Resources (2026-12-05)
- [SecSIG Research Library: Post-quantum key exchange on the wire: TLS, SSH, IPsec and what breaks (Dec 4, 2026)](https://secsig.org/research-library/infrastructure-security/post-quantum-on-the-wire/)
- [NSA Cybersecurity Advisory PP-26-4956: Immediate Actions to Push Toward Post-Quantum (Dec 2026)](https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf)
- [IETF RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024)
- [IETF RFC 10042: Post-Quantum/Traditional Hybrid Key Exchange with ML-KEM for Use in SSH](https://www.rfc-editor.org/rfc/rfc10042)
- [Libreswan Security Advisory CVE-2026-115846: Hybrid key exchange fallback to classic exchange (Nov 16, 2026)](https://libreswan.org/security/CVE-2026-115846/CVE-2026-115846.txt)
- [MDPI Computers (Dec 2026): Post-Quantum Migration Overhead Across TLS 1.3, IPsec/IKEv2, WireGuard and Ledger Signatures](https://www.mdpi.com/2073-431x/15/12/892)

### Daily Tracking News & Resources (2026-12-06)
- [MDPI Computers (Dec 2026, Vol. 15, Issue 12, 892): Post-Quantum Migration Overhead Across TLS 1.3, IPsec/IKEv2, WireGuard and Ledger Signatures](https://mdpi.com/2073-431X/15/12/892)
- [IETF RFC 9881: Internet X.509 Public Key Infrastructure — Algorithm Identifiers for ML-DSA](https://www.rfc-editor.org/info/rfc9881/)
- [IETF RFC 9909: Internet X.509 Public Key Infrastructure — Algorithm Identifiers for SLH-DSA](https://www.rfc-editor.org/rfc/rfc9909.html)
- [NHI Mgmt Group: ML-DSA and SLH-DSA Post-Quantum Signatures Guide — Parameter Sets, Certificates and Migration Order](https://nhimg.org/pq-signatures-ml-dsa-slh-dsa-guide)
- [Zyberum Security (Dec 4, 2026): Post-Quantum Cryptography Migration Technical Guide](https://zyberum.com/insights/post-quantum-cryptography-migration-guide)

### Daily Tracking News & Resources (2026-12-07)
* [IETF ACME WG: Post-Quantum Algorithm Agility for ACME (draft-ar-acme-pqc-tlsjws-02)](https://datatracker.ietf.org/doc/html/draft-ar-acme-pqc-tlsjws-02) (December 3, 2026)
* [RFC 9964: ML-DSA for JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE)](https://www.rfc-editor.org/rfc/rfc9964.html) (May 2026)
* [RFC 9883: An Attribute for Statement of Possession of a Private Key (PKCS#10 / CRMF ML-KEM Enrollment)](https://www.rfc-editor.org/rfc/rfc9883.html) (October 2025)
* [RFC 9935: Internet X.509 Public Key Infrastructure - Algorithm Identifiers for ML-KEM](https://www.rfc-editor.org/rfc/rfc9935.html) (March 2026)

### NIST PQC Project Links
*   [NIST Post-Quantum Cryptography Standardization Project](https://csrc.nist.gov/projects/post-quantum-cryptography)
*   [PQC Standards Portal](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization)

---

*Note: This repository is autonomously maintained and updated with daily PQC monitoring insights to foster continuous professional development in advanced cryptography.*
