# Example: Remote Execution

## Goal

Use Mephit to propose and run commands on infrastructure you control, with human approval.

## Setup concept

Register an SSH target in the product dashboard, then reference it by name from chat.

```text
@kali-docker
```

## Direct command prompt

```text
/run @kali-docker df -h
```

## Goal-oriented prompt

```text
@kali-docker check disk usage and identify the largest log directories
```

## Expected output shape

Mephit should provide:

- **Command proposal** — the command it intends to run.
- **Reasoning** — why the command matches the goal.
- **Approval step** — user approval before execution.
- **Execution output** — bounded output streamed back to chat.
- **Follow-up recommendation** — next diagnostic or action.

## Good practices

- **Use project-specific names** for engagement hosts.
- **Review commands before approval.**
- **Prefer read-only discovery commands first.**
- **Keep sensitive customer material out of shared demo hosts.**
