# SOC playbook: TeamCity CVE-2024-27198

## Triage
- Review Kibana events tagged `suspicious` and correlate with HTTP access logs, timestamps and account audit records.
- Treat a matching request or HTTP 200 as a lead, not proof of compromise. Confirm unauthorized account or token activity independently.
- Verify authorized testing against the approved scope; an internal source address alone is not proof of a false positive.

## Containment
- Isolate the affected test instance and preserve relevant logs and account records before destructive actions.
- Apply network restrictions through the approved firewall or containment process. No automated blocking script is included in this repository.

## Eradication and recovery
- Audit users and tokens through the authenticated administration interface. Revoke unauthorized tokens and rotate exposed credentials.
- Follow JetBrains guidance to upgrade to a supported fixed version, verify the upgrade, and restore service only after validation.
- Record the timeline, decisions, remaining risk and evidence. Do not publish raw logs or credentials.
