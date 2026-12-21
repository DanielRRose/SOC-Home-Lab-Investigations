# Investigations

Use one dated folder for each investigation. The unified template supports
Wazuh alert triage, incident response, Active Directory authentication,
endpoint forensics, network analysis, and vulnerability management. Complete
the relevant sections and remove prompts that do not apply.

## Naming convention

Use `YYYY-MM-DD-short-descriptive-name`, for example:

```text
investigations/2026-01-15-suspicious-powershell/
```

Copy [`_template/`](../investigations/_template/README.md) into this directory,
rename it, and replace the instructional text. Keep screenshots, sanitized
logs, exports, and other case evidence in the entry's `evidence/` directory.

## Index

| Date | Investigation | Type | Verdict | Main data sources |
| --- | --- | --- | --- | --- |
| <!-- Add completed entries here --> |  |  |  |  |

## Suggested evidence

- alert or case screenshot;
- relevant log excerpts with timestamps;
- search queries and results;
- process, network, authentication, endpoint, or asset context;
- indicators of compromise (sanitized where necessary);
- remediation, recovery, scan, or retest evidence; and
- a final timeline and analyst assessment.

