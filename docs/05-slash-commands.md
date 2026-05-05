# Slash Commands

Slash commands make intent explicit. They are public usage examples, not implementation details.

![Mephit slash command catalog](../assets/images/command-catalog.png)

## Recon and intelligence

| Command      | Purpose                                                                     | Example                     |
| ------------ | --------------------------------------------------------------------------- | --------------------------- |
| `/scan`      | Map a target: IPs, ports, services, subdomains, and technology fingerprint. | `/scan acme.com`            |
| `/checkleak` | Search breach and leak exposure for an email or domain.                     | `/checkleak admin@acme.com` |
| `/cve`       | Resolve a CVE ID with severity, advisories, and exploitability context.     | `/cve CVE-2024-3094`        |
| `/threat`    | Reputation lookup for an IP, hash, URL, or domain.                          | `/threat 1.2.3.4`           |
| `/brand`     | Extract public brand identity context from a website.                       | `/brand https://stripe.com` |

## Crypto

| Command   | Purpose                                     | Example                                    |
| --------- | ------------------------------------------- | ------------------------------------------ |
| `/decode` | Identify hashes or decode common encodings. | `/decode 5f4dcc3b5aa765d61d8327deb882cf99` |

## Offensive security

| Command    | Purpose                                                                        | Example                                              |
| ---------- | ------------------------------------------------------------------------------ | ---------------------------------------------------- |
| `/payload` | Generate reverse shells, bind shells, msfvenom variants, or web shells.        | `/payload reverse_shell lhost=1.2.3.5 lport=4444`    |
| `/ctf`     | Triage a CTF web challenge.                                                    | `/ctf http://1.2.3.6/login`                          |
| `/post`    | Reason about privilege escalation, lateral movement, persistence, or AD paths. | `/post i have a shell as www-data on debian`         |
| `/rev`     | Assist with static or dynamic reverse engineering.                             | `/rev pasted Ghidra decompilation here`              |
| `/run`     | Propose a command for a registered SSH server.                                 | `/run @kali-docker df -h`                            |

## Defensive security

| Command  | Purpose                                              | Example                                      |
| -------- | ---------------------------------------------------- | -------------------------------------------- |
| `/sigma` | Generate Sigma, KQL, or SPL detection logic.         | `/sigma LSASS access via WinAPI`             |
| `/hunt`  | Draft a hunt query for a TTP or suspicious behavior. | `/hunt unusual outbound DNS volume per host` |

## Reporting and modeling

| Command        | Purpose                                                                | Example                                                  |
| -------------- | ---------------------------------------------------------------------- | -------------------------------------------------------- |
| `/mindmap`     | Generate a Mermaid mindmap for a topic.                                | `/mindmap web app pentest checklist`                     |
| `/diagram`     | Render a Mermaid flowchart, sequence diagram, kill chain, or DFD.      | `/diagram OAuth2 PKCE flow`                              |
| `/cvss`        | Compute a CVSS v3.1 vector and score from a vulnerability description. | `/cvss SQL injection in /api/login`                      |
| `/report`      | Draft a vulnerability finding.                                         | `/report XSS reflected in search param`                  |
| `/threatmodel` | Produce STRIDE, PASTA, or attack-tree analysis.                        | `/threatmodel SaaS app with public API + mobile clients` |

## Flows

| Command           | Purpose                                              | Example                    |
| ----------------- | ---------------------------------------------------- | -------------------------- |
| `/flow-perimeter` | External attack surface audit.                       | `/flow-perimeter acme.com` |
| `/flow-leaks`     | Leak and breach exposure sweep.                      | `/flow-leaks acme.com`     |
| `/flow-squat`     | Lookalike-domain and phishing infrastructure review. | `/flow-squat acme.com`     |
| `/flow-vulns`     | Match recent CVEs against target stack context.      | `/flow-vulns acme.com`     |
| `/flow-kickoff`   | First-hour engagement brief.                         | `/flow-kickoff acme.com`   |
| `/flow-ioc`       | Indicator-to-impact triage packet.                   | `/flow-ioc 1.1.1.1`        |
