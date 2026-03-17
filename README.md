# 🛡️ SOC Home Lab — APT Detection & Simulation

<div align="center">

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh_4.14.3-blue?style=for-the-badge&logo=linux)
![Caldera](https://img.shields.io/badge/Attack_Sim-MITRE_Caldera-red?style=for-the-badge)
![Sysmon](https://img.shields.io/badge/EDR-Sysmon-orange?style=for-the-badge&logo=windows)
![MITRE](https://img.shields.io/badge/Framework-MITRE_ATT%26CK-yellow?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-VirtualBox-purple?style=for-the-badge)

[![YouTube](https://img.shields.io/badge/Watch_Full_Video-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/rJzGhhBEIxM)

*A complete enterprise-grade SOC lab built from scratch using free tools — simulating real APT attacks and detecting them in real time.*

</div>

---

## 📌 Project Overview

This project demonstrates a fully functional **Security Operations Center (SOC) home lab** built using free, open-source tools. I simulated real-world APT attack techniques using **MITRE Caldera** and detected them in real time using **Wazuh SIEM** with **Sysmon** for deep endpoint visibility.

The lab covers the complete **Attack → Detect → Analyse → Document** lifecycle used in real SOC environments.

---

## 🎬 Full Video Walkthrough

<div align="center">

[![SOC Home Lab Video](https://img.shields.io/badge/▶_Watch_on_YouTube-Full_Lab_Walkthrough-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/rJzGhhBEIxM)

</div>

---

## 🏗️ Lab Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    HOST MACHINE                          │
│                  Windows (16GB RAM)                      │
│                                                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐ │
│  │  Kali Linux │  │   Ubuntu    │  │   Windows 10    │ │
│  │ 192.168.1.69│  │192.168.1.70 │  │  192.168.1.65   │ │
│  │             │  │             │  │                 │ │
│  │  CALDERA    │  │    WAZUH    │  │  WAZUH AGENT   │ │
│  │  (Docker)   │  │    SIEM     │  │  + SYSMON      │ │
│  │  ATTACKER   │  │   DEFENDER  │  │   VICTIM        │ │
│  └─────────────┘  └─────────────┘  └─────────────────┘ │
│         │                │                  │           │
│         └────────────────┴──────────────────┘           │
│                    Bridged Network                       │
└─────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tools & Technologies

| Tool | Version | Purpose |
|------|---------|---------|
| **Wazuh** | 4.14.3 | SIEM — Log collection, alerting, threat detection |
| **MITRE Caldera** | 5.0 | APT attack simulation framework |
| **Sysmon** | Latest | Deep Windows endpoint visibility |
| **VirtualBox** | Latest | Virtualization platform |
| **Ubuntu** | 22.04 LTS | Wazuh server OS |
| **Kali Linux** | Latest | Attacker machine |
| **Windows 10** | - | Victim endpoint |
| **Docker** | Latest | Caldera containerization |
| **OpenSearch** | Built-in | Wazuh indexer & dashboard |

---

## 🖥️ Virtual Machine Setup

### Host Requirements
- **RAM:** 16GB minimum
- **CPU:** 8+ cores
- **Storage:** 200GB+
- **OS:** Windows 10/11

### VM Configuration

| VM | OS | RAM | CPU | Role |
|----|-----|-----|-----|------|
| Wazuh Server | Ubuntu 22.04 | 6GB | 4 cores | SIEM Manager |
| Attacker | Kali Linux | 4GB | 2 cores | Caldera C2 |
| Victim | Windows 10 | 2GB | 2 cores | Target Endpoint |

> ⚠️ **Important:** Never run all VMs simultaneously. Run attacker + victim OR defender + victim at one time.

---

## 📦 Installation

### 1. Wazuh SIEM (Ubuntu 22.04)

```bash
# Download install script
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh

# Install all-in-one (Manager + Indexer + Dashboard)
sudo bash ./wazuh-install.sh -a -o

# Access dashboard
# https://192.168.1.70
# User: admin
```

### 2. Wazuh Agent (Windows 10)

Deploy from Wazuh Dashboard:
```
Server Management → Endpoints Summary → Deploy new agent
```

Or via PowerShell (Admin):
```powershell
# Download and install agent
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.3-1.msi -OutFile wazuh-agent.msi
Start-Process msiexec.exe -ArgumentList '/i wazuh-agent.msi /q WAZUH_MANAGER="192.168.1.70"' -Wait
Start-Service WazuhSvc
```

### 3. Sysmon (Windows 10)

```powershell
# Download Sysmon + SwiftOnSecurity config
# https://download.sysinternals.com/files/Sysmon.zip
# https://github.com/SwiftOnSecurity/sysmon-config

# Install
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml

# Verify
Get-Service Sysmon64
```

Add to Wazuh agent config (`ossec.conf`):
```xml

  Microsoft-Windows-Sysmon/Operational
  eventchannel



  Microsoft-Windows-Windows Defender/Operational
  eventchannel



  Microsoft-Windows-PowerShell/Operational
  eventchannel

```

### 4. MITRE Caldera (Kali Linux via Docker)

```bash
# Install Docker
sudo apt install docker.io -y
sudo systemctl start docker

# Run Caldera
sudo docker run -d --memory="4g" --cpus="4" -p 8888:8888 mitre/caldera:latest

# Access dashboard
# http://192.168.1.69:8888
# User: red
```

---

## ⚔️ Attack Simulation

### Adversary Profiles Used

| Profile | TTPs Simulated | MITRE Techniques |
|---------|---------------|------------------|
| **Super Spy** | Full attack chain | T1003, T1059, T1547, T1041 |
| **Discovery** | Reconnaissance | T1082, T1083, T1016 |
| **Collection** | Data gathering | T1005, T1025 |
| **Thief** | Exfiltration | T1041, T1048 |

### Attack Workflow

```
1. Deploy Caldera sandcat agent on Windows victim
2. Select adversary profile in Caldera
3. Create new operation
4. Monitor execution in real time
5. Simultaneously observe alerts in Wazuh
```

---

## 🔍 Detection & Analysis

### Wazuh Dashboard Navigation

| Section | What to Monitor |
|---------|----------------|
| `Threat Intelligence → Threat Hunting` | All security events |
| `Threat Intelligence → MITRE ATT&CK` | Technique mapping |
| `Threat Intelligence → Vulnerability Detection` | CVEs on endpoints |
| `Endpoint Security → Integrity Monitoring` | File changes |
| `Endpoint Security → Vulnerability Detection` | Patch status |

### Key Sysmon Event IDs

| Event ID | Description | Detection Value |
|----------|-------------|-----------------|
| 1 | Process Creation | Malicious process execution |
| 3 | Network Connection | C2 communication |
| 10 | Process Access | Credential dumping (LSASS) |
| 11 | File Created | Dropper/payload detection |
| 13 | Registry Modified | Persistence detection |
| 22 | DNS Query | C2 domain detection |

---

## 📝 Sample Sigma Rules

### Credential Dumping Detection
```yaml
title: Credential Dumping via LSASS Access
status: experimental
description: Detects suspicious access to LSASS process memory
logsource:
    product: windows
    category: process_access
detection:
    selection:
        TargetImage|endswith: '\lsass.exe'
        GrantedAccess|contains:
            - '0x1010'
            - '0x1410'
            - '0x147a'
    condition: selection
falsepositives:
    - Legitimate security tools
level: high
tags:
    - attack.credential_access
    - attack.t1003.001
```

### Defense Evasion — Defender Disabled
```yaml
title: Windows Defender Real-time Protection Disabled
status: stable
description: Detects disabling of Windows Defender real-time protection
logsource:
    product: windows
    service: windefend
detection:
    selection:
        EventID: 5001
    condition: selection
falsepositives:
    - Legitimate admin activity
level: high
tags:
    - attack.defense_evasion
    - attack.t1562.001
```

---

## 🎯 MITRE ATT&CK Coverage

```
INITIAL ACCESS    EXECUTION         PERSISTENCE       PRIVILEGE ESC
──────────────    ─────────────     ───────────────   ─────────────
T1566 Phishing    T1059 PowerShell  T1547 Registry    T1068 Exploit
                  T1059 CMD         T1053 Sched Task

DEFENSE EVASION   CREDENTIAL ACC    DISCOVERY         LATERAL MOV
───────────────   ──────────────    ─────────────     ───────────
T1562 Impair Def  T1003 OS Cred     T1082 Sys Info    T1021 Remote
T1070 Indicator   T1558 Kerberos    T1083 File Enum   Services

COLLECTION        EXFILTRATION      COMMAND & CTRL
──────────────    ────────────────  ──────────────
T1005 Local Data  T1041 C2 Channel  T1071 App Layer
T1025 Removable   T1048 Alt Proto   T1095 Non-App
```

---

## 📸 Screenshots

> Screenshots from the lab available in `/screenshots` folder:
> - Wazuh dashboard with live alerts
> - MITRE ATT&CK technique mapping
> - Caldera operation execution
> - Sysmon event analysis

---

## 💡 Skills Demonstrated

- ✅ **SIEM Deployment** — Wazuh all-in-one installation and configuration
- ✅ **Endpoint Detection** — Sysmon deployment with SwiftOnSecurity config
- ✅ **Threat Simulation** — MITRE Caldera APT simulation via Docker
- ✅ **Log Analysis** — OpenSearch/Elastic-based log investigation
- ✅ **MITRE ATT&CK** — Practical technique mapping and detection
- ✅ **Detection Engineering** — Custom Sigma rule writing
- ✅ **Network Configuration** — Bridged adapter multi-VM networking
- ✅ **Linux Administration** — Ubuntu server management
- ✅ **Windows Security** — Event log collection, PowerShell logging
- ✅ **Docker** — Containerized application deployment

---

## 🗂️ Repository Structure

```
📁 SOC-Home-Lab/
├── 📄 README.md
├── 📁 screenshots/
│   ├── wazuh-dashboard.png
│   ├── mitre-attack-map.png
│   ├── caldera-operation.png
│   └── alert-analysis.png
├── 📁 sigma-rules/
│   ├── credential-dumping.yml
│   ├── defender-disabled.yml
│   ├── lateral-movement.yml
│   └── persistence-registry.yml
├── 📁 configs/
│   ├── ossec.conf
│   └── sysmonconfig.xml
└── 📁 docs/
    └── lab-setup-guide.md
```

---

## 🚀 What's Next

- [ ] Simulate APT36 (Transparent Tribe) — India-targeted attacks
- [ ] Integrate TheHive for case management
- [ ] Add Atomic Red Team for more TTP coverage
- [ ] Write detection rules for APT29 techniques
- [ ] Deploy Microsoft Sentinel for cloud SIEM comparison
- [ ] Add network IDS with Suricata

---

## 👤 Author

**Manjot Singh**
- 🎓 BCA Student — Chandigarh University (2024-2027)
- 💼 Fresher SOC Analyst & Cybersecurity Consultant
- 🏆 TryHackMe Top 1% Global

[![YouTube](https://img.shields.io/badge/YouTube-@CYBERSECURITY--c7f-FF0000?style=flat&logo=youtube)](https://youtu.be/rJzGhhBEIxM)
[![GitHub](https://img.shields.io/badge/GitHub-Manjotsingh12--cyber-181717?style=flat&logo=github)](https://github.com/Manjotsingh12-cyber)

---

## 📜 Disclaimer

> This lab is built for **educational purposes only**. All attacks are performed in an isolated virtual environment. Never use these techniques on systems you don't own or have explicit permission to test.

---

<div align="center">

⭐ **Star this repo if it helped you build your own SOC lab!** ⭐

[![YouTube](https://img.shields.io/badge/▶_Watch_Full_Walkthrough-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/rJzGhhBEIxM)

</div
