# CVE-2024-27198 — SOC Detection & Incident Response Lab

> **Authentication Bypass in JetBrains TeamCity** | CVSS Score: **9.8 (Critical)**

This project builds a complete SOC Lab environment to simulate, detect, and respond to CVE-2024-27198 — an authentication bypass vulnerability in JetBrains TeamCity 2023.11.3 using path confusion techniques.

---

## Lab Architecture

| Component | Technology | Port |
|---|---|---|
| Victim Server | TeamCity 2023.11.3 (Docker) | :8111 |
| Database | PostgreSQL 15 (Docker) | :5432 (internal) |
| SIEM | ELK Stack 8.13 (Docker) | :9200, :5601 |
| IDS | Suricata 7.x | — |
| Attacker | Kali Linux + Burp Suite | — |

---

## Quick Start

```bash
cd 1-lab-setup
docker-compose up -d
```

| Service | URL |
|---|---|
| TeamCity (Victim) | http://localhost:8111 |
| Kibana (SIEM) | http://localhost:5601 |
| Elasticsearch | http://localhost:9200 |

---

## Attack Chain (MITRE ATT&CK)

| Phase | Tactic | Technique | Description |
|---|---|---|---|
| 1 | Reconnaissance | — | Identify TeamCity version 2023.11.3 |
| 2 | Initial Access | T1190 | Exploit auth bypass via `?jsp=` path confusion |
| 3 | Privilege Escalation | T1078 | Create unauthorized `SYSTEM_ADMIN` account |
| 4 | Persistence | T1098 | Generate long-lived access token |

---

## Evidence

### TeamCity Victim Server (localhost:8111)
![TeamCity Dashboard]

<img width="874" height="770" alt="image" src="https://github.com/user-attachments/assets/c52f684c-054a-40c8-b948-ba659b3b4831" />

*TeamCity 2023.11.3 running as the victim server — confirmed vulnerable version*>

### Kibana SIEM — SOC Monitor Dashboard
![Kibana SOC Dashboard]

<img width="909" height="664" alt="image" src="https://github.com/user-attachments/assets/8d020648-846a-43f9-a94c-cee48f31b8e3" />

*Real-time log monitoring dashboard showing attack activity timeline (June 19, 2026)*

### Kibana Alert Rule — Enabled & Running
![Kibana Alert Rule]

<img width="1004" height="338" alt="image" src="https://github.com/user-attachments/assets/bc9c9768-aad4-4906-92a5-75909d21991b" />

*CVE-2024-27198 Detection Alert rule — Enabled, checking every 1 minute*

---

## Repository Structure

```
.
├── 1-lab-setup/
│   ├── docker-compose.yml      # Full stack: TeamCity + PostgreSQL + ELK
│   ├── logstash.conf           # Log pipeline with suspicious tag detection
│   └── kibana.yml              # Kibana configuration
├── 2-detection/
│   ├── sigma/
│   │   └── cve-2024-27198-detect.yml   # Sigma detection rule (MITRE T1190)
│   └── ids-ips/suricata/
│       └── cve-2024-27198.rules        # Suricata IDS rules (3 rules)
├── 3-incident-response/
│   ├── playbook/
│   │   └── SOC-Playbook.md             # Triage → Containment → Eradication
│   └── containment/
│       └── block-ip.sh                 # Auto IP blocking script
└── 4-evidence/
    └── screenshots/                    # Attack evidence (5 screenshots)
```

---

## Detection Coverage

### Sigma Rule
Detects path confusion patterns (`?jsp=`, `;.jsp`) targeting TeamCity REST API endpoints with HTTP 200 responses.

### Suricata IDS Rules
| Rule ID | Description |
|---|---|
| SID 9000001 | Path confusion using `;.jsp` suffix |
| SID 9000002 | Unauthorized access to `/app/rest/users` |
| SID 9000003 | POST request creating unauthorized admin |

### Logstash Pipeline
Automatically tags logs containing `;`, `.jsp`, or `jsp=` as `suspicious` and forwards to Elasticsearch index `teamcity-logs-*`.

---

## Incident Response Playbook

See [`3-incident-response/playbook/SOC-Playbook.md`](3-incident-response/playbook/SOC-Playbook.md)

| Phase | Action |
|---|---|
| Triage | Verify alert in Kibana / Suricata logs |
| Containment | Block attacker IP via `block-ip.sh` |
| Eradication | Remove unauthorized accounts, revoke tokens, patch TeamCity |

---

## References

- [NVD — CVE-2024-27198](https://nvd.nist.gov/vuln/detail/CVE-2024-27198)
- [Rapid7 Analysis](https://www.rapid7.com/blog/post/2024/03/04/cve-2024-27198-and-cve-2024-27199-jetbrains-teamcity-multiple-authentication-bypass-vulnerabilities/)
- [MITRE ATT&CK T1190](https://attack.mitre.org/techniques/T1190/)
