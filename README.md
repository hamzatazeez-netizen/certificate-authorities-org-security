# Certificate Authorities in Organizational Security

A structured reference guide on Public Key Infrastructure (PKI) and Certificate Authorities (CAs) — covering Microsoft Active Directory Certificate Services (AD CS), third-party public CAs, deployment models, lifecycle management, security best practices, and risk mitigation for enterprise environments.

Originally developed as course material for a cybersecurity program; restructured here as a portfolio reference for GRC and security practitioners.

**Author:** Paul Tunde Hamzat
**Topic area:** PKI · Authentication · Organizational Trust

---

## Why This Matters

Certificate Authorities are the trust foundation behind authentication, encryption, and Zero Trust architecture in modern organizations. Every VPN connection, Wi-Fi login, internal web app, and public-facing HTTPS site depends on a CA somewhere in the chain. Understanding how PKI is designed, deployed, and governed is core GRC and security-engineering knowledge — relevant to ISO/IEC 27001 (cryptographic controls), NIST SP 800-53 (SC-12, SC-17), and PCI-DSS/HIPAA compliance work.

## Contents

| # | Document | Summary |
|---|----------|---------|
| 1 | [Foundations](docs/01-foundations.md) | What a CA is, core functions, and why it matters to enterprise trust |
| 2 | [PKI Components](docs/02-pki-components.md) | Root CA, Issuing CA, RA, repository, CRL/OCSP |
| 3 | [Microsoft AD CS vs. Third-Party CAs](docs/03-microsoft-vs-thirdparty.md) | Internal vs. external trust models, when to use each |
| 4 | [Use Cases](docs/04-use-cases.md) | VPN, Wi-Fi (802.1X), device auth, internal/external web apps |
| 5 | [Security Best Practices](docs/05-best-practices.md) | Offline root, tiered PKI, crypto standards, least privilege, monitoring |
| 6 | [Benefits](docs/06-benefits.md) | Passwordless auth, Zero Trust enablement, compliance impact |
| 7 | [Risks & Challenges](docs/07-risks-and-challenges.md) | Root compromise, expiry outages, shadow PKI, and mitigations |
| 8 | [Certificate Lifecycle](docs/08-certificate-lifecycle.md) | Request → issuance → deployment → renewal → revocation → expiry |
| 9 | [Deployment Guides](docs/09-deployment-guides.md) | Step-by-step: AD CS deployment vs. public CA (ACME) deployment |
| 10 | [Hands-On Labs](docs/10-hands-on-labs.md) | Suggested lab exercises for practicing PKI concepts |
| 11 | [Strategic Recommendation](docs/11-strategic-recommendation.md) | The hybrid CA model and Zero Trust alignment |
| — | [References](docs/references.md) | NIST SPs, RFCs, Microsoft Learn, and industry sources |

## Quick Overview

```mermaid
flowchart TD
    A[Root CA<br/>offline, self-signed] --> B[Intermediate / Issuing CA]
    B --> C1[End-Entity Certificates<br/>Users, Devices, Servers]
    B --> D[Registration Authority<br/>identity validation]
    C1 --> E[Certificate Repository]
    C1 --> F[CRL / OCSP<br/>revocation checking]
```

A trust chain: each level signs the one below it, so a relying party only needs to trust the root to trust everything beneath it.

## Key Takeaway

Most enterprises run a **hybrid CA model**: Microsoft AD CS for internal trust (domain-joined devices, VPN, Wi-Fi, intranet) and public third-party CAs (DigiCert, Let's Encrypt, Sectigo, Entrust) for anything internet-facing that requires universal browser trust. See [Strategic Recommendation](docs/11-strategic-recommendation.md) for the full rationale.

## License

Content shared for educational and portfolio purposes. See [LICENSE](LICENSE).
