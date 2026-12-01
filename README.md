# 🛡️ Cybersecurity Journey Portfolio

Welcome to my cybersecurity repository. This portfolio documents my theoretical knowledge, practical skills, and hands-on laboratory exercises in infrastructure configuration, vulnerability identification, and defensive security.

---

### 👤 About This Portfolio
My name is **Syed Ali Murad Abbas**, and this repository serves as the definitive engineering journal for my transition into the cybersecurity sector. 

Rather than focusing solely on theoretical models, this portfolio stands as a practical testament to my hands-on configuration skills. Every directory represents fully validated labs developed through rigorous technical instruction at **Corvit Systems**, supplemented by advanced global security governance frameworks from **Columbia Engineering**, and core computer science security fundamentals from **Harvard University**.

#### 🎯 Key Objectives
*   **Infrastructure Mastery:** Architecting, routing, and securing local and enterprise subnetworks.
*   **Defensive Alignment:** Building structural network baselines to effectively identify and mitigate systemic vulnerabilities.
*   **Emerging Threat Governance:** Aligning enterprise infrastructure with modern risk management, compliance architectures, secure orchestration protocols (MCP, A2A), and OWASP validation ledgers.
*   **Academic & Programmatic Foundations:** Evaluating risk profiles against usability trade-offs, defensive layers, and secure code implementation.

---

### 🗺️ Portfolio Architecture & Modules

#### 🌐 [Track 01: Network Engineering](./Network%20Engineering/)
Focuses on core infrastructure routing, switching environments, and automated enterprise network security services.

| Module / Category | Lab | Focus & Key Technologies |
| :--- | :--- | :--- |
| **🛠️ Core Routing & Infrastructure Fundamentals** | [Lab 01-08](./Network%20Engineering/) | Static & Dynamic Routing (OSPF, RIP), WLAN Architecture, DHCP |
| **🛡️ Network Layer Firewalls & Perimeter Security** | [Lab 09-11](./Network%20Engineering/) | Standard & Extended ACLs, Static/Dynamic NAT, PAT, HSRP Redundancy |
| **🔌 Layer-2 Switching Security & Loop Optimization** | [Lab 12-18](./Network%20Engineering/) | VLAN, RSTP Tuning, Inter-VLAN SVI, Port Security Hardening, VTP, LACP |
| **🌐 Next-Generation Routing Architecture** | [Lab 19-21 + Test](./Network%20Engineering/) | IPv6 Transit Mappings, Huawei VRP CLI, Privilege Levels RBAC, Integrated Exams |

#### 🐧 [Track 02: Linux & Systems Security](./Linux-Systems-Security/)
Focuses on enterprise OS architecture, hypervisor-isolated environments, user access boundaries, and command-line forensics.

