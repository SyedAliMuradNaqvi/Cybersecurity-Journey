# 🛡️ Cybersecurity Journey Portfolio

Welcome to my cybersecurity repository. This portfolio documents my theoretical knowledge, practical skills, and hands-on laboratory exercises in infrastructure configuration, vulnerability identification, and defensive security.

---

## 👤 About This Portfolio
My name is **Syed Ali Murad Abbas**, and this repository serves as the definitive engineering journal for my transition into the cybersecurity sector. 

Rather than focusing solely on theoretical models, this portfolio stands as a practical testament to my hands-on configuration skills. Every directory represents fully validated labs developed through rigorous technical instruction at **Corvit Systems**, supplemented by advanced global security governance frameworks from **Columbia Engineering**.

### 🎯 Key Objectives
*   **Infrastructure Mastery:** Architecting, routing, and securing local and enterprise subnetworks.
*   **Defensive Alignment:** Building structural network baselines to effectively identify and mitigate systemic vulnerabilities.
*   **Emerging Threat Governance:** Aligning enterprise infrastructure with modern risk management, compliance architectures, secure orchestration protocols (MCP, A2A), and OWASP validation ledgers.
*   **Verifiable Execution:** Maintaining accessible, production-grade documentation alongside functional Cisco simulation archives.

---

## 🗺️ Portfolio Architecture & Modules

### 🌐 [Track 01: Network Engineering](./Network%20Engineering/)
Focuses on core infrastructure routing, switching environments, and automated enterprise network security services.

| Module / Category | Lab | Focus & Key Technologies |
| :--- | :--- | :--- |
| **🛠️ Core Routing & Infrastructure Fundamentals** | [Lab 01](./Network%20Engineering/01-static-routing-2r/) | Static Routing (Two Routers, Class B/C path mappings) |
| | [Lab 02](./Network%20Engineering/02-router-dhcp-server/) | Router as a DHCP Server (Dynamic IP distribution) |
| | [Lab 03](./Network%20Engineering/03-wlc-wireless-lan/) | Centralized WLAN Architecture (Cisco 2504 WLC, WPA2-PSK) |
| | [Lab 04](./Network%20Engineering/04-static-routing-3r/) | Advanced Static Routing (Three Routers, Multi-hop transit) |
| | [Lab 05](./Network%20Engineering/05-rip-routing-3r/) | Dynamic Routing via RIP (Autonomous topology discovery) |
| | [Lab 06](./Network%20Engineering/06-ospf-routing-3r/) | Single-Area OSPF (Process 1, Area 1 link-state distribution) |
| | [Lab 07](./Network%20Engineering/07-multi-area-ospf-3r/) | Multi-Area OSPF (Hierarchical backbone Area 0 boundaries) |
| | [Lab 08](./Network%20Engineering/08-ospf-dr-bdr-election/) | OSPF DR/BDR Tuning (Interface weights, process resets) |
| **🛡️ Network Layer Firewalls & Perimeter Security** | [Lab 09](./Network%20Engineering/09-standard-extended-acls/) | Network Layer Firewalls (Standard & Extended ACLs, Port 23 blocks) |
| | [Lab 10](./Network%20Engineering/10-static-dynamic-nat-pat/) | Edge Perimeter Hardening (Static & Dynamic NAT / PAT address masking) |
| | [Lab 11](./Network%20Engineering/11-hsrp-gateway-redundancy/) | High-Availability Gateway Security (Hot Standby Router Protocol, multi-homed active/standby clusters, virtual IP mapping perimeters, preemptive path recovery controls) |
| **🔌 Layer-2 Switching Security & Loop Optimization** | [Lab 12](./Network%20Engineering/12-vlan-segmentation-portfast/) | Layer-2 Switching Security (VLAN broadcast containment, rapid STP PortFast) |
| | [Lab 13](./Network%20Engineering/13-inter-vlan-routing-3560/) | Layer-3 Switching Security (Inter-VLAN SVI routing, multi-zone core segment isolation) |
| | [Lab 14](./Network%20Engineering/14-vlan-trunking-3560/) | Layer-2 Core Security (Hierarchical 802.1Q trunk encapsulation, backbone multiplexing) |
| | [Lab 15](./Network%20Engineering/15-port-security-hardening/) | Layer-2 Access Hardening (Port Security, Global interface purge baseline, Static manual MAC white-listing, Error-disabled cache clear recovery, PortFast access acceleration) |
| | [Lab 16](./Network%20Engineering/16-rapid-stp-priority-tuning/) | Layer-2 Path Engineering (IEEE 802.1w Rapid STP migration, bridge priority tuning, port priority manipulation, custom cost path selection) |
| | [Lab 17](./Network%20Engineering/17-vtp-domain-hardening/) | Layer-2 Infrastructure Hardening (Centralized VTP database automation, role constraints, MD5 domain authentication, transparent boundary sandboxing) |
| | [Lab 18](./Network%20Engineering/18-etherchannel-link-aggregation/) | High-Availability Link Aggregation via EtherChannel (LACP/PAgP bundling, load balancing, logical bundle isolation) |
| **🌐 Next-Generation Routing Architecture** | [Lab 19](./Network%20Engineering/19-ipv6-static-routing-multi-hop/) | Next-Generation Transit Mappings (IPv6 Unicast Routing activation, multi-hop static paths) |
| **🇨🇳 Multi-Vendor Enterprise Integration (Huawei VRP)** | [Lab 20](./Network%20Engineering/20-huawei-vrp-routing-fundamentals/) | Huawei Versatile Routing Platform (VRP architecture, system-view navigation, multi-vendor CLI translation) |
| **🛡️ Administrative Plane Hardening & Access Control** | [Lab 21](./Network%20Engineering/21-privilege-levels-rbac-hardening/) | Infrastructure Access Control (Role-Based Access Control, custom localized privilege level boundaries, command-set parsing restrictions, line authorization mappings) |
| **🛡️ Practical Engineering Assessments** | [Test Lab 01](./Network%20Engineering/Test-lab-01/) | **Comprehensive Mid-Term Examination (Review of Labs 01-20)**: Full integration assessment combining WLC wireless layout, OSPF multi-node backbone core, dynamic NAT/PAT, HSRP gateway resiliency, Router-on-a-Stick subinterfaces, and hardened access layer port security profiles. |

