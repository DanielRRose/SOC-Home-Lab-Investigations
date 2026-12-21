# Configurations

Document each tool or system in its own folder. A configuration entry should
show why it exists, how it was deployed, what evidence proves it works, and how
to recover if it fails.

## Naming convention

Use a tool-oriented folder name such as:

```text
configurations/wazuh/
configurations/sysmon/
configurations/pfsense/
```

Copy [`_template/`](../configurations/_template/README.md), rename it, and
replace all placeholder text. Put reusable, sanitized configuration exports in
the entry's `files/` directory.

## Index

| System / tool | Purpose | Version | Validation |
| --- | --- | --- | --- |
| <!-- Add completed entries here --> |  |  |  |

Do not commit live credentials, certificates, private keys, recovery codes, or
unredacted backups. Mark any sensitive values as placeholders and explain where
they are supplied at deployment time.