| Module / Category | Lab | Focus & Key Technologies |
| :--- | :--- | :--- |
| **🛠️ Core System Architecture & Provisioning** | [Lab 01](./Linux-Systems-Security/01-rocky-linux-provisioning/) | Rocky Linux deployment, hypervisor-isolated network sandboxing (`VMnet1`), shell metadata prompt parsing (`PS1`), filesystem hierarchy impact scoring (`/etc` vs `/usr`), configuration files manipulation (`hostnamectl`, `nano`), absolute/relative navigation boundaries (`pwd`, `cd`), terminal utilities (`clear`, `echo`), batch folder provisioning (`mkdir`), metadata auditing matrices (`ls -ld`), data stream migrations (`cp`, `mv`, `rm`), topology layout parsing (`tree`), and modal command state operations using terminal text editors (`vi`), plus recursive directory replication and purging (`cp -r`, `rm -rf`), hidden node enumeration (`ls -a`), nested parent-child allocation (`mkdir -p`, `ls -R`), brace expansion batch generation, wildcard bulk extraction, file content stream inspection (`cat`, `more`, `head`, `tail`, `nl`), and pattern matching with content measurement (`grep`, `wc`), validated through a hands-on scratch-directory case study. |
| **⚙️ Command Operators & Workflow Control** | [Lab 02](./Linux-Systems-Security/02-command-operators/) | Output and append redirection (`>`, `>>`), command separators (`;`), pipes (`\|`), logical OR backup fallbacks (`\|\|`), logical AND conditional chaining (`&&`) for deployment pipelines and workflows |
| **🔐 User Privilege Enforcement** | [Lab 03](./Linux-Systems-Security/03-user-privilege-enforcement/) | User types and UID ranges, account lifecycle and expiry policies (`useradd`, `usermod`, `chage`, `userdel`), primary and secondary group management, shell-based login control (`nologin`), Least Privilege enforcement through file permissions (`chmod`) and ACL-based exceptions (`setfacl`, `getfacl`) |
| **🗄️ Backup & Compression** | [Lab 04](./Linux-Systems-Security/04-backup-compression/) | Backup strategy (3-2-1 rule) and disaster recovery concepts, archive creation and extraction (`tar`), bzip2 and gzip compression, file size verification (`du -h`) |
| **⏰ Scheduling System Tasks** | [Lab 05](./Linux-Systems-Security/05-task-scheduling-cron/) | Cron-based task automation (`crontab`), five-field schedule syntax, scheduled `tar` backups, and recurring reboot schedules |
| **💽 Disk Management** | [Lab 06](./Linux-Systems-Security/06-disk-management/) | Disk and partition management (`fdisk`, `lsblk`), file system creation (`ext4`, `xfs`), mounting, and persistent mounts through `/etc/fstab` |
| **🧩 Logical Volume Management** | [Lab 07](./Linux-Systems-Security/07-logical-volume-management/) | LVM storage pooling (physical volumes, volume groups, logical volumes), online volume extension (`lvextend`, `xfs_growfs`), and multi-disk expansion with `vgextend` |
| **🔁 Swap Space** | [Lab 08](./Linux-Systems-Security/08-swap-space/) | Swap space concepts, swap partition creation and activation (`mkswap`, `swapon`), memory and swap monitoring (`free -m`), and adding swap capacity |
| **🧠 Kernel & Modules** | [Lab 09](./Linux-Systems-Security/09-kernel-modules/) | Kernel release and file locations, kernel module management (`lsmod`, `modinfo`, `rmmod`, `modprobe`), and a network driver removal and reload test |
| **🔍 Finding Files** | [Lab 10](./Linux-Systems-Security/10-find-locate/) | File searching with `find` and `locate`, database updates with `updatedb`, and `find` filters for name, type, size, and owner |
| **📈 Performance Management** | [Lab 11](./Linux-Systems-Security/11-performance-management/) | Process monitoring and termination (`top`, `htop`, `pgrep`, `kill`, `pkill`), network monitoring (`iftop`, `nload`), system activity reporting (`sar`, `sysstat`), and storage and memory monitoring (`iostat`, `atop`, `vmstat`, `uptime`) |
| **🌐 Network Management** | [Lab 12](./Linux-Systems-Security/12-network-management/) | Static and DHCP addressing, interface configuration with `nmcli`, connectivity testing with `ping`, and secure remote access over SSH |
| **📦 Package Management** | [Lab 13](./Linux-Systems-Security/13-package-management/) | Package management concepts and a comparison of `rpm`, `yum`, and `dnf`, package queries and removal with `rpm`, package downloads with `yum`, dependency handling, and installation with `yum` and `dnf` |

#### 🤖 [Track 03: AI Cybersecurity & Governance — Columbia University](./AI-Cybersecurity-Governance/)
Strategic study notes, framework mappings, and case evaluations aligning enterprise network security with emerging artificial intelligence risk criteria.

| Resource Module / Case Study | Target Blueprint | Focus & Applied Frameworks |
| :--- | :--- | :--- |
| **🧠 Algorithmic Attack Surfaces** | [Modules 1-4](./AI-Cybersecurity-Governance/) | Root Cause Analysis, Neural Network Threats, Agentic AI Risks, OWASP Top 10 |
| **⚔️ Systemic Risk & Controls** | [Modules 5-6 + Project](./AI-Cybersecurity-Governance/) | IP Theft, Model Extraction, Financial Deepfakes, ISO 42001, Google SAIF |

#### 🎓 [Track 04: Introduction to Cybersecurity — Harvard University (CS50)](./CS50-Cybersecurity/)
Programmatic threat analysis, application layer parsing, and cryptographic implementations exploring the trade-offs between relative security risk and system usability.

