# Roadmap

This roadmap describes public product direction and may change based on customer feedback, security requirements, and commercial priorities.

## CLI

Run Mephit workflows from a terminal.

Example direction:

```text
mephit scan acme.com
mephit cve CVE-2024-3094
mephit triage 1.1.1.1
```

## IDE plugins

Bring security commands into development and reverse-engineering environments.

Target surfaces:

- **VS Code**
- **JetBrains IDEs**
- **Inline command palette**
- **Selection-aware analysis**

## Autonomous agents

Longer-running workflows that can recon a target, pivot through findings, and return when action or approval is required.

Principles:

- **Human approval for execution**
- **Scoped project context**
- **Auditable steps**
- **Bounded runtime and cost controls**

## Continuous monitors

Project assets can become monitored assets.

Planned monitor categories:

- **CVE watch** — notify when project stack tags match relevant advisories.
- **Leak watch** — watch domains, brands, and identifiers for exposure.
- **Certificate transparency** — detect new certificates and suspicious lookalikes.
- **Surface drift** — detect new hosts, ports, services, and technology changes.

## Enterprise expansion

- **More internal adapters**
- **Audit export improvements**
- **Private deployment automation**
- **Local LLM hardening**
- **Additional compliance packs**
