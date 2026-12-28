# Bank SOC Overview Dashboard Specification

This dashboard gives Tier-1 analysts a single triage view across Windows and Linux endpoints.

## Required Panels

| Panel Title | Visualization Type | Primary Field | Purpose |
|---|---|---|---|
| **Failed Logins Over Time** | Line / Area Chart | `@timestamp` (histogram) | Spot spikes indicating brute-force attempts or login storms |
| **Top Source IPs** | Horizontal Bar / Data Table | `data.srcip` | Identify repeat offending hosts for triage and blocking |
| **Alerts by Severity** | Donut / Pie Chart | `rule.level` | Prioritize high- and critical-severity events first |
| **MITRE ATT&CK Tactics** | Bar Chart | `rule.mitre.tactic` | Summarize detected activity across Discovery, Credential Access, and Privilege Escalation |
| **Recent Bank SOC Alerts** | Saved Search Table | `rule.id`, `rule.description`, `agent.name`, `data.srcip` | Rapid analyst drill-down during incident handling |

## Useful Search Filters (OpenSearch / KQL)

- **All custom Bank SOC rules:** `rule.groups: "bank_soc"`
- **Failed logins only:** `rule.groups: "authentication_failures" OR rule.groups: "login_storm" OR rule.groups: "windows_auth_failure"`
- **High-severity alerts (Level 10+):** `rule.level >= 10`
- **Specific source host:** `data.srcip: "192.168.56.50"`

## Severity Mapping

| Wazuh Level | Bank SOC Label | Response SLA (Lab Target) |
|---|---|---|
| `12–15` | Critical / High | Immediate triage (< 15 min) |
| `8–11` | Medium-High | Priority triage (< 30 min) |
| `4–7` | Low-Medium | Routine review (< 4 hrs) |
| `0–3` | Informational | Baseline / archive |

## Import Instructions

1. Sign in to the Wazuh Dashboard (`https://192.168.56.10`).
2. Navigate to **Dashboard Management → Saved Objects**.
3. Click **Import** and select [bank-soc-dashboard.ndjson](bank-soc-dashboard.ndjson).
4. Confirm the index pattern maps to `wazuh-alerts-*`.
5. Open **Bank SOC Overview** under **Dashboards**.
