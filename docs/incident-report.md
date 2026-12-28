# Security Incident Report — Simulated Brute Force Attack

> **Note:** This is a mock, bank-style incident report documenting a controlled lab simulation for portfolio demonstration.

---

## Page 1: Executive Summary, Scope & Timeline

| Field | Detail |
|---|---|
| **Incident ID** | `INC-2026-0042` (Simulated) |
| **Title** | Unauthorized SSH Brute Force Attempt Against Linux Web Host |
| **Severity** | High (Wazuh Rule Level `10`) |
| **Status** | Closed — Contained in Lab |
| **MITRE ATT&CK** | Credential Access (`T1110`), Discovery (`T1046`) |
| **Prepared By** | SOC Analyst (Bank SOC Lab) |
| **Date (UTC)** | 2026-12-28 |

### 1. Executive Summary

During routine monitoring, the Wazuh SIEM detected repeated failed SSH login attempts targeting `linux-web-01` (`192.168.56.20`) originating from `kali-sim-01` (`192.168.56.50`). The activity triggered custom rule `100102` within one minute of onset. Triage confirmed no successful unauthorized login occurred, no privileged account elevation was observed, and the source IP was blocked. Business services and customer data remained unaffected.

### 2. Affected Systems

| System / Asset | IP Address | Role | Observed Impact |
|---|---|---|---|
| `linux-web-01` | `192.168.56.20` | Linux Web & SSH Host | Targeted by failed SSH login attempts; **no compromise** |
| `win-workstation-01` | `192.168.56.30` | Windows Workstation | Monitored for lateral movement; **no anomalous activity** |
| `wazuh-siem-01` | `192.168.56.10` | SIEM Manager & Dashboard | Logged, correlated, and alerted as expected |

**Suspected Source:** `kali-sim-01` (`192.168.56.50`) — isolated lab test workstation.

### 3. Incident Timeline (UTC)

| Time | Event | Source / Evidence |
|---|---|---|
| `14:02:11` | Prior network discovery probes blocked/logged against `linux-web-01` | Rule `100101` (`T1046`) |
| `14:05:04` | Burst of failed SSH authentication attempts begins from `192.168.56.50` | Linux auth logs (`sshd`) |
| `14:05:49` | Threshold reached (6+ failures in 60s); **High** alert fired | Wazuh Rule `100102` (`T1110`) |
| `14:08:00` | Tier-1 analyst begins triage via Bank SOC Overview dashboard | Dashboard alert queue |
| `14:12:30` | Confirmed zero successful SSH logins or elevation events (`100105`) | Auth & privilege logs |
| `14:16:15` | Source IP blocked on host firewall and documented in ticket | Containment action |
| `14:25:00` | Follow-on alerts stop; host verified healthy; incident closed | Post-containment check |

---

## Page 2: Detection, Containment & Recommendations

### 4. How It Was Detected

1. **Log Collection:** The Wazuh agent on `linux-web-01` forwarded `/var/log/auth.log` and firewall logs to `wazuh-siem-01` over encrypted TLS.
2. **Correlation:** Custom rule `100102` aggregated repeated SSH authentication failures from the same source IP (`192.168.56.50`) within a 60-second window and raised a Level 10 alert tagged with **Credential Access (`T1110`)**.
3. **Dashboard Visibility:** The **Bank SOC Overview** dashboard surfaced the spike in **Failed Logins Over Time** and placed `192.168.56.50` at the top of **Top Source IPs**.
4. **Scope Check:** Analyst review of `rule.id: 100105` (Privilege Escalation) and Windows auth alerts (`100104`) confirmed the incident remained isolated to failed SSH attempts.

### 5. Containment, Eradication & Recovery

- **Containment:** Blocked `192.168.56.50` at the target host firewall to halt further login attempts.
- **Account Review:** Confirmed no unauthorized user sessions, new local accounts, or SSH key additions existed on `linux-web-01`.
- **Service Verification:** Verified Nginx web services and Wazuh agent connectivity remained active and healthy.
- **Recovery:** Retained log evidence for post-incident review and removed temporary lab test state before resuming monitoring.

### 6. Root Cause & Key Findings

- **Root Cause:** Lab SSH service accepted repeated password-based login attempts from an untrusted subnet host without automated rate-limiting or lockout controls.
- **What Worked Well:** Fast SIEM ingestion, accurate rule firing under 60 seconds, and clear dashboard prioritization enabled rapid containment with zero impact.
- **Gap Identified:** Automated blocking (active response) was not yet enabled, requiring manual analyst intervention.

### 7. Recommendations

| Priority | Action | Owner | Target |
|---|---|---|---|
| **High** | Enforce key-based SSH authentication and disable password login for privileged accounts | Systems Admin | 7 days |
| **High** | Implement automated rate-limiting / IP lockout (e.g., Wazuh Active Response) for repeated failures | SOC / Infra | 14 days |
| **Medium** | Restrict SSH management access strictly to dedicated administrative jump hosts / VPN subnets | Network Security | 30 days |
| **Medium** | Enforce MFA across administrative portals and validate via quarterly purple-team exercises | IAM / Security | 60 days |
| **Low** | Review and tune alert thresholds monthly to minimize false positives as new endpoints onboard | SOC Team | Ongoing |

### 8. Sign-Off

| Role | Name | Decision | Date |
|---|---|---|---|
| SOC Analyst (Author) | Bank SOC Lab Analyst | Submitted | 2026-12-28 |
| SOC Lead / Reviewer | *(Placeholder — Mock Report)* | Approved for Closure | 2026-12-28 |