### 🐧 [Track 02: Linux & Systems Security](./Linux-Systems-Security/)
Focuses on enterprise OS architecture, hypervisor-isolated environments, user access boundaries, and command-line forensics.

| Module / Category | Lab | Focus & Key Technologies |
| :--- | :--- | :--- |
| **🛠️ Core System Architecture & Provisioning** | [Lab 01](./Linux-Systems-Security/01-rocky-linux-provisioning/) | Secure OS Provisioning & Baseline Navigation (Rocky Linux, VMware Workstation Pro, VMnet1 Host-Only Isolation, Identity parsing, Privilege boundaries) |
| | [Lab 02](./Linux-Systems-Security/02-user-privilege-enforcement/) | *Upcoming* (User management, Sudoers configuration, Least Privilege compliance) |

*   **Track 03: Ethical Hacking & Defensive Labs *(Placeholder)***: Covers penetration testing, Wireshark traffic analysis, and firewall rules.

### 🤖 [Track 04: AI Cybersecurity & Governance — Columbia University](./AI-Cybersecurity-Governance/)
Strategic study notes, framework mappings, and case evaluations aligning enterprise network security with emerging artificial intelligence risk criteria.

| Resource Module / Case Study | Target Blueprint / File | Focus & Applied Frameworks |
| :--- | :--- | :--- |
| **🛡️ Module 1** | [Cybersecurity Primer & Mega-Breach Patterns](./AI-Cybersecurity-Governance/01-cybersecurity-primer-and-mega-breaches.md) | Managerial vs. technical root causes, supply chain attacks (Target, SolarWinds), authentication failures (JPM Chase, Colonial Pipeline), nation-states, and double-extortion ransomware. |
| **🧠 Module 2** | [AI Primer: Foundations, Capabilities, & Risks](./AI-Cybersecurity-Governance/02-ai-primer-capabilities-and-risks.md) | AI history milestones, technical architecture of neural networks, activation function profiles (Step, Sigmoid, tanh, ReLU), backpropagation loops, and threat modeling the AI Pyramid. |
| **⚡ Module 3** | [Multimodal GenAI & Agentic AI Attack Surfaces](./AI-Cybersecurity-Governance/03-multimodal-genai-and-agentic-risks.md) | Multimodal media threats, deepfakes, chronological analysis of LLM hallucinations (2022-2024), physical adversarial exploits (STOP sign anomaly), Anthropic MCP, and Google A2A protocol suites. |
| **🤖 Module 4** | [Agentic AI Risks, Jailbreaks, & Injection Exploits](./AI-Cybersecurity-Governance/04-agentic-ai-risks-jailbreaks-and-injections.md) | OWASP Agentic Top 10 vulnerabilities, Shadow AI audits, AI-BOM asset configuration ledgers, ArtPrompt ASCII art obfuscation, payload splitting, and direct vs. downstream indirect prompt injection vectors. |
| **🏆 Applied Project** | [Applied Case Study: Scenario-Based AI Threat Assessment](./AI-Cybersecurity-Governance/optional-scenario-threat-assessment.md) | Cross-scenario modeling and control blueprinting across three core architecture environments: Retail Banking Chatbots, Autonomous MCP Inbox Agents, and Shadow AI Corporate Wire Transfers. |
| **⚔️ Module 5** | [Intellectual Property Theft & AI-Orchestrated Attacks](./AI-Cybersecurity-Governance/05-intellectual-property-theft-and-ai-attacks.md) | Model extraction (Carlini, Shamir), distillation loops, ChatGPT breach, Salesforce ForcedLeak/PipeLeak forensics, deepfaked financial engineering ($25M Arup hack), Claude Mythos, and Google Big Sleep. |
| **📜 Module 6** | [AI Governance, Regulations, & Compliance Frameworks](./AI-Cybersecurity-Governance/06-ai-governance-and-regulation.md) | ISO 42001, Google SAIF, CoSAI standardizations, BIML-78 / LLM-81 black-box threat analysis, AIUC-1 agent certifications, FTC disclosures, EU AI Act risk structures, and training data transparency laws. |

