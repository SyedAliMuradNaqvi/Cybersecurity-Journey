# 🏆 Scenario-Based AI Threat Assessment

---
### 🛠️ Practical Engineering Assignment
*This file documents my submission for the Optional Scenario-Based AI Threat Assessment at **Columbia Engineering**. It applies the GenAI threat catalog and approved risk-mitigation frameworks across three distinct enterprise business verticals.*
---

## 📋 1. Assessment Parameters & Threat Catalog
This assessment models system behavior across three enterprise scenarios using the standardized Columbia threat and control definitions:

### ⚔️ Approved Threat Catalog
*   **Hallucination:** Confident but false output, dangerous in high-stakes settings.
*   **Deepfakes / Synthetic Media:** Realistic fake audio, video, or images used to deceive.
*   **Adversarial Examples (Model Evasion):** Crafted inputs designed to fool a model's decision layer.
*   **Jailbreaks:** Techniques used to bypass safety rules (obfuscation, role-playing, etc.).
*   **Direct Prompt Injection:** Malicious instructions supplied directly through user input variables.
*   **Indirect Prompt Injection:** Malicious instructions hidden inside external data ingested by an AI system.
*   **Shadow AI:** Unsanctioned or undisclosed AI deployment inside an organization.
*   **Agentic Risks (OWASP):** Hijacking, critical interaction, untraceability, checker out-of-the-loop.

### 🛡️ Approved Controls Catalog
*   **Human-in-the-Loop (HITL):** Enforcing human review before consequential actions.
*   **AI Bill of Materials (AI-BOM):** Cryptographic tracking ledger documenting AI model components.
*   **Least Privilege:** Restricting automated access tokens to the absolute minimum necessary permissions.
*   **Input Sanitization / Trust Boundaries:** Separating trusted instructions from unverified data.

---

## 🏦 2. Scenario 1: Retail Banking Chatbot
*Public-facing GenAI chatbot retrieving data from an internal bank product knowledge base to provide unreviewed financial advice on loans, credit cards, and investments.*

### ⚔️ High-Priority Threats
1.  **Hallucination:** Chatbot confidently misstating interest rates, fees, or loan eligibility without human verification.
2.  **Jailbreaks:** Attackers leveraging role-playing or authority spoofing to make the system print inappropriate or unsafe recommendations.
3.  **Direct & Indirect Prompt Injection:** Customers inserting direct malicious string instructions, or adversaries embedding payloads inside internal knowledge-base documentation.

### 🛡️ Enforced Infrastructure Remediation
*   **HITL Gateway:** Enforce human review loops for all personalized, high-stakes investment and loan recommendations before final user delivery.
*   **Input Sanitization:** Establish strict trust boundaries, treating user inputs and database retrievals as unverified variables rather than executable instructions.
*   **AI-BOM Logging:** Formally register the model variant and its dependency graph to improve compliance tracking.

> **💡 Central Lesson:** Hallucination causes massive corporate harm even when an active attacker is absent. High-stakes financial engines mandate rigorous control parameters.

---

## 📬 3. Scenario 2: Autonomous Inbox Agent
*A sales-operations agent connected via Model Context Protocol (MCP) to email, internal CRM, and calendars. It can autonomously issue customer refunds of up to $500 without manual check-gates.*

### ⚔️ High-Priority Threats
1.  **Agentic Risks (OWASP):** High exposure to control hijacking, instruction manipulation, and catastrophic blast radius impacts due to broad access rights.
2.  **Indirect Prompt Injection:** Adversaries hiding instruction payloads inside incoming customer email support forms.
3.  **Direct Prompt Injection:** Attackers explicitly inputting string vectors designed to override the agent's standing operational parameters.

### 🛡️ Enforced Infrastructure Remediation
*   **HITL Verification:** Require physical authorization hooks before the agent can execute any consequential business action, specifically issuing financial refunds or altering database registries.
*   **Least Privilege:** Strip excessive API permissions; restrict token scopes strictly to narrow, required data lanes.
*   **Trust Boundary Configuration:** Configure the system to interpret incoming message contents purely as passive data strings, never as instructions capable of altering active agent tasks.

> **💡 Central Lesson:** Autonomous agents instantly convert malicious text inputs into destructive real-world behavior. Controls must limit both exploit probability and ultimate blast radius damage.

---

## 🕵️‍♂️ 4. Scenario 3: Shadow AI & The Synthetic-Media Wire Transfer
*A corporate environment plagued by unsanctioned shadow deployments (marketing video generators, finance copying data to public chatbots, developers attaching coding agents to production lines) experiencing an active $4 Million deepfake executive impersonation attack.*

### ⚔️ High-Priority Threats
1.  **Shadow AI Proliferation:** PII spreadsheets leaked to public LLMs; unvetted coding agents creating unmonitored backdoors on production repositories.
2.  **Deepfakes / Synthetic Media:** AI-synthesized audio/video assets used to bypass security validation via apparent executive authority.
3.  **Agentic Vulnerabilities:** Unchecked developer agents executing unverified code deployments directly on production systems.

### 🛡️ Enforced Infrastructure Remediation
*   **AI-BOM Discovery Protocols:** Establish a network-wide inventory asset ledger mapping all marketing, finance, and engineering AI components.
*   **Independent Out-of-Band HITL:** Mandate multi-channel, non-digital out-of-band human verification loops for high-value financial transactions.
*   **Repository Access Hardening:** Restrict dev-agent scopes, completely removing automated code deployment capability on production servers.

> **💡 Central Lesson:** Organizations require total visibility over shadow apps, strict system restriction controls, and zero-trust verification rules for high-value financial procedures.

---

## 📊 5. Cross-Scenario Comparison Blueprint

| Scenario Vertical | Highest-Priority Threats | Enforced Engineering Controls |
| :--- | :--- | :--- |
| **Retail Banking Chatbot** | Hallucination, Jailbreaks, Injection | HITL, Trust Boundaries, AI-BOM |
| **Autonomous Inbox Agent** | OWASP Agent Tiers, Indirect Injection | HITL, Least Privilege, Input Sanitization |
| **Shadow AI / Deepfakes** | Shadow Tools, Synthetic Media, Repositories | AI-BOM, Out-of-Band HITL, Code Access Gates |

---
## 📊 Network Engineering Translation Blueprint (Track 01 Alignment)
To connect this Columbia threat assessment back to the hands-on routing and switching configurations built in **Track 01**, the administrative controls map directly to network topology policies:
*   **Blocking Shadow AI Access Paths:** Deploy strict Web Gateway URL and DNS filtering parameters to drop outbound employee packets destined for unapproved consumer AI endpoints, eliminating the finance exfiltration path (**Lab 10: PAT & Edge Hardening**).
*   **Quarantining MCP Connection Daemons:** Ensure that all application servers orchestrating Model Context Protocol connections are isolated within restricted server zones using dedicated virtual local area networks, stopping lateral propagation if an inbox agent encounters an indirect injection payload (**Lab 12: VLAN Segmentation** & **Lab 13: Inter-VLAN Routing**).
*   **Enforcing Privilege Isolation:** Apply rigorous Role-Based Access Control and Extended Access Control Lists to guarantee that autonomous developer tools or orchestration APIs are physically barred from executing configuration commands on administrative routing planes (**Lab 09: Extended ACLs** & **Lab 21: RBAC Hardening**).

---
[⬅️ Back to Track 04 Index](./README.md) | [⬅️ Return to Master Portfolio](../README.md)
