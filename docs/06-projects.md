# Projects

Projects are per-engagement workspaces. They keep scope, assets, stack context, goals, notes, and conversations together so you do not re-paste the same context into every chat.

![Mephit project context](../assets/images/project-context.png)

## Why projects matter

One-off chats are useful for one-off questions. Real security work is usually larger:

- **Pentest engagements**
- **Incident response investigations**
- **Long-running research**
- **CTF machines and competitions**
- **Enterprise exposure management**

Projects make Mephit aware of the target context when you ask follow-up questions.

## Project anatomy

### Assets

Assets are the things in scope:

- **Servers**
- **Domains**
- **IP addresses**
- **Applications**
- **Services**

### Tech-stack tags

Tags describe the moving parts:

```text
nginx 1.25
postgres 16
k8s 1.30
php 8.2
laravel 11
```

They help with CVE matching, technique selection, and more precise recommendations.

### Goals

Goals define what success means:

```text
External web application pentest with focus on auth, exposed admin panels, and data access paths.
```

### Notes

Notes are a markdown engagement journal. Use them for findings, credentials, paths tried, assumptions, evidence, and report fragments.

### Scoped chats

Chats started inside a project inherit the project context and remain grouped under that engagement.

## Example project

```text
Project: Acme external assessment

Assets:
- acme.com
- api.acme.com
- 1.2.3.4
- customer portal

Stack tags:
- nginx 1.25
- postgres 16
- k8s 1.30

Goals:
- Identify externally reachable high-impact risks.
- Produce validated findings and remediation guidance.

Useful first command:
/flow-kickoff acme.com
```
