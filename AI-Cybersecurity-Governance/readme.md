# 🤖 AI Cybersecurity & Governance Track

This track documents my coursework in AI cybersecurity and governance, completed through **Columbia Engineering (Columbia+)**.

It is theory coursework, with no hands-on labs. It covers real-world breach patterns, AI security risks, and governance frameworks, and connects them to the network and Linux skills from my hands-on labs.
---

## 🗺️ Course Syllabus & Portfolio Architecture

### 📂 [01: Cybersecurity Primer & Mega-Breach Patterns (Module 1)](./01-cybersecurity-primer-and-mega-breaches.md)
*   **Focus:** Study of real-world historical breach patterns, managerial vs. technical root causes, third-party supply chain risks, nation-state intelligence operations, and double-extortion ransomware lifecycles.

### 📂 [02: AI Primer: Foundations, Capabilities, & Risks (Module 2)](./02-ai-primer-capabilities-and-risks.md)
*   **Focus:** Core evolutionary timeline of AI, technical architecture of neural networks, backpropagation loops, activation functions, and threat profiling across the Pyramid of AI (Traditional ML, GenAI, and Agentic AI).

### 📂 [03: Multimodal GenAI & Agentic AI Attack Surfaces (Module 3)](./03-multimodal-genai-and-agentic-risks.md)
*   **Focus:** Study of deepfakes, synthetic media, LLM hallucination chronologies, physical adversarial exploits, and emerging orchestration protocols (MCP, A2A).

### 📂 [04: Agentic AI Risks, Jailbreaks, & Injection Exploits (Module 4)](./04-agentic-ai-risks-jailbreaks-and-injections.md)
*   **Focus:** Study of the OWASP Agentic Top 10, AI-BOM asset tracking, jailbreak and obfuscation techniques, and direct vs. indirect prompt injection pathways.

### 📂 [🏆 Applied Case Study: Scenario-Based AI Threat Assessment](./optional-scenario-threat-assessment.md)
*   **Focus:** Scenario-based exercise assessing risks and countermeasures across three cases (Retail Banking Chatbots, Autonomous MCP Inbox Agents, and Shadow AI Wire Transfers).

### 📂 [05: Intellectual Property Theft & AI-Orchestrated Attacks](./05-intellectual-property-theft-and-ai-attacks.md)
*   **Focus:** Study of model extraction, weight leakage pipelines, Salesforce ForcedLeak/PipeLeak agent exploits, deepfaked financial engineering, and automated zero-day vulnerability discovery.

### 📂 [06: AI Governance, Regulations, & Compliance Frameworks](./06-ai-governance-and-regulation.md)
*   **Focus:** Study of governance frameworks (ISO 42001, Google SAIF), threat catalogues (BIML-78, AIUC-1), and regulations (EU AI Act, FTC, US state laws).
---

## 🏁 Executive Program Conclusion Summary
*A summary of key takeaways and engineering philosophies established by Dr. Neal Daswani throughout the program lifecycle.*

### 🛡️ Core Takeaways
*   **Amplified Root Causes:** Standard historical data breach root causes (identity compromise, misconfigurations, and flat network spaces) remain completely active, but are dramatically amplified by the processing speeds of AI engines.
*   **The Expanded Attack Surface:** Artificial intelligence increases the company's threat landscape. Adversaries weaponize automated pipelines to launch exploits, and the internal machine learning architectures themselves become high-value targets for extraction.
*   **Accountable Leadership:** Modern threat surfaces like Prompt Injection, Model Extraction, and Shadow AI cannot be treated as isolated software quirks; they are critical corporate vulnerabilities that accountable security leaders must actively manage and own.
*   **Structured Frameworks:** Systems like ISO 42001, Google SAIF, AIUC-1, and legislation like the EU AI Act provide the definitive governance blueprints necessary to safely guide enterprise operations.

### 🏎️ The German Autobahn Analogy
> *"Like the Autobahn: speed is the goal, but safety infrastructure must be built before you open the throttle."*

In production environments, rapid innovation and automation are competitive requirements. However, deploying high-velocity tools without proper access controls, network boundaries, and logging systems invites systemic compromise. For infrastructure teams, the job is to install those guardrails before the organization speeds up.

### 🛑 Final Thought
> *"There is no arrival. There is no flying saucer. The technology is already embedded in infrastructure, already answering customer service queries and drafting legal briefs and writing code and conducting espionage campaigns."* 
> — Dr. Neal Daswani (AI Attacks)
