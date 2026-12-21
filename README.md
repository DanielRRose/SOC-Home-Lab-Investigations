# SOC Home Lab Investigations

A portfolio for documenting my SOC home lab, investigations, detections, and
security configurations. Each entry is written to show the reasoning, evidence,
and outcomes behind the work—not only the final result.

## Portfolio

| Area | What belongs here |
| --- | --- |
| [Investigations](investigations/README.md) | Alert triage, incident timelines, log analysis, threat hunting, and lessons learned |
| [Configurations](configurations/README.md) | Tool and system setup, detection rules, deployment notes, and validation |
| [Evidence](evidence/README.md) | Lab-wide architecture diagrams, inventory, and other supporting proof of work |

## Lab overview

<!-- Replace these placeholders when the first component is added. -->

- **Goal:**
- **Environment:** physical lab, virtual machines, cloud, or a mix
- **Primary operating systems:**
- **SIEM / log analysis tools:**
- **Endpoint, network, or cloud data sources:**
- **Detection frameworks:** MITRE ATT&CK, Sigma, or others
- **Architecture:** link an exported diagram from [`evidence/`](evidence/README.md)

## Getting started

1. Copy the [investigation template](investigations/_template/README.md) into a
   dated folder such as `investigations/2026-01-15-suspicious-powershell/`.
2. Copy the [configuration template](configurations/_template/README.md) into
   a folder named for the tool or system being documented.
3. Add screenshots, sanitized logs, queries, rules, and configuration files to
   the corresponding entry.
4. Add the completed entry to the index in the relevant section.

## Investigation standard

Every investigation should explain:

- the alert, question, or hypothesis;
- the environment and data sources used;
- the analyst's timeline and decisions;
- evidence supporting the findings;
- response or remediation steps; and
- the final verdict and lessons learned.

Where appropriate, map behavior to MITRE ATT&CK, record useful queries in the
write-up, and distinguish observed facts from assumptions.

## Evidence and safety

Redact sensitive material before committing it. Remove or replace passwords,
tokens, API keys, private keys, personal names, internal domains, public IP
addresses, email addresses, and unique host identifiers. Keep originals outside
the repository in private storage.

Evidence should be legible and contextual: use descriptive filenames, captions,
and notes explaining what each artifact proves. Do not publish licensed,
proprietary, or otherwise restricted data.

## Completed work

| Date | Project | Focus | Evidence |
| --- | --- | --- | --- |
| <!-- 2026-01-15 --> | <!-- Add a project link --> | <!-- SIEM, EDR, threat hunting, etc. --> | <!-- Screenshots, rules, timeline --> |

