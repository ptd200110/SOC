# TeamCity SOC lab

A local detection and incident response exercise for CVE-2024-27198. TeamCity sends logs to Logstash and Elasticsearch; Kibana is used to review alerts. A Sigma rule and analyst playbook are included.

## Setup

Use a disposable VM. The TeamCity version is intentionally vulnerable, and Elasticsearch authentication is disabled. All published ports bind to localhost. Do not expose the lab to other networks.

In `1-lab-setup/`, create an untracked `.env` file with unique values for:

- `POSTGRES_PASSWORD`
- `KIBANA_SAVED_OBJECTS_KEY`
- `KIBANA_REPORTING_KEY`
- `KIBANA_SECURITY_KEY`

Use distinct random Kibana keys of at least 32 characters. Rotate any previously used credentials separately; changing the environment does not rotate existing database passwords.

```sh
cd 1-lab-setup
docker compose config --quiet
docker compose up -d
```

## Files

| Path | Purpose |
| --- | --- |
| [1-lab-setup](1-lab-setup/) | Compose and log collection |
| [2-detection](2-detection/) | Experimental Sigma rule |
| [3-incident-response](3-incident-response/) | Triage and recovery playbook |

## Evidence

TeamCity test instance:

![TeamCity dashboard](https://github.com/user-attachments/assets/c52f684c-054a-40c8-b948-ba659b3b4831)

Kibana dashboard:

![Kibana dashboard](https://github.com/user-attachments/assets/8d020648-846a-43f9-a94c-cee48f31b8e3)

Alert rule:

![Kibana alert](https://github.com/user-attachments/assets/bc9c9768-aad4-4906-92a5-75909d21991b)

The screenshots are from the earlier lab. The [configuration check](https://github.com/ptd200110/CVE-2024-27198-SOC-Lab/actions/runs/49192398281) passed after restricting published ports. Runtime validation of that revision and detection accuracy are still pending. The Sigma rule needs HTTP access logs with matching fields. An HTTP 200 alone is not evidence of compromise.

## References

- [NVD: CVE-2024-27198](https://nvd.nist.gov/vuln/detail/CVE-2024-27198)
- [MITRE ATT&CK: T1190](https://attack.mitre.org/techniques/T1190/)
