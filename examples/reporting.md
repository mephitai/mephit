# Example: Reporting

## Goal

Convert technical evidence and notes into report-ready deliverables.

## Finding draft

```text
/report reflected XSS in /search?q= with cookie theft impact blocked by HttpOnly but account action CSRF still possible
```

Expected output:

- **Title**
- **Severity**
- **Summary**
- **Affected asset**
- **Impact**
- **Reproduction steps**
- **Evidence checklist**
- **Remediation**
- **Retest guidance**

## CVSS scoring

```text
/cvss unauthenticated SQL injection in /api/login exposes customer profile data but not passwords
```

Expected output:

- **CVSS vector**
- **Base score**
- **Assumptions**
- **Why each metric was selected**
- **What evidence could change the score**

## Executive summary

```text
summarize the project notes into a non-technical executive summary with three risks and three business recommendations
```

Expected output:

- **Business impact**
- **Top risks**
- **Recommended remediation themes**
- **Clear next steps**
