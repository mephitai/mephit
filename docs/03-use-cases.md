# Use Cases

## External attack surface audit

Start from a domain or IP and build a working picture of exposed infrastructure.

```text
/flow-perimeter acme.com
```

Useful outputs:

- **Subdomains and hosts**
- **Open services**
- **Technology fingerprints**
- **Certificate observations**
- **Risk-ranked next pivots**

## Leak and breach exposure review

Identify whether emails, domains, brands, or tokens appear in breach and paste sources.

```text
/flow-leaks acme.com
/checkleak admin@acme.com
```

Useful outputs:

- **Exposure summary**
- **Affected identities or domains**
- **Redacted excerpts where appropriate**
- **Remediation suggestions**

## CVE impact triage

Connect advisories to real stack context.

```text
/cve CVE-2024-3094
/flow-vulns acme.com
```

Useful outputs:

- **Affected versions**
- **Severity and exploitability**
- **Vendor advisories**
- **Patch or mitigation path**
- **Detection and validation ideas**

## CTF and web challenge workflow

Use Mephit as a fast CTF assistant for decoding, web triage, exploitation strategy, and write-up drafts.

```text
/ctf http://1.2.3.6/login
/decode 5f4dcc3b5aa765d61d8327deb882cf99
/rev pasted Ghidra decompilation here
```

## Detection engineering

Turn TTP descriptions or pasted logs into defensive output.

```text
/sigma LSASS access via WinAPI
/hunt unusual outbound DNS volume per host
```

Useful outputs:

- **Sigma rules**
- **KQL queries**
- **SPL queries**
- **False-positive notes**
- **Validation guidance**

## Incident IOC triage

Analyze a suspicious indicator and produce an incident-ready packet.

```text
/flow-ioc 1.1.1.1
/threat suspicious.example
```

Useful outputs:

- **Reputation summary**
- **Passive-DNS pivots**
- **ASN and certificate context**
- **Suggested containment steps**

## Pentest reporting

Turn notes and observations into client-ready report material.

```text
/report reflected XSS in /search?q=
/cvss unauthenticated SQL injection in /api/login
```

Useful outputs:

- **Finding title**
- **Impact**
- **Reproduction steps**
- **Evidence checklist**
- **Remediation**
- **Risk scoring**
