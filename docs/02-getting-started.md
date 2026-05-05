# Getting Started

This page describes the public product workflow. It does not include source code, local development instructions, deployment configuration, provider credentials, or private implementation details.

## 1. Create an account

Create an account through the hosted Mephit product. New users can start with available credits and upgrade when their usage grows.

## 2. Start a chat

Open the chat console and send a security question or slash command.

```text
/scan acme.com
/cve CVE-2024-3094
/sigma LSASS access via WinAPI
```

Mephit streams the answer as concise prose, findings, code blocks, command cards, or diagrams depending on the task.

## 3. Create a project

For real engagements, create a project so context follows every conversation.

Add:

- **Assets** — domains, IPs, applications, services, servers.
- **Tech-stack tags** — technologies and versions that affect CVE matching and reasoning.
- **Goals** — what success looks like.
- **Notes** — markdown working notes and engagement journal.

## 4. Use slash commands

Slash commands make intent explicit.

```text
/checkleak admin@acme.com
/threat 1.2.3.4
/payload reverse_shell lhost=1.2.3.5 lport=4444
/report SQL injection in /api/login
```

Multiple commands can be combined when they share a target.

```text
/scan /checkleak acme.com
```

## 5. Register a server when needed

If your workflow requires command execution on infrastructure you control, register an SSH target in the product dashboard.

Then mention it from chat:

```text
/run @kali-docker whoami
```

Mephit proposes the command and waits for approval before execution.

## 6. Run a workflow

Flows bundle common multi-step jobs.

```text
/flow-kickoff acme.com
/flow-perimeter acme.com
/flow-ioc 1.1.1.1
```

## 7. Convert work into output

Use Mephit to produce practical deliverables:

- **Finding drafts**
- **CVSS scoring**
- **Sigma/KQL/SPL detections**
- **Threat models**
- **Mindmaps and diagrams**
- **Remediation summaries**
- **Executive-ready notes**
