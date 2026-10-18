# ⚡ Modules 3 & 4: Multimodal GenAI & Agentic AI Risks

---
### 🛠️ Strategic Infrastructure Blueprint
*This module details the emerging threat landscape introduced by advanced AI systems, mapping application-layer vulnerabilities back to network-layer mitigation controls.*
---

## 🛑 Module 3: Multimodal GenAI Risks
Vulnerabilities introduced when Large Language Models process multiple input/output formats (text, images, files, and voice).

### ⚔️ Threat Vectors & Attack Surfaces:
*   **Prompt Injection:** Manipulating input layers to bypass safety guardrails via Direct (Jailbreaking) or Indirect (hidden payloads in external web data) vectors.
*   **Model Extraction & Inversion:** Querying public endpoints to steal proprietary model logic or reverse-engineer sensitive training data.
*   **Shadow AI Proliferation:** Employees exfiltrating corporate intellectual property or PII into unauthorized public consumer AI platforms.

---

## 🤖 Module 4: Agentic AI Risks
The distinct vulnerabilities that manifest when AI models shift from passive text engines to **Autonomous Agents** that execute workflows, read environments, and call APIs.

### ⚔️ Threat Vectors & Attack Surfaces:
*   **Autonomous Privilege Elevation:** Agents encountering malicious external instructions that trick them into abusing their API keys (e.g., forwarding data to unauthorized hacker domains).
*   **Remote Code Execution (RCE):** Risks associated with allowing an autonomous agent access to native runtime terminals without sandboxed container parameters.

---
## 📊 Network Layer Translation Blueprint (Track 01 Alignment)
*   **Shadow AI Mitigation:** Apply Next-Generation Firewall (NGFW) URL and DNS block filters to drop exfiltration paths to unsanctioned AI endpoints.
*   **Agent Control:** Enforce the Principle of Least Privilege (PoLP) on all service tokens assigned to autonomous AI integrations.

---
[⬅️ Back to Track 04 Index](./README.md)
