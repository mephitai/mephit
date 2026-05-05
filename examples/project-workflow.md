# Example: Project Workflow

## Goal

Run a scoped external assessment with persistent context.

## 1. Create the project

```text
Project: Acme external assessment
```

## 2. Add assets

```text
acme.com
api.acme.com
1.2.3.4
customer portal
```

## 3. Add stack tags

```text
nginx 1.25
postgres 16
k8s 1.30
laravel 11
```

## 4. Add goals

```text
Identify externally reachable high-impact risks and produce validated remediation guidance.
```

## 5. Start with a kickoff flow

```text
/flow-kickoff acme.com
```

## 6. Continue with focused prompts

```text
what is the highest-impact thing left untested?

draft a finding for the exposed staging panel I added to notes

given the stack tags, which recent CVEs matter most?
```

## Expected value

The project acts as memory for the engagement. You can return later and continue from the same scope, notes, assets, and prior conversations.