---

## 💻 Primary Technical Toolkit
*   **Emulation, OS & Tools:** Cisco Packet Tracer, Huawei eNSP, Cisco IOS CLI, Huawei VRP CLI
*   **Incident & Algorithmic Risk Frameworks:** Post-Incident Profiling, Technical vs. Managerial Root Cause Analysis, Double-Extortion Ransomware Mitigation, Supply Chain Threat Models, Neural Network Mathematical Analysis, The Pyramid of AI Capability Mapping, Model Context Protocol (MCP) Topology, Agent-to-Agent (A2A) Interface Control, OWASP Agentic Top 10 Vulnerability Mapping, AI Bill of Materials (AI-BOM) Architecture Tracking, ISO 42001 Management Architecture, Google SAIF Risk Component Modeling.

*    Methodologies: Routing Design, Access Control Lists (ACLs), Network Address Translation (NAT/PAT), VLAN Segmentation, Inter-VLAN Subinterface Routing, 802.1Q Trunking, Port Security Controls, Rapid STP (RSTP), VLAN Trunking Protocol (VTP) Hardening, Hot Standby Router Protocol (HSRP), EtherChannel Link Aggregation, IPv6 Unicast Routing, Role-Based Access Control (RBAC), Forensic Kill-Chain Isolation, Network-Layer Incident Remediation, AI Pipeline Data Poisoning/Exfiltration Perimeter Defense, Human-in-the-Loop (HITL) Policy Enforcement, Orchestration Daemon Subnet Isolation, Shadow AI Network Traffic Fingerprinting, Multi-Agent Blast Radius Segregation, Trust-Boundary Validation Modeling, Compliance Auditing Baselines.

     "Security is a journey, not a destination.”
