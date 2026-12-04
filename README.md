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
| **🛠️ Core System Architecture & Command Line** | [Lab 01-02](./Linux-Systems-Security/) | Rocky Linux deployment, hypervisor-isolated sandboxing (`VMnet1`), filesystem hierarchy, navigation and file management, text editing (`vi`), content inspection and pattern matching (`cat`, `grep`, `wc`), redirection, pipes, and logical operators (`&&`, `\|\|`) |
| **🔐 Access Control, Backup & Automation** | [Lab 03-05](./Linux-Systems-Security/) | User and group management, UID ranges, account expiry (`chage`, `nologin`), Least Privilege with `chmod` and ACLs (`setfacl`), 3-2-1 backup strategy, `tar` with bzip2 and gzip compression, cron scheduling |
| **💽 Storage & Memory Management** | [Lab 06-08](./Linux-Systems-Security/) | Partitioning (`fdisk`, `lsblk`), `ext4` and `xfs` file systems, persistent mounts (`/etc/fstab`), LVM (`lvextend`, `vgextend`, `xfs_growfs`), swap space (`mkswap`, `swapon`) |
| **🧰 System Operations & Administration** | [Lab 09-14](./Linux-Systems-Security/) | Kernel modules (`lsmod`, `modprobe`), `find` and `locate`, performance monitoring (`top`, `htop`, `sar`, `iostat`), network management (`nmcli`, SSH), package management (`rpm`, `yum`, `dnf`), shell scripting (variables, user input, `if` conditions, `for` loops) |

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
| **🔐 Accounts & Data Security** | [Modules 00-01](./CS50-Cybersecurity/) | Authentication Engineering, Brute-Force Math, MFA, Passkeys, NIST SP 800-63B, Hashing, Salting, Asymmetric Key Pairs (RSA), Ransomware Forensics ✅ |
| **🖥️ Systems & Software Security** | [Modules 02-03](./CS50-Cybersecurity/) | Packet Inspection, HTTP vs. HTTPS, TLS Certificates, Session Hijacking, VPN, Firewalls, Defense-In-Depth, XSS, CSRF, SQL Injection (SQLi), Buffer Overflows, Parameterized Queries ✅ |
| **🍪 Privacy & Capstone Report** | [Module 04 + Final Project](./CS50-Cybersecurity/) | Cookie Auditing, Fingerprinting, DoH/DoT Encrypted DNS, Tor Onion Routing, Chick-fil-A Credential Stuffing Incident Analysis (June 2026) ✅ |

---

### 💻 Primary Technical Toolkit
*   **Platforms & Tools:** Cisco Packet Tracer, Huawei eNSP, Cisco IOS CLI, Huawei VRP CLI, VMware Workstation Pro, Rocky Linux, Python, SQL, C, Chrome DevTools.
*   **Frameworks & Standards:** NIST SP 800-63B, OWASP Agentic Top 10, ISO 42001, Google SAIF, CIA Triad, Defense-in-Depth, Model Context Protocol (MCP), Agent-to-Agent (A2A).
*   **Network Engineering:** Routing design (OSPF, RIP), ACLs, NAT/PAT, VLAN segmentation, inter-VLAN routing, 802.1Q trunking, port security, RSTP, VTP hardening, HSRP, EtherChannel, IPv6 routing, RBAC.
*   **Linux & Systems Administration:** Filesystem navigation, file and directory management, text editing, command operators and pipelines, user and group management, file permission enforcement, backup and compression, task scheduling with cron, disk management, logical volume management, swap space, kernel modules, file searching, performance monitoring, network management, package management, shell scripting.
*   **Incident Response & AI Security:** Forensic kill-chain isolation, network-layer incident remediation, AI pipeline poisoning and exfiltration defense, human-in-the-loop (HITL) policy enforcement, orchestration subnet isolation, shadow AI traffic fingerprinting, multi-agent blast radius segregation, trust-boundary validation, compliance auditing baselines.
*   **Application & Cryptographic Security:** Threat matrix risk-usability balancing, parameterized query defenses, secure bounds checking, password-space brute-force modeling, cryptographic hashing and salting.

     "Security is a journey, not a destination.”
