# Detection Validation Guide (High-Level)

This guide outlines the **conceptual validation plan** for testing all five custom rules inside the isolated `192.168.56.0/24` lab. Perform all tests strictly against lab-owned virtual machines you control.

## Test Scenarios

| Scenario | Source / Target | Objective | Expected Telemetry | Expected Rule |
|---|---|---|---|---|
| **1. Network Service Discovery** | `kali-sim-01` → `linux-web-01` | Validate detection of port/service scanning behavior across closed and open ports | Firewall drop / connection attempt logs | `100101` (`T1046`) |
| **2. SSH Brute Force** | `kali-sim-01` → `linux-web-01` | Validate detection of repeated failed SSH authentications within 60 seconds | Linux auth logs (`sshd` failures) | `100102` (`T1110`) |
| **3. Failed-Login Storm** | `kali-sim-01` → `linux-web-01` | Validate detection of high-volume failed logins across auth and web endpoints | Auth logs and web access denied logs | `100103` (`T1110`) |
| **4. Windows Logon Failure Burst** | `kali-sim-01` → `win-workstation-01` | Validate detection of clustered failed logons on the Windows host | Windows Security event channel | `100104` (`T1110`) |
| **5. Privilege Escalation** | Local session on `linux-web-01` or `win-workstation-01` | Validate alerting when a standard account elevates to administrative privileges | Auth elevation logs (`sudo` / role change) | `100105` (`T1548`) |

## Defensive Verification Workflow

1. **Confirm Baseline:** Verify both agents show **Active** in Wazuh Dashboard and clock synchronization (NTP) is accurate across all VMs.
2. **Simulate One Scenario at a Time:** Execute one controlled activity from `kali-sim-01` (or a test account on the endpoint) and record the exact start and end timestamp in UTC.
3. **Verify Alert Ingestion:** Confirm the matching custom rule ID appears in **Threat Hunting / Events** with the expected source IP, agent name, severity level, and MITRE ATT&CK tactic tag.
4. **Verify Dashboard Updates:** Refresh the **Bank SOC Overview** dashboard and confirm failed logins, top source IPs, and severity breakdown reflect the event.
5. **Document & Reset:** Capture screenshots per [screenshots/README.md](../screenshots/README.md), then revert or clean up test accounts before the next scenario.

## Tuning Notes

- Adjust `frequency` and `timeframe` thresholds in [local_rules.xml](../configs/wazuh-manager/local_rules.xml) to balance alert fidelity against normal operational noise (for example, service accounts or automated health checks).
- Maintain an allowlist for authorized vulnerability scanners so scheduled assessments do not flood Tier-1 analysts.
