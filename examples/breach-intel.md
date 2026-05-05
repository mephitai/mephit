# Example: Breach Intelligence

## Goal

Check whether a domain or identity appears in breach, paste, or leak intelligence.

## Prompts

```text
/checkleak admin@acme.com
/checkleak acme.com
/flow-leaks acme.com
```

## Expected output shape

Mephit should return:

- **Exposure summary** — whether relevant hits exist.
- **Affected identifiers** — emails, domains, usernames, or brands.
- **Source context** — high-level source category without exposing unsafe raw material.
- **Timestamp context** — when the exposure appears to have occurred, if available.
- **Redaction** — sensitive excerpts should be minimized or redacted where appropriate.
- **Recommended action** — password reset, token rotation, monitoring, takedown, or escalation.

## Good follow-up prompts

```text
summarize this as an executive note

what should we rotate first?

create a customer-safe remediation checklist
```
