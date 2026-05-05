# Example: Detection Engineering

## Goal

Turn a TTP description or pasted log into usable detection logic.

## Prompts

```text
/sigma LSASS access via WinAPI
/hunt unusual outbound DNS volume per host
```

## Expected output shape

Mephit should return:

- **Detection logic** — Sigma, KQL, SPL, or another requested format.
- **Data sources** — logs and telemetry needed.
- **False positives** — expected benign matches.
- **Tuning guidance** — fields, thresholds, and exclusions.
- **Validation steps** — how to test the detection safely.
- **ATT&CK mapping** — where relevant.

## Follow-up prompts

```text
convert this Sigma rule to KQL

add false-positive notes for EDR maintenance tools

make this more conservative for production
```
