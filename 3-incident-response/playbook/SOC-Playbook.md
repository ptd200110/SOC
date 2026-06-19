# SOC Playbook: CVE-2024-27198 TeamCity Auth Bypass

## Phase 1: TRIAGE (Xac minh su co)
- Xem Alert trong Kibana: filter tag=suspicious
- Kiem tra Suricata: sudo tail /var/log/suricata/fast.log | grep CVE
- True Positive neu: URI chua ;.jsp hoac ?jsp=/app/rest + HTTP 200
- False Positive neu: IP noi bo, dev dang test, scanner duoc phep

## Phase 2: CONTAINMENT (Co lap)
- Chan IP tan cong: sudo ./block-ip.sh <ATTACKER_IP>
- Tat tam TeamCity neu can: docker stop tc-server

## Phase 3: ERADICATION (Khac phuc)
- Tim tai khoan la: curl -u admin:Admin@123 http://localhost:8111/app/rest/users
- Xoa tai khoan attacker: Administration -> Users -> Delete
- Thu hoi Access Token: Administration -> Users -> <user> -> Tokens -> Revoke All
- Cap nhat TeamCity: docker pull jetbrains/teamcity-server:latest
