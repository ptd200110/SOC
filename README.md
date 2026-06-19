# CVE-2024-27198 - SOC Detection & Incident Response Lab
> Authentication Bypass in JetBrains TeamCity (CVSS 9.8)

## Stack
| Component | Tech | Port |
|---|---|---|
| Victim | TeamCity 2023.11.3 | :8111 |
| SIEM | ELK Stack 8.13 | :5601 |
| IDS | Suricata | - |

## Quick Start
\`\`\`bash
cd 1-lab-setup && docker-compose up -d
\`\`\`

## MITRE ATT&CK
| Tactic | Technique |
|---|---|
| Initial Access | T1190 Exploit Public App |
| Privilege Escalation | T1078 Valid Accounts |
| Persistence | T1098 Account Manipulation |
