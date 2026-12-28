# Security Policy — Papliba Workbench

Papliba takes the security of **Papliba Workbench** (both **Standard** and **Enterprise** editions) seriously. Because Papliba Workbench runs inside your own developer workstation or self-hosted infrastructure — with zero telemetry and zero outbound calls to Papliba — we rely on transparent security engineering, hardened container builds, minimal runtime dependencies, and responsible vulnerability disclosure.

---

## Reporting a Vulnerability

**Please do not open public GitHub issues, pull requests, or discussions for undisclosed security vulnerabilities.**

Report suspected vulnerabilities privately via email:

- **Security Contact:** [`security@papliba.com`](mailto:security@papliba.com)
- **RFC 9116 `security.txt`:** [`https://papliba.com/.well-known/security.txt`](https://papliba.com/.well-known/security.txt)
- **Privacy & Security Notice:** [`https://papliba.com/privacy/#security`](https://papliba.com/privacy/#security)
- **Preferred Languages:** English (`en`), Finnish (`fi`)

### What to Include in Your Report

To help us triage and remediate quickly, please include:

1. **Affected edition & version:** Standard unified Web App (`npx papliba-workbench` / Docker), Enterprise Web App & Control Plane (Docker Compose / Kubernetes Helm), or `papliba.com`, plus release version (e.g., `0.6.0`) and container image digest if applicable.
2. **Deployment mode:** Local workstation (`127.0.0.1`), self-hosted Standard, or self-hosted Enterprise (Docker Compose / Kubernetes Helm / Cloud).
3. **Component & vulnerability class:** e.g., OIDC/PKCE, SCIM 2.0, RBAC/Approval Gate, AES-256-GCM secret handling, SSRF/network guard, Web UI CSP/CSRF, or dependency CVE.
4. **Reproduction steps / proof of concept:** Minimal steps, HTTP requests, or sanitized configuration required to reproduce the issue safely.
5. **Impact & active exploitation status:** Your assessment of potential impact and whether you have evidence that the vulnerability is being actively exploited in the wild.

---

## Supported Versions

Papliba provides security updates and vulnerability backports for the **two (2) latest minor release lines** of Papliba Workbench (both Standard and Enterprise):

| Version Line | Security Support Status | Notes |
| --- | --- | --- |
| **Latest minor (`0.6.x`)** | Supported (Active) | Receives all feature releases and security fixes |
| **Previous minor (`0.5.x`)** | Supported (Security fixes only) | Receives Critical and High security backports |
| **Earlier releases (`< 0.5.0`)** | Unsupported (End of Life) | Upgrade to a supported minor release |

Enterprise customers are notified directly via email whenever a security release is published for a supported version line.

---

## Response & Remediation Timelines

We operate from Helsinki, Finland (`EET`/`EEST`) and commit to the following response and remediation targets:

| Milestone | Critical / Actively Exploited | High | Medium | Low |
| --- | --- | --- | --- | --- |
| **Initial Acknowledgment** | Within **24 hours** (1 working day) | Within **1 working day** | Within **1 working day** | Within **2 working days** |
| **Triage & CVSS Assessment** | Within **24 hours** | Within **3 working days** | Within **5 working days** | Within **10 working days** |
| **Target Patch / Mitigation** | **72 hours – 7 days** | **14 days** | **30 days** | Next scheduled monthly release |

Status updates are shared with the reporter throughout investigation and coordinated disclosure.

---

## EU Cyber Resilience Act (CRA) Commitment

Papliba complies with the **EU Cyber Resilience Act — Regulation (EU) 2024/2847** across both **Standard (Free)** and **Enterprise** editions placed on the European Union market.

Upon becoming aware of any **actively exploited vulnerability** in Papliba Workbench or any **severe security incident** impacting the security of the software or its release pipeline, Papliba commits to mandatory statutory reporting to **NCSC-FI (Finnish Transport and Communications Agency — Traficom)** as coordinator CSIRT and via the **ENISA Single Reporting Platform (SRP)**:

| Deadline | Statutory Filing (Regulation (EU) 2024/2847, Art. 14) | What Papliba Provides |
| --- | --- | --- |
| **Within 24 hours** | **Early Warning** | Notification of suspected active exploitation or severe security incident, affected versions, and known EU Member States affected. |
| **Within 72 hours** | **Vulnerability / Incident Notification** | Detailed technical summary, initial severity and impact assessment, indicators of compromise (if known), and immediate customer mitigation guidance. |
| **Within 14 days** *(or 1 month for severe incidents)* | **Final Report** | Root-cause analysis, verified patch release details (container digests, npm release, `SHA256SUMS.txt`), and preventive engineering controls. |

In parallel with statutory reporting, Papliba notifies affected Enterprise customers directly with actionable mitigation instructions and publishes a coordinated public security advisory once a fix or mitigation is available.

---

## Release Integrity & Architecture Baseline

- **Minimal production runtime dependencies:** Only **2 runtime dependencies (`yaml`, `zod`)** in the Standard npm package and **4 (`jose`, `pg`, `yaml`, `zod`)** in Enterprise — zero telemetry, analytics, or SaaS SDKs.
- **Hardened non-root containers:** Multi-stage, multi-arch (`linux/amd64`, `linux/arm64`) `node:22-alpine` images running as unprivileged non-root users with read-only root filesystem support.
- **Checksums & verification:** Official releases publish `SHA256SUMS.txt` checksum manifests on [papliba.com/releases/](https://papliba.com/releases/).

---

## Safe Harbor for Good-Faith Security Research

Papliba supports good-faith security research conducted in accordance with this policy. We will not initiate legal action against researchers who:

- Report vulnerabilities promptly and privately to [`security@papliba.com`](mailto:security@papliba.com).
- Test only against their own local or self-hosted Papliba Workbench instances — never against third-party customer deployments or unrelated Papliba infrastructure.
- Avoid data destruction, service disruption (DoS/DDoS), social engineering, or accessing data that does not belong to them.
- Allow reasonable time for remediation and coordinated disclosure before publishing exploit details.
