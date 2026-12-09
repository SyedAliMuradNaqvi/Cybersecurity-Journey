# 🛡️ Cybersecurity Journey Portfolio

Welcome to my cybersecurity portfolio. It documents my hands-on networking and Linux administration labs, together with coursework in cybersecurity fundamentals and security governance.

---

### 👤 About This Portfolio
My name is **Syed Ali Murad Abbas**. This repository documents my training as I build a career in cybersecurity and IT infrastructure.

The hands-on labs come from instructor-led training at **Corvit Systems** (CCNA networking and Linux administration). The coursework tracks come from **Columbia University** (AI cybersecurity and governance) and **Harvard University** (CS50's Introduction to Cybersecurity).Tracks 01 and 02 contain hands-on labs. Tracks 03 and 04 are theory coursework.

#### 🎯 Key Objectives
*   **Networking:** Configure and secure routed and switched networks using routing, VLANs, ACLs, and NAT.
*   **Linux Administration:** Manage users, storage, networking, and automation on Rocky Linux.
*   **Security Fundamentals:** Understand accounts, cryptography, network and software threats, and privacy risks.
*   **Governance:** Understand how frameworks such as NIST, OWASP, and ISO 42001 guide security and AI risk management.

---

### 🗺️ Portfolio Architecture & Modules

#### 🌐 [Track 01: Network Engineering](./Network%20Engineering/)
Focuses on routing, switching, and network security fundamentals, including ACLs, NAT, and port security.

| Module / Category | Lab | Focus & Key Technologies |
| :--- | :--- | :--- |
| **🛠️ Core Routing & Infrastructure Fundamentals** | [Lab 01-08](./Network%20Engineering/) | Static & Dynamic Routing (OSPF, RIP), WLAN Architecture, DHCP |
| **🛡️ Network Layer Firewalls & Perimeter Security** | [Lab 09-11](./Network%20Engineering/) | Standard & Extended ACLs, Static/Dynamic NAT, PAT, HSRP Redundancy |
| **🔌 Layer-2 Switching Security & Loop Optimization** | [Lab 12-18](./Network%20Engineering/) | VLAN, RSTP Tuning, Inter-VLAN SVI, Port Security Hardening, VTP, LACP |
| **🌐 IPv6, Huawei & Access Control** | [Lab 19-21 + Test](./Network%20Engineering/) | IPv6 Static Routing, Huawei VRP CLI, Privilege Levels RBAC, CCNA Mid-Term Practical Exam |

#### 🐧 [Track 02: Linux & Systems Security](./Linux-Systems-Security/)
Focuses on Linux system administration: file systems, users and permissions, storage, networking, and automation.

| Module / Category | Lab | Focus & Key Technologies |
| :--- | :--- | :--- |
| **🛠️ Core System Architecture & Command Line** | [Lab 01-02](./Linux-Systems-Security/) | Rocky Linux deployment, hypervisor-isolated sandboxing (`VMnet1`), filesystem hierarchy, navigation and file management, text editing (`vi`), content inspection and pattern matching (`cat`, `grep`, `wc`), redirection, pipes, and logical operators (`&&`, `\|\|`) |
| **🔐 Access Control, Backup & Automation** | [Lab 03-05](./Linux-Systems-Security/) | User and group management, UID ranges, account expiry (`chage`, `nologin`), Least Privilege with `chmod` and ACLs (`setfacl`), 3-2-1 backup strategy, `tar` with bzip2 and gzip compression, cron scheduling |
| **💽 Storage & Memory Management** | [Lab 06-08](./Linux-Systems-Security/) | Partitioning (`fdisk`, `lsblk`), `ext4` and `xfs` file systems, persistent mounts (`/etc/fstab`), LVM (`lvextend`, `vgextend`, `xfs_growfs`), swap space (`mkswap`, `swapon`) |
| **🧰 System Operations & Administration** | [Labs 09-17](./Linux-Systems-Security/) | Kernel modules (`lsmod`, `modprobe`), `find` and `locate`, performance monitoring (`top`, `htop`, `sar`, `iostat`), network management (`nmcli`, SSH), package management (`rpm`, `yum`, `dnf`), shell scripting (variables, user input, `if` conditions, `for` loops), host security with firewalld and SELinux, Docker containers, sudo access control. |

#### 🤖 [Track 03: AI Cybersecurity & Governance — Columbia University](./AI-Cybersecurity-Governance/)
Study notes, framework mappings, and case evaluations on AI security risks and governance.

| Module / Category | Coursework | Key Concepts |
| :--- | :--- | :--- |
| **🧠 Algorithmic Attack Surfaces** | [Modules 1-4](./AI-Cybersecurity-Governance/) | Root Cause Analysis, Neural Network Threats, Agentic AI Risks, OWASP Agentic Top 10 |
| **⚔️ Systemic Risk & Controls** | [Modules 5-6 + Project](./AI-Cybersecurity-Governance/) | IP Theft, Model Extraction, Financial Deepfakes, ISO 42001, Google SAIF |

#### 🎓 [Track 04: Introduction to Cybersecurity — Harvard University (CS50)](./CS50-Cybersecurity/)
Coursework on securing accounts, data, systems, software, and privacy, including a final project analyzing a real-world breach.

| Module / Category | Assignment | Focus & Key Technologies |
| :--- | :--- | :--- |
| **🔐 Accounts & Data Security** | [Modules 00-01](./CS50-Cybersecurity/) | Authentication Engineering, Brute-Force Math, MFA, Passkeys, NIST SP 800-63B, Hashing, Salting, Asymmetric Key Pairs (RSA), Ransomware ✅ |
| **🖥️ Systems & Software Security** | [Modules 02-03](./CS50-Cybersecurity/) | Packet Sniffing, HTTP vs. HTTPS, TLS Certificates, Session Hijacking, VPN, Firewalls, Defense-In-Depth, XSS, CSRF, SQL Injection (SQLi), Buffer Overflows, Parameterized Queries ✅ |
| **🍪 Privacy & Capstone Report** | [Module 04 + Final Project](./CS50-Cybersecurity/) | Cookies and Tracking, Fingerprinting, DoH/DoT Encrypted DNS, Tor Onion Routing, Chick-fil-A Credential Stuffing Incident Analysis (June 2026) ✅ |

---

### 💻 Primary Technical Toolkit
*   **Networking:** Cisco Packet Tracer, Huawei eNSP, OSPF and RIP routing, VLANs and 802.1Q trunking, ACLs, NAT/PAT, RSTP, HSRP, EtherChannel, IPv6, port security.
*   **Linux & Systems Administration:** Rocky Linux, VMware Workstation Pro, user and permission management (including ACLs), disk and LVM management, cron scheduling, backup and compression, performance and network monitoring, package management, shell scripting., firewall and SELinux host security, Docker containers, sudo access control.
*   **Command Line & Tools:** Cisco IOS CLI, Huawei VRP CLI, Linux command line, Bash scripting.
*   **Security Knowledge (Coursework):** Authentication and MFA, cryptography (hashing, salting, public-key encryption), TLS/HTTPS, firewalls and VPNs, web application vulnerabilities (XSS, CSRF, SQL injection), privacy risks, and frameworks including NIST SP 800-63B, OWASP, ISO 42001, Google SAIF, CIA Triad, Defense-in-Depth, and AI risk governance (agentic AI, MCP, A2A).

     "Security is a journey, not a destination.”
