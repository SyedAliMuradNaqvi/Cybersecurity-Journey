# 🎓 Track 05: Harvard CS50 Introduction to Cybersecurity

This directory indexes my implementation files, programmatic laboratory scripts, and conceptual blueprints for Harvard University's CS50 Cybersecurity curriculum. The primary engineering focus centers on balancing adversarial risk/reward metrics against user cost/benefit constraints.

## 🗂️ Lab Index & Module Manual

### 🔐 Module 00: Securing Accounts
*   **Directory Location:** `./00-accounts/`
*   **What to Put in This Module:**
    *   `notes.md`: Summaries exploring the usability vs. security trade-off curve. Outline NIST SP 800-63B guidelines, focusing on character length over complexity, Unicode support, and eliminating arbitrary periodic password resets.
    *   `mfa-architecture.puml`: PlantUML or sequence diagrams tracking Multi-Factor Authentication workflows (Knowledge vs. Possession vs. Inherence), TOTP generation mechanisms, and WebAuthn asymmetric passkey registrations.
    *   `brute-force-calculator.py`: A Python script calculating the geometric growth of password spaces to map out dictionary and credential stuffing vulnerability windows.

### 💾 Module 01: Securing Data
*   **Directory Location:** `./01-data/`
*   **What to Put in This Module:**
    *   `hashing_lab.py`: Python code demonstrating one-way cryptographic hash functions (SHA-256) versus basic checksums. Implement manual salting strings to demonstrate protection against Rainbow Table lookups.
    *   `asymmetric_crypto.py`: A script generating RSA Public/Private key pairs that programmatically signs a payload with a private key and verifies it using the corresponding public key.
    *   `forensics_notes.md`: Analysis of secure data destruction techniques (overwriting disk sectors with zero patterns vs. simple file link deletion), Full-Disk Encryption (FDE), and data recovery challenges during ransomware incidents.

### 🌐 Module 02: Securing Networks
*   **Directory Location:** `./02-networks/`
*   **What to Put in This Module:**
    *   `packet_capture_analysis.md`: Structural breakdowns using Wireshark and Nmap output logs. Contrast the explicit differences between raw HTTP plaintext and TLS/HTTPS encrypted-in-transit transactions.
    *   `firewall_rules.sh`: Mock iptables or configuration scripts demonstrating the transition from open ports to strict, perimeter-hardened proxies and stateful firewalls.
    *   `ddos_mitigation_plan.md`: A standard operating procedure mapping out how to identify, trace, and dynamically mitigate Botnet/DDoS volumetric spikes.

### 🛡️ Module 03: Defensive Security
*   **Directory Location:** `./03-defensive/`
*   **What to Put in This Module:**
    *   `risk_matrix.xlsx` / `risk_assessment.md`: Threat matrices analyzing company assets using the CIA Triad (Confidentiality, Integrity, Availability) and mapping out Defense-In-Depth layers.
    *   `incident_response.md`: Step-by-step incident response playbook evaluating real-world inspired breach scenarios, phishing vectors, and patch management update policies.

### 💻 Module 04: Securing Software
*   **Directory Location:** `./04-software/`
*   **What to Put in This Module:**
    *   `vulnerable.c` / `patched.c`: A code demonstration of a classic Buffer Overflow bug (e.g., using `strcpy` without checking array boundaries) side-by-side with its secure, bounds-checked solution.
    *   `sqli_lab.py`: A Python/SQL script running an unescaped database query that is easily bypassed with a `' OR '1'='1` string injection, paired with a remediated version utilizing Parameterized Queries.
    *   `code_audit_checklist.md`: A manual code inspection baseline targeting input parsing flaws, error leaking, and execution privilege tracking.

### 🍪 Module 05: Securing Privacy
*   **Directory Location:** `./05-privacy/`
*   **What to Put in This Module:**
    *   `web_session_audit.md`: Analysis of web browser storage mechanisms—tracking cookies, session token management, and information leakage inside private browsing modes.
    *   `anonymization_lab.md`: Diagrams mapping network traffic routing through single-hop VPN tunnels versus multi-hop Tor onion routing nodes, focusing on data de-identification limits.

### 🚀 Capstone: CS50 Cybersecurity Final Project
*   **Directory Location:** `./final-project/`
*   **What to Put in This Module:**
    *   `project_source_code/`: Your complete, production-grade security asset (e.g., an automated log analysis script, an end-to-end encrypted tool, or a hardened network backup script).
    *   `README.md`: Exhaustive technical installation guides, functional scope overviews, and architecture maps explaining the direct security problems your project solves.
