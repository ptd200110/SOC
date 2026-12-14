# TeamCity SOC Detection and Incident Response Lab

A defensive laboratory for studying detection and incident response associated with CVE-2024-27198. The repository contains a Docker Compose environment, a Logstash pipeline, an experimental Sigma rule and an incident-response playbook.

## Safety and scope

The TeamCity version is intentionally vulnerable. Use an isolated disposable VM, not production or an Internet-facing host. Host ports are bound to loopback; Elasticsearch security is disabled for this lab only. Do not expose the services through tunnels or forwarding to untrusted users.

Before starting, create `1-lab-setup/.env` (ignored by Git) with unique local values for `POSTGRES_PASSWORD`, `KIBANA_SAVED_OBJECTS_KEY`, `KIBANA_REPORTING_KEY` and `KIBANA_SECURITY_KEY`. Use distinct random values of at least 32 characters for the Kibana keys. Rotate previously used lab credentials and keys; changing Compose variables does not automatically rotate an existing database password or migrate encrypted saved objects.

From the lab directory, validate with `docker compose config --quiet`, then start with `docker compose up -d`. Runtime validation of this configuration revision is pending.

## Repository contents

- `1-lab-setup/`: TeamCity, PostgreSQL, Elasticsearch, Kibana and Logstash configuration.
- `2-detection/sigma/`: experimental Sigma detection rule; requires appropriate HTTP access logs and field mapping.
- `3-incident-response/playbook/`: analyst triage, containment and recovery guidance.

Suricata rules, an automated blocking script and local screenshot files are not included in the current repository. Detection accuracy, field mapping and false-positive rates have not been independently measured. HTTP status alone does not establish compromise.

## Evidence

### TeamCity Victim Server (localhost:8111)
[TeamCity Dashboard]

<img width="874" height="770" alt="image" src="https://github.com/user-attachments/assets/c52f684c-054a-40c8-b948-ba659b3b4831" />

*TeamCity 2023.11.3 running as the victim server — confirmed vulnerable version*>

### Kibana SIEM — SOC Monitor Dashboard
[Kibana SOC Dashboard]

<img width="909" height="664" alt="image" src="https://github.com/user-attachments/assets/8d020648-846a-43f9-a94c-cee48f31b8e3" />

*Real-time log monitoring dashboard showing attack activity timeline (June 19, 2026)*

### Kibana Alert Rule — Enabled & Running
[Kibana Alert Rule]

<img width="1004" height="338" alt="image" src="https://github.com/user-attachments/assets/bc9c9768-aad4-4906-92a5-75909d21991b" />

*CVE-2024-27198 Detection Alert rule — Enabled, checking every 1 minute*

---


## Validation roadmap

Use sanitized synthetic logs to test positive and negative detection cases, document field mappings, and measure alert quality. Existing screenshots are historical lab evidence, not validation of this revision.

## References

- [NVD CVE-2024-27198](https://nvd.nist.gov/vuln/detail/CVE-2024-27198)
- [MITRE ATT&CK T1190](https://attack.mitre.org/techniques/T1190/)
- [Incident response playbook](3-incident-response/playbook/SOC-Playbook.md)
