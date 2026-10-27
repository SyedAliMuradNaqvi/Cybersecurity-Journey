# 🐧 Track 02: Linux & Systems Security

Welcome to the Systems Security track of my engineering portfolio. This module documents my engineering knowledge regarding enterprise-grade Linux distributions, operating system security baselines, and access control models.

To ensure strict network isolation and maintain a controlled threat blast radius, all systems in this track are deployed within segmented, host-only virtualized hypervisor topologies.

---

## 🗺️ Module Architecture & Navigation

### 🛠️ Core System Architecture & Provisioning
Establishes the foundational command-line footprint, unified filesystem navigation rules, and virtual system isolation baselines.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenants | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 01`** | [Secure Hypervisor Provisioning & Baseline Navigation](./01-rocky-linux-provisioning/) | Rocky Linux deployment, VMware VMnet1 Host-Only configurations (`Linux-Server-Corvit`), structural shell prompt parsing (`PS1`), identity evaluation (`whoami`, `su`), Absolute vs. Relative pathing mechanics, impact assessment of critical directories (`/etc`, `/usr`), user/password identity anchors (`/etc/passwd`, `/etc/shadow`), and system hostname manipulation using `hostnamectl` and `nano`. | ✅ Deployed |


---

## 🛠️ Track Technical Toolkit
*   **Operating Systems:** Rocky Linux (RHEL Downstream Architecture)
*   **Hypervisors & Infrastructure Integration:** VMware Workstation Pro, Virtual Network Editor (`VMnet` Host-Only adapters)
*   **Security Mechanisms:** Shell Privilege Segregation (`#` vs `$`), Directory Access Masking, Enterprise Unified Filesystem Layouts (`/`, `/root`, `/etc`)

---
[⬅️ Return to Main Portfolio Repository Window](../README.md)