| Module / Category | Lab / Assignment | Focus & Key Technologies |
| :--- | :--- | :--- |
| **🔐 Module 00: Accounts** | [Assignment 0](./CS50-Cybersecurity/00-accounts/) | Authentication Engineering, Brute-Force Math, MFA, Passkeys, NIST SP 800-63B ✅ |
| **💾 Module 01: Data** | [Assignment 1](./CS50-Cybersecurity/01-data/) | Hashing (SHA-256), Salting, Asymmetric Key Pairs (RSA), Ransomware Forensics ✅ |
| **🖥️ Module 02: Systems** | [Assignment 2](./CS50-Cybersecurity/02-systems/) | Packet Inspection, Chrome DevTools, HTTP vs. HTTPS Plaintext Analysis, TLS Certificates, Session Hijacking, VPN Tunnel Topology, Port Blocking, Firewalls, CIA Triad Threat Matrices, Defense-In-Depth ✅ |
| **💻 Module 03: Software** | [Assignment 3](./CS50-Cybersecurity/03-software/) | Cross-Site Scripting (XSS), CSRF, Buffer Overflows, Input Validation, SQL Injection (SQLi), Parameterized Queries ✅ |
| **🍪 Module 04: Privacy** | [Assignment 4](./CS50-Cybersecurity/04-privacy/) | Cookie Auditing, Tracking & Anonymization Limits, Fingerprinting, DoH/DoT Encrypted DNS, Tor Onion Routing ✅ |
| **🚀 Capstone Report** | [Final Project](./CS50-Cybersecurity/final-project/) | Chick-fil-A Credential Stuffing Incident Analysis (June 2026), Account Takeover, MFA, Passkeys, Rate Limiting, Breached-Password Screening ✅ |

#### 🧪 [Track 05: TryHackMe — Cyber Security 101 Track](./TryHackMe-Cyber-Security-101/)
Hands-on labs from TryHackMe's Cyber Security 101 path, completed in an authorised environment and paired with the defensive lesson behind each technique.

| Module / Category | Lab | Focus & Key Technologies |
| :--- | :--- | :--- |
| **🚀 Module 01: Start Your Cyber Security Journey** | [Room 01+](./TryHackMe-Cyber-Security-101/01-start-your-cyber-security-journey/) | Offensive vs. Defensive Roles, Directory Enumeration (`dirb`), HTTP Status Codes, URL Manipulation, Broken Access Control, Admin Authentication 🔄 |

---

### 💻 Primary Technical Toolkit
*   **Platforms & Tools:** Cisco Packet Tracer, Huawei eNSP, Cisco IOS CLI, Huawei VRP CLI, VMware Workstation Pro, Rocky Linux, Python, SQL, C, Chrome DevTools.
*   **Frameworks & Standards:** NIST SP 800-63B, OWASP Agentic Top 10, ISO 42001, Google SAIF, CIA Triad, Defense-in-Depth, Model Context Protocol (MCP), Agent-to-Agent (A2A).
*   **Network Engineering:** Routing design (OSPF, RIP), ACLs, NAT/PAT, VLAN segmentation, inter-VLAN routing, 802.1Q trunking, port security, RSTP, VTP hardening, HSRP, EtherChannel, IPv6 routing, RBAC.
*   **Linux & Systems Administration:** Filesystem navigation, file and directory management, text editing, command operators and pipelines, user and group management, file permission enforcement, backup and compression, task scheduling with cron, disk management, logical volume management, swap space, kernel modules, file searching, performance monitoring, network management, package management.
*   **Incident Response & AI Security:** Forensic kill-chain isolation, network-layer incident remediation, AI pipeline poisoning and exfiltration defense, human-in-the-loop (HITL) policy enforcement, orchestration subnet isolation, shadow AI traffic fingerprinting, multi-agent blast radius segregation, trust-boundary validation, compliance auditing baselines.
*   **Application & Cryptographic Security:** Threat matrix risk-usability balancing, parameterized query defenses, secure bounds checking, password-space brute-force modeling, cryptographic hashing and salting.
*   **Hands-On Security Labs (TryHackMe):** TryHackMe OS, `dirb`, web content discovery, forced browsing, access control validation, offensive vs. defensive security mindsets.

     "Security is a journey, not a destination.”
