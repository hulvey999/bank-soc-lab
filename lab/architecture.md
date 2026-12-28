# Lab Architecture & Setup Guide

This guide outlines the isolated virtual machine topology and deployment steps for the Bank SOC Lab.

## Virtual Lab Topology

All machines reside on an isolated host-only subnet (`192.168.56.0/24`) with no bridged exposure to corporate or production networks.

| Hostname | Role | OS | IP Address | Key Services |
|---|---|---|---|---|
| `wazuh-siem-01` | SIEM Manager, Indexer, Dashboard | Ubuntu Server 22.04 LTS | `192.168.56.10` | Wazuh Manager (1514/1515), Dashboard (443) |
| `linux-web-01` | Monitored Linux Endpoint | Ubuntu Server 22.04 LTS | `192.168.56.20` | SSH, Nginx, Wazuh Agent |
| `win-workstation-01` | Monitored Windows Endpoint | Windows 10/11 or Server | `192.168.56.30` | Windows Event Logs, Wazuh Agent |
| `kali-sim-01` | Isolated Test Workstation | Kali Linux | `192.168.56.50` | Authorized lab testing only |

## Hardware Recommendations

- **Host Machine:** 16 GB RAM minimum (32 GB preferred), 100 GB free SSD space.
- **Wazuh SIEM VM:** 4 vCPU, 8 GB RAM, 50 GB disk.
- **Linux Endpoint VM:** 2 vCPU, 2 GB RAM, 20 GB disk.
- **Windows Endpoint VM:** 2 vCPU, 4 GB RAM, 30 GB disk.
- **Test Workstation VM:** 2 vCPU, 2 GB RAM, 20 GB disk.

## High-Level Build Steps

1. **Install Wazuh All-in-One:** Deploy the free Wazuh OVA or run the official Wazuh installation assistant on `wazuh-siem-01`. Verify dashboard access over HTTPS.
2. **Deploy Custom Rules:** Copy [local_rules.xml](../configs/wazuh-manager/local_rules.xml) to `/var/ossec/etc/rules/local_rules.xml` and restart the manager service.
3. **Enroll Linux Agent:** Install the Wazuh agent on `linux-web-01`, apply [linux-agent/ossec.conf](../configs/linux-agent/ossec.conf), and confirm it appears **Active** in the dashboard.
4. **Enroll Windows Agent:** Install the Wazuh agent on `win-workstation-01`, apply [windows-agent/ossec.conf](../configs/windows-agent/ossec.conf), and confirm it appears **Active**.
5. **Confirm Log Ingestion:** Check that Linux authentication logs, Nginx web logs, and Windows Security/System/Application event logs populate the `wazuh-alerts-*` index.
6. **Take Baseline Snapshots:** Snapshot all four VMs in a clean state before running validation tests.

## Network & Security Controls

- Disable outbound internet routing during test runs (or restrict egress strictly to lab updates during setup).
- Use strong unique passwords for the Wazuh dashboard and agent enrollment key.
- Enforce least-privilege service accounts on monitored endpoints.
