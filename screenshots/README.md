# Screenshots Checklist

Once your live Wazuh lab VMs are running, capture and commit the following screenshots into this folder so hiring managers can verify your hands-on setup at a glance:

- [ ] `01-wazuh-agents-active.png` — Wazuh Dashboard showing `linux-web-01` and `win-workstation-01` in **Active** status.
- [ ] `02-discovery-alert.png` — Triggered alert for rule `100101` (`T1046` Network Service Discovery).
- [ ] `03-ssh-bruteforce-alert.png` — Triggered alert for rule `100102` (`T1110` SSH Brute Force).
- [ ] `04-login-storm-alert.png` — Triggered alert for rule `100103` / `100104` (Failed-login storm / Windows burst).
- [ ] `05-privilege-escalation-alert.png` — Triggered alert for rule `100105` (`T1548` Privilege Escalation).
- [ ] `06-bank-soc-dashboard.png` — Full **Bank SOC Overview** dashboard showing failed logins, top source IPs, and alerts by severity.
- [ ] `07-wazuh-rule-test.png` — Output of `wazuh-logtest` or rule editor confirming `local_rules.xml` loads cleanly without errors.

> Tip: Keep all screenshots free of real passwords, tokens, or personal information.
