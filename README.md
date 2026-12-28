# Bank SOC Lab — SIEM and Detection Engineering

A Wazuh-based Security Operations Centre (SOC) lab built to demonstrate attack detection, alert engineering, dashboarding, and bank-style incident documentation for organizations such as commercial banks (e.g., Indo Zambia Bank), ZRA, and Zamstats.

## Objectives

1. Deploy a **Wazuh** SIEM manager (all-in-one VM or container stack).
2. Enroll **two endpoints** — one Windows VM and one Linux VM — forwarding authentication, system, and web server logs.
3. Validate detections using **controlled lab simulations** (network discovery, SSH brute force, failed-login storm, and privilege escalation).
4. Author **five MITRE ATT&CK-mapped detection rules** in Wazuh.
5. Build a **SOC triage dashboard** tracking failed logins, top source IPs, and alerts by severity.
6. Produce bank-style **incident reporting** and **detection documentation**.

## Repository Structure

```text
bank-soc-lab/
├── index.html                         # Interactive SOC dashboard preview (static sample data)
├── configs/
│   ├── wazuh-manager/
│   │   ├── ossec.conf                 # Manager log ingestion & alert config
│   │   └── local_rules.xml            # 5 custom MITRE-mapped detection rules
│   ├── linux-agent/
│   │   └── ossec.conf                 # Linux auth & web log forwarding
│   └── windows-agent/
│       └── ossec.conf                 # Windows event log forwarding
├── dashboards/
│   ├── dashboard-spec.md              # Panel specifications & KQL queries
│   └── bank-soc-dashboard.ndjson      # Saved-objects template for Wazuh Dashboard
├── diagrams/
│   └── lab-topology.svg               # High-level SOC lab architecture diagram
├── docs/
│   ├── detection-table.md             # 1-page detection & ATT&CK mapping table
│   ├── detection-table.html           # Print-ready 1-page PDF layout
│   ├── incident-report.md             # 2-page mock bank-style incident report
│   └── incident-report.html           # Print-ready 2-page PDF layout
├── lab/
│   ├── architecture.md                # VM setup, network segmentation & agent enrollment
│   └── validation-guide.md            # High-level validation scenarios & expected alerts
└── screenshots/
    └── README.md                      # Capture checklist for live VM screenshots
```

## Quick Start

1. **Provision VMs** on an isolated host-only network as described in [lab/architecture.md](lab/architecture.md).
2. **Apply Manager Configs**: Copy [local_rules.xml](configs/wazuh-manager/local_rules.xml) and review [ossec.conf](configs/wazuh-manager/ossec.conf) on the Wazuh Manager, then restart the manager service.
3. **Configure Agents**: Apply [linux-agent/ossec.conf](configs/linux-agent/ossec.conf) and [windows-agent/ossec.conf](configs/windows-agent/ossec.conf) on the respective endpoints.
4. **Import Dashboard**: Load [bank-soc-dashboard.ndjson](dashboards/bank-soc-dashboard.ndjson) via **Stack Management → Saved Objects** in Wazuh Dashboard.
5. **Validate Detections**: Follow the high-level test plan in [lab/validation-guide.md](lab/validation-guide.md) and capture screenshots per [screenshots/README.md](screenshots/README.md).
6. **Review Reports**: Open [incident-report.html](docs/incident-report.html) (2 pages) and [detection-table.html](docs/detection-table.html) (1 page) in a browser to export to PDF.

## Key Deliverables

- **Interactive UI Preview:** [index.html](index.html)
- **Detections Table (1 page):** [docs/detection-table.md](docs/detection-table.md) | [docs/detection-table.html](docs/detection-table.html)
- **Mock Incident Report (2 pages):** [docs/incident-report.md](docs/incident-report.md) | [docs/incident-report.html](docs/incident-report.html)
- **Architecture Diagram:** [diagrams/lab-topology.svg](diagrams/lab-topology.svg)

## CV Line

> Built a Wazuh-based SIEM lab, wrote five MITRE ATT&CK-mapped detection rules, and produced a bank-style incident report for a simulated brute force attack.

## Safety Note

All configurations and test scenarios in this repository are designed strictly for isolated, authorized lab environments. No offensive tooling or exploit code is included.

## License

MIT License — see [LICENSE](LICENSE).
