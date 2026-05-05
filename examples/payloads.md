# Example: Payload Generation

## Goal

Generate payload options for an authorized lab, CTF, or scoped engagement.

## Prompt

```text
/payload reverse_shell lhost=1.2.3.5 lport=4444
```

## Expected output shape

Mephit should return:

- **Payload variants** — practical options for the described environment.
- **Listener guidance** — what to prepare on the operator side.
- **Assumptions** — OS, shell, architecture, or runtime assumptions.
- **Tradeoffs** — reliability, noise, dependencies, and constraints.
- **Next steps** — validation or adaptation suggestions.

## Follow-up prompts

```text
make this work for busybox sh

show a powershell variant

turn this into a msfvenom command
```

## Scope reminder

Use offensive payload workflows only in authorized environments, labs, CTFs, or engagements where you have explicit permission.
