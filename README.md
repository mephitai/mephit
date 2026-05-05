# Mephit

> The cybersecurity platform that does the work.

Mephit is a commercial cybersecurity workspace for researchers, pentesters, red teams, blue teams, CTF operators, and security organizations that need live OSINT, scoped projects, SSH-assisted execution, and router-driven specialist skills in one operating console.

> [!IMPORTANT]
> This repository contains public product documentation, usage examples, references, and publishable brand assets only. It does not contain Mephit source code, server code, provider adapters, infrastructure code, model/router implementation, or private deployment materials.

![Mephit hero banner](assets/images/hero.png)

## Why Mephit exists

Security work is fragmented across terminals, OSINT portals, notes, ticket systems, shell history, chat transcripts, spreadsheets, and reports. Mephit brings the work into one project-scoped console:

- **Recon** — map domains, IPs, ports, services, subdomains, certificates, and technology fingerprints.
- **Threat intelligence** — triage hashes, IPs, URLs, domains, CVEs, and brand exposure against live data sources.
- **Offensive workflows** — generate payloads, reason about CTF/web exploitation, post-exploit paths, reverse engineering, and privilege escalation.
- **Defensive workflows** — draft Sigma, KQL, and SPL detections; create hunt queries; map incidents to practical next steps.
- **Projects** — keep assets, stack tags, goals, notes, and scoped conversations together per engagement.
- **Remote execution** — register your own SSH targets and let Mephit propose commands for human approval.
- **Flows** — launch curated multi-step workflows for perimeter audits, leak audits, typo-squat checks, vulnerability sweeps, and IOC triage.

## What makes it different

- **Router-driven specialists** — Mephit activates the right skill set for each turn instead of treating every question as generic chat.
- **Live lookups** — security data is queried at request time rather than guessed from stale model memory.
- **Project context** — every engagement can carry its own assets, notes, stack tags, and goals into chat.
- **Human-in-the-loop execution** — the model proposes commands; you approve before anything runs on your infrastructure.
- **Commercial deployment paths** — hosted SaaS, single-tenant cloud, self-hosted, local LLM, and air-gapped deployments are available by agreement.

## Quick examples

```text
/scan acme.com
/checkleak admin@acme.com
/cve CVE-2024-3094
/threat 1.1.1.1
/sigma LSASS access via WinAPI
/report reflected XSS in /search?q=
/run @kali-docker df -h
/flow-kickoff acme.com
```

## Product map

| Area        | What it does                                                                                               |
| ----------- | ---------------------------------------------------------------------------------------------------------- |
| Chat        | Streaming security console with slash commands, attachments, history, and structured findings.             |
| Projects    | Engagement workspaces with assets, tech-stack tags, goals, notes, and scoped chats.                        |
| Skills      | Specialist capabilities for recon, threat intel, crypto, offense, defense, reporting, and threat modeling. |
| SSH servers | Bring your own boxes; approve commands before execution; keep audit logs.                                  |
| Flows       | Opinionated multi-step workflows for common security jobs.                                                 |
| Enterprise  | Self-hosting, local LLM endpoints, internal intel adapters, SSO, RBAC, and air-gapped options.             |

## Documentation

- [Overview](docs/01-overview.md)
- [Getting started](docs/02-getting-started.md)
- [Use cases](docs/03-use-cases.md)
- [Features](docs/04-features.md)
- [Slash commands](docs/05-slash-commands.md)
- [Projects](docs/06-projects.md)
- [SSH execution](docs/07-ssh-execution.md)
- [Security and data](docs/08-security-and-data.md)
- [Enterprise](docs/09-enterprise.md)
- [Pricing](docs/10-pricing.md)
- [FAQ](docs/11-faq.md)
- [Roadmap](docs/12-roadmap.md)

## Examples

- [Recon workflow](examples/recon.md)
- [Breach intelligence](examples/breach-intel.md)
- [CVE triage](examples/cve-triage.md)
- [Payload generation](examples/payloads.md)
- [Detection engineering](examples/detection-engineering.md)
- [Project workflow](examples/project-workflow.md)
- [Remote execution](examples/remote-execution.md)
- [Reporting](examples/reporting.md)

## Access

Mephit is commercial proprietary software. Hosted access, enterprise trials, single-tenant deployments, and self-hosted architecture packs are available by commercial agreement.

For product, sales, or enterprise deployment inquiries, contact the Mephit team through [mephit.ai](https://mephit.ai).

## Proprietary notice

No license is granted to copy, modify, redistribute, reverse engineer, reimplement, or reproduce the Mephit product, brand, design system, private workflows, source code, provider integrations, or deployment architecture except as explicitly authorized in writing.
