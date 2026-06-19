# SOC Playbook: CVE-2024-27198 TeamCity Auth Bypass

## Phase 1: TRIAGE (Incident Verification)
- Review alerts in Kibana: filter by `tag: "suspicious"`
- Inspect Suricata logs: `sudo tail /var/log/suricata/fast.log | grep CVE`
- Determine True Positive (TP) if: Request URI contains `;.jsp` or `?jsp=/app/rest` and returns an `HTTP 200` status code.
- Determine False Positive (FP) if: Triggered by an internal IP, authorized developer testing, or an approved vulnerability scanner.

---

## Phase 2: CONTAINMENT (Isolation)
- Block the malicious IP address: `sudo ./block-ip.sh <ATTACKER_IP>`
- Temporarily shut down TeamCity if necessary: `docker stop tc-server`

---

## Phase 3: ERADICATION (Remediation)
- Audit for unauthorized accounts: `curl -u admin:Admin@123 http://localhost:8111/app/rest/users`
- Remove the attacker's account: Navigate to **Administration** -> **Users** -> **Delete**
- Revoke compromised access tokens: Navigate to **Administration** -> **Users** -> **<user>** -> **Tokens** -> **Revoke All**
- Update TeamCity to the patched version: `docker pull jetbrains/teamcity-server:latest`
