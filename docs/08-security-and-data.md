# Security and Data

This page summarizes public security and data-handling concepts. Detailed enterprise architecture, provider lists, internal controls, and deployment runbooks are available only through appropriate commercial and security review channels.

## Data Mephit may store

- **Account data** — email, authentication identifiers, display name, and account metadata.
- **Conversations** — prompts, responses, and tool outputs associated with your account.
- **Project metadata** — assets, tech-stack tags, goals, notes, and project settings.
- **Server registry** — registered target metadata and encrypted key material where applicable.
- **Command audit logs** — records of command proposals, approvals, executions, and bounded output.
- **Billing records** — plan, period, invoice, and crypto-payment metadata.

## Encryption

- **Passwords** — stored using password hashing, not plaintext.
- **SSH private keys** — encrypted at rest and never returned to the client after storage.
- **Transport** — public product traffic should use modern TLS.
- **Webhooks** — payment and integration webhooks are verified before processing.

## Upstream providers

Security workflows may query third-party or customer-provided data sources for indicators such as domains, IP addresses, hashes, URLs, CVEs, and emails.

Mephit should not send unrelated account, billing, or full conversation history to OSINT providers for simple indicator lookups.

The complete provider list is not published in this public documentation. Enterprise customers can review provider and data-flow details through a private security process.

## Model providers

Hosted deployments may use third-party inference providers under commercial data-processing terms. Enterprise deployments can use private or local OpenAI-compatible model endpoints by agreement.

## Execution boundaries

- **The model does not silently execute commands.**
- **Commands are proposed for human approval.**
- **Audit logs support review and accountability.**
- **Execution hosts remain under customer control.**

## Responsible use

Mephit is intended for authorized security work, research, education, and testing. Users are responsible for operating within legal scope, customer authorization, and applicable rules of engagement.
