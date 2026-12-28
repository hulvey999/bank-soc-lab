# Bank SOC Lab — Detection Engineering Table

**Prepared for:** Security Operations Centre (Portfolio Deliverable) | **Platform:** Wazuh SIEM | **Rule File:** [local_rules.xml](../configs/wazuh-manager/local_rules.xml)

| Rule ID | Alert Name | Primary Log Source | Trigger Logic (Summary) | Severity | MITRE Tactic | Technique ID | Initial Triage Action |
|---|---|---|---|---|---|---|---|
| `100101` | Network Port Scan / Service Discovery | Linux firewall & connection logs | 10+ blocked or repeated connection attempts from one source IP within 30s | Level 8 (Medium) | Discovery | `T1046` | Confirm if source IP is an authorized scanner; monitor for follow-on access attempts |
| `100102` | Repeated SSH Authentication Failures | Linux auth logs (`sshd`) | 6+ failed SSH logins from one source IP within 60s | Level 10 (High) | Credential Access | `T1110` | Check for subsequent successful logins; block source IP at host firewall if unauthorized |
| `100103` | High-Volume Failed-Login Storm | Linux auth & web server logs | 15+ failed authentication or web access-denied events from one source IP within 60s | Level 11 (High) | Credential Access | `T1110` | Rate-limit or block source IP; verify targeted accounts remain locked or unaffected |
| `100104` | Windows Failed Logon Burst | Windows Security event channel | 8+ failed Windows logons from one source IP within 60s | Level 10 (High) | Credential Access | `T1110` | Inspect targeted user account status; isolate workstation if malicious origin confirmed |
| `100105` | Privileged Account Elevation | Linux & Windows auth elevation logs | Privileged elevation or admin role assignment event detected | Level 12 (Critical) | Privilege Escalation | `T1548` | Validate against approved change ticket; escalate immediately if unscheduled |

## Coverage Summary

- **Discovery (`T1046`):** 1 rule covering early network reconnaissance.
- **Credential Access (`T1110`):** 3 rules covering SSH brute force, cross-host login storms, and Windows logon bursts.
- **Privilege Escalation (`T1548`):** 1 rule covering unauthorized administrative elevation.
- **Recommended Enhancement:** Correlate authentication bursts with subsequent successful logins and enforce MFA on all remote administrative interfaces.
