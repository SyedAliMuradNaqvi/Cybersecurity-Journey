# 🧠 Module 2: AI Primer — Foundations, Capabilities, & Risks

---
### 🛠️ Infrastructure & Mathematical Modeling Note
*This module documents the core mechanical structures of artificial intelligence systems as analyzed through Columbia Engineering slides. It translates algorithmic processing frameworks into technical asset protection vectors at the network layer.*
---

## ⏳ 2.1 A Brief History of AI
Understanding the structural eras of artificial intelligence engineering to evaluate historical infrastructure dependencies.
*   **1940s - 1950s (The Birth):** The Turing Test is proposed; the term "Artificial Intelligence" is officially coined by Prof. John McCarthy at the Dartmouth conference.
*   **1960s (Early Neural Networks):** Development of foundational systems including the *Eliza* chatbot (MIT), *Shakey the Robot*, and *SHRDLU* (Stanford).
*   **1970s - 1980s ("AI Winter"):** Era dominated by rigid, rule-based **Expert Systems** rather than learned models; AI approaches first begin being researched for computer security.
*   **1990s - 2000s (The ML Renaissance):** IBM Deep Blue defeats grandmaster Garry Kasparov; Google introduces machine learning models for Ad Targeting and Click-Through Rate (CTR) prediction.
*   **2010s (The Deep Learning Boom):** Deep Learning Neural Networks experience a renaissance; **AlphaGo** (DeepMind/Google) defeats world champions in 2016.
*   **2018 - 2019 (Transfer Learning):** Shift toward **Transfer Learning and GPT architectures** (training a massive base model, then fine-tuning for specific applications).
*   **2020 - 2022 (The GenAI Revolution):** DeepMind releases **AlphaFold** for 3D protein structure prediction (2020); OpenAI releases **ChatGPT 3.5** (2022), igniting the modern Generative AI revolution.

---

## ⚙️ 2.2 Neural Network Architecture & Mechanics
An algorithmic overview of how artificial neural networks ingest data, weight variables, and calculate outputs.

### 📊 Activation Functions
To process complex datasets, individual neurons run input inputs through specialized activation functions to determine their signal strength:
1.  **Step Function:** \(f(x) = \begin{cases} 1 & \text{if } x \geq 0 \\ 0 & \text{if } x < 0 \end{cases}\)
2.  **Sigmoid Function:** \(f(x) = \frac{1}{1 + e^{-x}}\)
3.  **Hyperbolic Tangent (tanh):** \(f(x) = \tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}\)
4.  **Rectified Linear Unit (ReLU):** \(f(x) = \max(0, x)\)

### 🔄 The Learning Loop: Training & Backpropagation
*   **Forward Pass:** Data inputs traverse through network nodes where arbitrary, link-specific **weights** calculate an output prediction.
*   **Error Calculation:** If an input (e.g., an image of a *cat*) is incorrectly classified as an incorrect output (e.g., *dog*), the system detects a variance.
*   **Backpropagation:** The model runs a backward pass through the hidden layers, recalculating and tuning link-specific weights to minimize error and align execution outputs with reality.

---

## 📐 2.3 & 2.4 The Pyramid of AI: Capabilities vs. Threats
AI models are classified into hierarchical tiers based on their autonomy and output profile. Each layer presents unique security risks that security engineers must manage.

```text
       ▲
      / \
     /   \     Tier 3: Agentic AI (Autonomous Teammate)
    /=====\
   /       \   Tier 2: Generative AI (Generator Engines)
  /=========\
 /           \ Tier 1: Traditional Machine Learning (Predictors)
/_____________\
```

### 📈 Tier 1: Traditional Machine Learning
*   **Analogy / Core Function:** The **Predictor**. Ingests massive pools of structured historical data to identify trends, run predictive analytics, and score probabilities.
*   **Business Applications:** Fraud detection algorithms, supply chain logistics, and ad recommendation filters.
*   **Autonomy Level:** Low (Basic Tool).
*   **Representative Threats:** **Training Data Poisoning**, Model Theft, **Adversarial Examples (Model Evasion)**, and Overfitting.

### 📝 Tier 2: Generative AI
*   **Analogy / Core Function:** The **Generator**. Leverages Large Language Models (LLMs) to synthesize net-new text, images, media, or programming code based on direct human prompts.
*   **Business Applications:** Drafting engineering reports, writing marketing copy, and accelerating script development.
*   **Autonomy Level:** Medium (Reactive Chatbot).
*   **Representative Threats:** **Hallucinations**, Direct Prompt Injection, and **Jailbreaks**.

### 🤖 Tier 3: Agentic AI
*   **Analogy / Core Function:** The **Autonomous Teammate**. Moves beyond passive text conversation; these systems are granted delegation of authority to execute complex multi-step workflows, make independent choices, and interact directly with system environments without human intervention.
*   **Business Applications:** Automated CRM leads management, automated patch deployment, and independent research agents.
*   **Autonomy Level:** High (Independent Collaborator).
*   **Representative Threats:** **Indirect Prompt Injection**, Advanced Jailbreaks, and **Untraceability**.

---

## 📊 Network Layer Translation Blueprint (Track 01 Alignment)
To safeguard neural network pipelines and mitigate risks across the AI pyramid, infrastructure engineers build complementary defensive perimeters:
*   **Defending Tier 1 Models (Data Poisoning/Theft Protection):** Restrict access to model training databases. Use dedicated Layer-3 Access Control Lists (ACLs) to ensure only authorized development subnets can transit packets to internal model servers (**Lab 09: Extended ACLs**).
*   **Defending Tier 2 Models (GenAI Exfiltration Defense):** Build web filter profiles on next-generation edge firewalls to block unverified consumer chatbot APIs, ensuring employees do not feed sensitive config data into unlogged systems (**Lab 10: NAT/PAT Perimeter Hardening**).
*   **Defending Tier 3 Models (Agentic AI Command Isolation):** Isolate autonomous network agents into non-privileged, sandboxed management environments using dedicated virtual interfaces and strict Role-Based Access Controls to prevent untraceable commands from altering core bridge configurations (**Lab 21: RBAC Hardening**).

---
[⬅️ Back to Track 04 Index](./README.md)
