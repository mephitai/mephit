# Example: Recon Workflow

## Goal

Map the public exposure of a target domain and identify the most useful next pivots.

## Prompt

```text
/scan acme.com
```

## Expected output shape

Mephit should return:

- **Target summary** — what was scanned and what was discovered.
- **Hosts and subdomains** — notable names and likely roles.
- **Open services** — ports, protocols, and exposed software where known.
- **Technology fingerprints** — frameworks, servers, CDNs, or infrastructure hints.
- **Certificate observations** — relevant certificate names and issuance clues.
- **Risk notes** — exposed admin surfaces, unusual ports, stale services, or likely misconfigurations.
- **Next actions** — commands or flows to continue the assessment.

## Follow-up prompts

```text
which hosts look most interesting for manual testing?

create a short engagement note from this recon

/flow-vulns acme.com
```

## Project usage

For real work, run recon inside a project so discovered assets and notes can remain tied to the engagement.
