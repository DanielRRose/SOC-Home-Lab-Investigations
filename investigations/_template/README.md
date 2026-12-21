# <!-- Investigation title -->

> Copy this whole directory into `investigations/` and rename it
> `YYYY-MM-DD-short-descriptive-name`. Complete the relevant sections and remove
> instructional prompts and sections that do not apply.

## Summary

| Field | Details |
| --- | --- |
| Date | <!-- YYYY-MM-DD --> |
| Investigation type | <!-- Wazuh / incident response / Active Directory / endpoint forensics / network analysis / vulnerability management --> |
| Analyst | <!-- Name or handle; omit if identifying information should not be public --> |
| Status | <!-- Open / Closed --> |
| Severity | <!-- Informational / Low / Medium / High / Critical --> |
| Verdict | <!-- True positive / False positive / Benign / Inconclusive --> |
| Case / alert / finding ID | <!-- Sanitized identifier --> |
| Related report or ticket | <!-- Relative link, if applicable --> |

## Objective

<!-- State the alert, incident, question, or hypothesis and why it was investigated. -->

## Scope and environment

- **Affected asset or account:** <!-- Sanitized identifier -->
- **Operating system / asset role:**
- **Environment / network segment:** <!-- Sanitize internal domains and addresses -->
- **Time range:** <!-- Include timezone -->
- **Data sources and collection points:**
- **Tools and versions:**
- **Detection rule, scan, or use case:**

### Setup and collection context

<!-- Record relevant deployment or environment details, such as Wazuh manager
and agent versions, domain-controller/logging context, Velociraptor artifact
and collection parameters, capture point and Suricata rules, or scanner scope.
For reusable setup documentation, use configurations/_template instead. -->

## Initial triage and prioritization

<!-- Capture initial observations, scope, severity, impact, and priority decisions. -->

## Investigation timeline

| Time (timezone) | Event / action | Source | Observation / significance |
| --- | --- | --- | --- |
|  |  |  |  |

## Queries and analysis

<!-- Add one subsection per query, command, filter, rule, or analytic performed. -->

### <!-- Purpose and data source -->

```text
<!-- Include the query, command, filter, or rule. Remove secrets and sensitive values. -->
```

<!-- Explain why it was used, what it returned, and how the result was interpreted. -->

### Optional domain-specific details

Complete only the applicable items:

- **Wazuh / SIEM:** rule ID and level, alert timestamp, agent role, relevant
  fields, dashboard or index query, and alert disposition.
- **Incident response:** impact, affected scope, containment decisions,
  escalation, recovery, and communication or hand-off.
- **Active Directory:** sanitized account and domain-controller identifiers,
  authentication type, relevant event IDs, logon type, source context, and
  correlated identity events.
- **Endpoint forensics:** collection tool and version, Velociraptor artifact or
  query, collection time, host context, collected artifact, and evidence
  integrity checks.
- **Network analysis:** capture point and time range, sanitized 5-tuple,
  protocols, Wireshark display filter, Suricata signature or event, and packet
  or flow context.
- **Vulnerability management:** scanner and version, authorized scan scope,
  finding or CVE, CVSS/severity, affected component, remediation, and retest
  result.

## Evidence register

Store evidence in this investigation's `evidence/` directory. Describe what
each item supports; use hashes where they help establish integrity.

| File | Source / collected at | Hash (optional) | What it supports |
| --- | --- | --- | --- |
|  |  |  |  |

<!-- Embed selected sanitized images here with a short explanatory caption. -->

## Findings

Separate directly observed facts from analysis or assumptions. Include relevant
indicators, affected assets, and confidence or limitations.

### MITRE ATT&CK mapping (if applicable)

| Tactic | Technique | Evidence |
| --- | --- | --- |
|  |  |  |

## Response, remediation, and validation

| Action / recommendation | Owner | Status | Validation evidence |
| --- | --- | --- | --- |
|  |  |  |  |

<!-- Include containment, eradication, recovery, vulnerability remediation, or
detection improvements as appropriate. Record expected and actual validation. -->

## Conclusion

<!-- State the verdict, confidence, impact, unresolved questions, and why. -->

## Lessons learned

- **Detection / tooling improvement:**
- **Process improvement:**
- **Follow-up exercise:**

## References

- <!-- Link rules, documentation, advisories, or threat intelligence used. -->

