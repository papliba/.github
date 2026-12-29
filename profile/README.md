<p>
  <a href="https://papliba.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/papliba/.github/main/brand/wordmark-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/papliba/.github/main/brand/wordmark-light.png" />
      <img src="https://raw.githubusercontent.com/papliba/.github/main/brand/wordmark-light.png" height="36" alt="Papliba" />
    </picture>
  </a>
</p>

**Pure unified AI workflow Web App (local or self-hosted) & Enterprise governance — built in Helsinki, Finland.**

[![Website](https://img.shields.io/badge/Website-papliba.com-059669?style=flat-square)](https://papliba.com/)
[![Docs](https://img.shields.io/badge/Docs-papliba.com%2Fdocs-1F2937?style=flat-square)](https://papliba.com/docs/)
[![Releases](https://img.shields.io/badge/Workbench-v0.6.0-0F5A45?style=flat-square)](https://papliba.com/releases/)
[![Enterprise](https://img.shields.io/badge/Enterprise-Self--Hosted-111827?style=flat-square)](https://papliba.com/enterprise/)
[![Community](https://img.shields.io/badge/Community-Discussions-2563EB?style=flat-square)](https://github.com/orgs/papliba/discussions)
[![Discord](https://img.shields.io/badge/Discord-Papliba%20Workbench-5865F2?style=flat-square)](https://discord.gg/NQWrKtW8Ew)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Papliba-0A66C2?style=flat-square)](https://www.linkedin.com/company/papliba-workbench/)
[![X](https://img.shields.io/badge/X-%40paplibadev-111827?style=flat-square)](https://x.com/paplibadev)
[![Bluesky](https://img.shields.io/badge/Bluesky-%40papliba.com-0285FF?style=flat-square)](https://bsky.app/profile/papliba.com)
[![YouTube](https://img.shields.io/badge/YouTube-%40papliba-FF0000?style=flat-square)](https://www.youtube.com/@papliba)

---

## Flagship Product: [Papliba Workbench v0.6.0](https://papliba.com/)

**Papliba Workbench** is a **pure unified AI workflow Web App** that turns repo-defined `workbench.yaml` files into visual multi-stage DAGs, horizontal swimlanes, scheduled multi-repo automations, **Jira / ServiceNow / Confluence / Azure Resource Graph** filter actions, and a live 2-way **Visual | Split | Code** YAML editor — with minimal runtime dependencies (`yaml` & `zod` in Standard; `jose`, `pg`, `yaml`, `zod` in Enterprise) and zero telemetry or cloud lock-in.

- **One Unified Web App (Local or Self-Hosted):** Start locally on `http://127.0.0.1:4321` with `npx papliba-workbench --open` (Standard, Free) or deploy self-hosted behind TLS via CLI (`--host` / `--public-origin`), multi-arch **Docker**, **Docker Compose**, or **Kubernetes Helm**.
- **7 Direct Local AI CLIs + Multi-Cloud AI Runners:** Dispatch workflow stages locally through your installed AI CLIs — **Antigravity**, **OpenAI Codex**, **Claude Code**, **GitHub Copilot CLI**, **T3 Code / Sunny Code**, **Gemini CLI**, and **OpenCode** — using your existing sign-in with zero API keys, or execute governed multi-cloud AI targets (**Azure AI Foundry**, **AWS Bedrock**, **Google Cloud Vertex AI**, **Databricks**, **Snowflake Cortex**, **OCI Generative AI**, **Cloudflare Workers AI**, plus **hosted / remote HTTPS gateways**).
- **Standard Edition (Free):** Zero login and zero telemetry. Runs on `127.0.0.1:4321` with a 256-bit per-instance `X-Workbench-Token`, strict `Host`/`Origin`/CSP guards, local `0600` credentials / environment variables / Azure Key Vault secret stages, multi-repo workspace switcher, global Automations drawer, 1-click workflow presets, and **12 built-in themes + 140 offline editor color themes**.
- **Self-Hosted Enterprise Edition (`/` + `/admin`):** Deploy with PostgreSQL 16+ via Docker Compose or Kubernetes Helm. Adds **Microsoft Entra ID** & generic **OIDC PKCE** SSO, Hybrid App Roles & Security Groups, **Two-Layer 6-Role RBAC**, server-enforced approval gates with Separation of Duties & SHA-256 `workbench.yaml` pinning, **SCIM 2.0** instant deprovisioning, AES-256-GCM encrypted team secrets, multi-cloud proxy/egress/CIDR governance, immutable hash-chained audit logs, and offline Ed25519 licensing.

## Quick Links

| Resource | Link |
| --- | --- |
| Product & Downloads | [papliba.com](https://papliba.com/) |
| Documentation | [papliba.com/docs/](https://papliba.com/docs/) |
| Setup & Self-Hosting Guide | [papliba.com/workbench/](https://papliba.com/workbench/) |
| Releases & Checksums | [papliba.com/releases/](https://papliba.com/releases/) |
| Enterprise & 30-Day Pilots | [papliba.com/enterprise/](https://papliba.com/enterprise/) |
| Community Discussions & Q&A | [github.com/orgs/papliba/discussions](https://github.com/orgs/papliba/discussions) |
| Discord Community | [discord.gg/NQWrKtW8Ew](https://discord.gg/NQWrKtW8Ew) |
| LinkedIn | [linkedin.com/company/papliba-workbench](https://www.linkedin.com/company/papliba-workbench/) |
| X (Twitter) | [@paplibadev](https://x.com/paplibadev) |
| Bluesky | [@papliba.com](https://bsky.app/profile/papliba.com) |
| YouTube | [@papliba](https://www.youtube.com/@papliba) |
| Privacy & GDPR Notice | [papliba.com/privacy/](https://papliba.com/privacy/) |

## Public Repositories

- **[papliba/community](https://github.com/papliba/community)** — Community Discussions, Q&A, workflow presets, feature ideas, and release announcements.

## Security & Contact

- **Security disclosures:** Email [`security@papliba.com`](mailto:security@papliba.com) (see our [Security Policy](https://github.com/papliba/.github/blob/main/SECURITY.md) and [`security.txt`](https://papliba.com/.well-known/security.txt)).
- **Enterprise & general inquiries:** [`sunny@papliba.com`](mailto:sunny@papliba.com) · Helsinki, Finland.
