# SOC Home Lab Investigations

A portfolio for documenting my SOC home lab, investigations, detections, and
security configurations. Each entry is written to show the reasoning, evidence,
and outcomes behind the work—not only the final result.

## Portfolio

| Area | What belongs here |
| --- | --- |
| [Investigations](investigations/README.md) | Wazuh alerts, incident response, Active Directory authentication, endpoint forensics, network analysis, and vulnerability management |
| [Configurations](configurations/README.md) | Reusable tool and system configuration records |
| [Lab-wide evidence](evidence/README.md) | Architecture diagrams, inventory, and other portfolio-wide evidence |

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

1. Choose the most relevant area from the portfolio above and follow its
   section README. The investigation template covers all investigation types.
2. Copy the [investigation template](investigations/_template/README.md) into
   `investigations/`, rename it using the date and a short description, and
   complete the sections relevant to the case.
3. Use the [configuration template](configurations/_template/README.md) for
   reusable setup records that should stand independently from an investigation.
4. Add sanitized screenshots, logs, queries, and exports to the investigation's
   `evidence/` folder, then link the entry from the investigations index.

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

