# 🐧 Linux & Systems Security Track

Welcome to the Systems Security track of my engineering portfolio. This module documents my engineering knowledge regarding enterprise-grade Linux distributions, operating system security baselines, and access control models.

To ensure strict network isolation and maintain a controlled threat blast radius, all systems in this track are deployed within segmented, host-only virtualized hypervisor topologies.

---

## 🗺️ Module Architecture & Navigation

### 🛠️ Core System Architecture & Provisioning
Establishes the foundational command-line footprint, unified filesystem navigation rules, and virtual system isolation baselines.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenants | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 01`** | [Secure Hypervisor Provisioning & Baseline Navigation](./01-rocky-linux-provisioning/) | Rocky Linux deployment, VMware VMnet1 Host-Only configurations (`Linux-Server-Corvit`), structural shell prompt parsing (`PS1`), identity evaluation (`whoami`, `su`), navigation and terminal utilities (`pwd`, `cd`, `clear`, `echo`), Absolute vs. Relative pathing mechanics, impact assessment of critical directories (`/etc`, `/usr`), user/password identity anchors (`/etc/passwd`, `/etc/shadow`), programmatically modifying system hostnames, bulk node allocation arrays (`mkdir`, `touch`), metadata directory auditing (`ls -ld`), file migration mechanics (`cp`, `mv`, `rm`), tree topology visualization mapping (`tree`), and visual buffer state adjustments using modal editing constraints (`vi`, `Shift + I`, `:wq`), plus recursive directory replication (`cp -r`), recursive and forced directory purging (`rm -r`, `rm -rf`, wildcard `*` mass deletion), local working-directory anchoring (`.`), hidden node provisioning and enumeration (`mkdir .dir`, `touch .file`, `ls -a`, `ls -al`), nested parent-child tree allocation (`mkdir -p`, `ls -R`), brace expansion batch generation (`{1..10}`, `{a..h}`), wildcard bulk extraction by extension (`cp -r /etc/*.conf`), file content stream inspection (`cat`, `more`, `head`, `tail`, `nl`), and pattern matching with content measurement (`grep`, `wc`, `wc -m`, `wc -c`), validated through a hands-on case study within isolated scratch directories (`~/practice`, `~/PRACTICE`). | ✅ Deployed |
---
### ⚙️ Command Operators & Workflow Control
Establishes output redirection, command chaining, and conditional workflow control across single-line command sequences.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenants | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 02`** | [Command Operators, Redirection & Workflow Control](./02-command-operators/) | Output redirection (`>`), append redirection (`>>`), command separator behavior (`;`), pipe-based text stream chaining (`\|`), logical OR backup fallbacks (`\|\|`), and logical AND conditional workflow chaining (`&&`), validated through success and failure case comparisons. | ✅ Deployed |
---
### 🔐 User Privilege Enforcement
Establishes user identity types, group-based policy, login control, and permission boundaries for standard users.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenants | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 03`** | [User Privilege Enforcement: Users, Groups & File Permissions](./03-user-privilege-enforcement/) | Root, regular, and system user types with UID ranges, identity verification (`id`, `echo $SHELL`), password management (`passwd`), account lifecycle and expiry policies (`useradd`, `usermod`, `chage`, `userdel`), primary and secondary group membership (`groupadd`, `-g`, `-G`), `/etc/passwd` record structure, login shell blocking (`nologin`), and permission enforcement across user, group, and other levels (`chmod`, `ls -ld`), validated through success and denial comparisons. | ✅ Deployed |

## 🛠️ Track Technical Toolkit
*   **Operating Systems:** Rocky Linux (RHEL Downstream Architecture)
*   **Hypervisors & Infrastructure Integration:** VMware Workstation Pro, Virtual Network Editor (`VMnet` Host-Only adapters)
*   **Security Mechanisms:** Shell Privilege Segregation (`#` vs `$`), Directory Access Masking, Enterprise Unified Filesystem Layouts (`/`, `/root`, `/etc`)
*   **Text Buffers & File Node Manipulation:** Visual modal editing tools (`vi`), raw file streams (`cat`), batch directory structures (`mkdir`), allocation markers (`touch`).
*   **Infrastructure Layout Verification:** Nested filesystem structural mappings (`tree`), directory configuration metadata auditing (`ls -ld`).
*   **Data Transit Operators:** Node payload replication (`cp`), filesystem tracking pointer migrations (`mv`), reference node deletion mechanisms (`rm`).
*   **Hidden Node & Parent-Child Hierarchy Operations:** Hidden directory and file provisioning (`mkdir .dir`, `touch .file`), hidden node enumeration (`ls -a`, `ls -al`), nested directory chain allocation (`mkdir -p`), recursive hierarchy listing (`ls -R`), brace expansion batch generation (`{1..10}`, `{a..h}`).
*   **Recursive & Wildcard Data Operators:** Recursive replication (`cp -r`), recursive and forced purging (`rm -r`, `rm -rf`), wildcard mass operations (`*`, `*.conf`), local location anchor (`.`).
*   **File Content Stream Readers:** Full detail view (`cat`), page-by-page view (`more`), first ten lines (`head`), last ten lines (`tail`), sequence-numbered lines (`nl`), pattern matching (`grep`), line, word, byte, and character counting (`wc`, `wc -m`, `wc -c`).
*   **Command Operators & Flow Control:** Output redirect (`>`), append redirect (`>>`), command separator (`;`), pipe (`|`), logical OR (`||`), logical AND (`&&`).
*   **User, Group & Permission Controls:** Identity verification (`id`), password management (`passwd`), account lifecycle and aging (`useradd`, `usermod`, `chage`, `userdel`), group administration (`groupadd`, `groupmod`, `groupdel`), login shell control (`/sbin/nologin`), permission modification (`chmod`, `ls -ld`).
