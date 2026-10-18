# 🏢 02: Enterprise Risk & Historical Breach Analysis

---
### 🛠️ Infrastructure & Portfolio Note
*This module serves as a **Post-Incident Forensic Network Audit** mapping the enterprise failures studied at Columbia Engineering back to the defensive configurations built in **Track 01**. It translates legacy corporate vulnerabilities into actionable infrastructure hardening strategies.*
---

## 🔍 Case Study 1: Target Corporation Data Breach
In one of the most infamous retail hacks in history, attackers exfiltrated over 40 million credit card records by infiltrating a third-party vendor portal.

### ⚔️ Breach Analysis & Kill Chain
1.  **Initial Compromise:** Attackers stole access credentials from a third-party HVAC (Heating, Ventilation, and Air Conditioning) vendor via a phishing email.
2.  **Perimeter Entry:** The stolen credentials allowed attackers onto a dedicated vendor portal hosted on Target's network.
3.  **Lateral Movement:** Because the vendor network was not isolated from the rest of the enterprise environment, the attackers moved freely across the network to compromise the Point-of-Sale (POS) server lanes.
4.  **Data Exfiltration:** Attackers installed malware on POS terminals, scraped credit card numbers from memory, and exfiltrated data through an internal staging server to external drop-sites.

### 🛡️ Network Engineering Remedies (Track 01 Alignment)
*   **Zero-Trust Layer-2 Network Segmentation:** Implementing strict isolation between the primary corporate LAN and third-party vendor access profiles using distinct VLAN boundaries (**Lab 12: VLAN Segmentation**).
*   **Infrastructure Access Control Boundaries:** Applying Extended Access Control Lists (ACLs) to block all lateral communication vectors between auxiliary systems (HVAC/Portals) and critical payment card zones (**Lab 09: Standard & Extended ACLs**).

---

## 🔍 Case Study 2: JP Morgan Chase Data Breach
A massive data breach exposed the account information of over 76 million households and 7 million small businesses through compromised administrative pathways.

### ⚔️ Breach Analysis & Kill Chain
1.  **Vulnerability Exploitation:** Attackers identified a zero-day vulnerability or unpatched flaw in an external web application server.
2.  **Administrative Plane Takeover:** Attackers leveraged this web compromise to gain root-level access to administrative network controls.
3.  **Authentication Failure:** The primary entry point was an overlooked legacy server where the IT department had failed to mandate Multi-Factor Authentication (MFA). A single stolen credential gave attackers access to the system.
4.  **Deep Infrastructure Access:** Moving with administrative privileges, the hackers compromised over 90 servers, tracking and harvesting sensitive client data for months.

### 🛡️ Network Engineering Remedies (Track 01 Alignment)
*   **Administrative Plane Hardening & RBAC:** Enforcing granular Role-Based Access Control limits and restriction baselines on all administrative terminals, ensuring command-set permissions are compartmentalized (**Lab 21: Privilege Levels & RBAC Hardening**).
*   **Next-Generation Perimeter Protections:** Utilizing advanced address masking, perimeter edge filtering, and strict stateful inspection policies to prevent unauthorized lateral hops between front-facing web servers and backend database zones (**Lab 10: Static & Dynamic NAT/PAT**).

---

## 📊 Summary of Infrastructure Takeaways
Legacy breaches prove that perimeter firewalls alone are insufficient. Modern security architectures require a **Defense-in-Depth** approach where the local switching and routing layers actively contain threats through segmentation, strict identity enforcement, and continuous traffic logging.

---
[⬅️ Back to Track 04 Index](./README.md) | [⬅️ Return to Master Portfolio](../README.md)
