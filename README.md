# HONEYPOT + SIEM PROJECT

## Complete Setup, Configuration & Command Reference

This project creates a comprehensive trap for attackers using Cowrie and Wazuh SIEM. It logs every action, monitors for brute-force attempts, and provides a real-time dashboard of all security events.

### 1. How the Whole System Works

This project creates a trap for attackers. Here is the full flow of what happens:

1. **Attacker Recon**: Attacker (Kali Linux) scans Raspberry Pi and finds port 22 open (standard SSH).
2. **Attack**: Attacker tries to brute force or manually log in via SSH on port 22.
3. **Redirection**: The Pi's `iptables` firewall secretly redirects all port 22 traffic to port 2223 where Cowrie is running.
4. **The Trap**: Cowrie gives the attacker a fake Ubuntu shell. They think they are inside a real server.
5. **Logging**: Every username tried, every password typed, every command run is written to a JSON log file.
6. **Log Shipping**: Wazuh Agent on the Pi reads that JSON log file continuously and ships events to Windows.
7. **Detection**: Wazuh Manager on Windows receives the events, runs them through detection rules, and creates alerts.
8. **Visualization**: Wazuh Dashboard shows everything visually — graphs, timelines, alert details — in real time.

### System Requirements & Roles

| Machine | Role | OS | IP |
| :--- | :--- | :--- | :--- |
| **Raspberry Pi 4 (2GB)** | Victim / Honeypot | Raspberry Pi OS Lite 64-bit | `192.168.9.40` |
| **Windows 11** | SIEM Monitor | Windows 11 + Docker | `192.168.9.38` |
| **Kali Linux** | Attacker | Kali Linux Rolling | `192.168.9.41` |

### Key Components

| Component | Job | Installed On |
| :--- | :--- | :--- |
| **Cowrie** | Fake SSH server — traps attacker in fake shell, logs everything | Raspberry Pi |
| **iptables** | Redirects port 22 to Cowrie silently | Raspberry Pi |
| **Wazuh Agent 4.7.0** | Reads Cowrie logs and sends to manager | Raspberry Pi |
| **Wazuh Manager 4.7.0**| Receives logs, applies rules, generates alerts | Windows (Docker) |
| **Wazuh Dashboard** | Web interface to see all alerts and graphs | Windows (Browser) |
| **Hydra / SSH** | Attack tools to simulate real attacker | Kali Linux |

---

## Installation & Setup Guide

*Please refer to the included Word documents for the full, detailed step-by-step installation instructions:*
- `Honeypot_SIEM_Full_Guide.docx` - Full detailed guide with explanations for every command.
- `Honeypot_SIEM_Setup_Guide(not_details).docx` - Quick setup guide.

### Overview of Phases

1. **Phase 1 — Raspberry Pi First Boot**: Setting up UFW firewall and moving real SSH to port 2222 to free up port 22.
2. **Phase 2 — System Update and Dependencies**: Installing Python virtual environments and dependencies for Cowrie.
3. **Phase 3 — Cowrie Honeypot Installation**: Downloading Cowrie, configuring fake endpoints (`tcp:2223`), and setting up honeypot credentials.
4. **Phase 4 — iptables Port Redirect**: Routing real attacker traffic from port 22 -> 2223 (SSH) and 23 -> 2224 (Telnet).
5. **Phase 5 — Wazuh Manager on Windows 11 (Docker)**: Deploying the single-node Wazuh cluster via `docker-compose`.
6. **Phase 6 — Wazuh Agent on Raspberry Pi**: Installing the agent, pointing it to the Windows Manager, and configuring it to read Cowrie JSON logs.
7. **Phase 7 — Custom Cowrie Detection Rules**: Creating custom Wazuh rules (XML) to trigger alerts for failed logins, brute force, and command execution.
8. **Phase 8 — Cowrie Auto-Start**: Setting up systemd services to ensure Cowrie runs automatically on boot.

---

## Attack Demo Guide

Run these attacks from Kali Linux to generate events in Wazuh. Keep the Wazuh dashboard open on Windows while attacking so you see alerts appear in real time.

1. **Reconnaissance**: `nmap -sV -p 22,23 192.168.9.40`
2. **Brute Force (Hydra)**: `hydra -l root -P /tmp/pass.txt ssh://192.168.9.40 -t 4 -V`
3. **Manual Execution**: SSH in and run commands (`whoami`, `cat /etc/passwd`, `wget`, etc.) to trigger critical alerts.

## Port and Network Reference

| Port | Protocol | Service | On Machine | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **22** | TCP | iptables redirect | Raspberry Pi | Attacker connects here — silently redirected to 2223 |
| **23** | TCP | iptables redirect | Raspberry Pi | Telnet attacker — silently redirected to 2224 |
| **2222** | TCP | Real SSH (sshd) | Raspberry Pi | Your actual SSH access — always use `-p 2222` |
| **2223** | TCP | Cowrie SSH | Raspberry Pi | Fake SSH honeypot shell |
| **2224** | TCP | Cowrie Telnet | Raspberry Pi | Fake Telnet honeypot |
| **1514** | TCP | Wazuh events | Windows (Docker) | Agent sends log events to Manager |
| **1515** | TCP | Wazuh enrollment| Windows (Docker) | Agent registers and gets secret key |
| **443** | TCP | Wazuh Dashboard | Windows (Docker) | HTTPS web interface (`https://localhost`) |
| **9200** | TCP | Wazuh Indexer | Windows (Docker) | OpenSearch database for storing events |
