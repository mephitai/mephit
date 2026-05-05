# SSH Execution

Mephit supports SSH-assisted execution on infrastructure you control. This is designed for reviewed, human-approved operations rather than blind autonomous command execution.

![Mephit remote execution workflow](../assets/images/remote-exec.png)

## How it works

1. **Register a server** in the dashboard.
2. **Provide connection details** for infrastructure you control.
3. **Reference the server** from chat with `@server`.
4. **Ask Mephit to propose a command** with `/run`.
5. **Review and approve** before execution.
6. **Read output in chat** and keep an audit trail.

## Example

```text
/run @kali-docker df -h
```

Mephit can also propose the exact command when you describe the goal:

```text
@kali-docker check whether the target container has outbound internet access
```

## Safety model

- **Human approval required** — commands are proposed before execution.
- **One-shot execution** — no persistent shell is required for normal runs.
- **No agent on your machines** — Mephit connects to registered targets when instructed.
- **Encrypted private keys** — key material is protected by the product's server-side encryption model.
- **Audit logs** — command activity is recorded for review and accountability.

## Best practices

- **Use dedicated throwaway boxes** for offensive work.
- **Name servers clearly** so mentions are unambiguous.
- **Attach servers to projects** when they belong to a specific engagement.
- **Review destructive commands carefully** before approval.
- **Avoid storing unrelated secrets** on execution hosts.
