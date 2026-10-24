# Lab 01: Secure Hypervisor Provisioning & Baseline Linux Navigation

## 📝 Lab Overview
This laboratory documents the initial provisioning, network isolation, and structural navigation baseline for enterprise Linux engineering. Using **Rocky Linux** (a stable, enterprise-grade RHEL downstream distribution) hosted on **VMware Workstation Pro**, this exercise establishes a secure sandbox environment, creates granular user identities, and breaks down the core architecture of the Linux Command Line Interface (CLI).

---

## ⚙️ Infrastructure & Environment Topology
To ensure defensive isolation from the host machine and external network planes, a custom virtual network adapter was provisioned.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1` 
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Access Credentials Deployment (Development Only):**
    *   **Root Administrator:** `root` (Password: `a` — *Dev environment bypass; strictly prohibited in production environments*).
    *   **Standard Local User:** `ali` (Password: `a`).

![VMware Hardware Settings Configuration Portfolio Window](rocky-linux-network-topology.png)
*Figure 1: VMware Workstation Pro hardware runtime alignment displaying dual interface mappings featuring NAT and isolated Custom VMnet1 Host-Only configurations.*

---

## 🔍 Deep-Dive: Understanding the Linux Shell Prompt

Once authenticated, the Linux CLI provides automated structural metadata via the shell prompt string variable (`PS1`):

$$\text{\color{cyan}user} \ \mathbf{@} \ \text{\color{green}HOSTserver-name} \ \mathbf{:} \ \text{\color{yellow}directory} \ \text{\color{magenta}privilege\_level}$$

### Examples from this Lab:
*   `root@Linux-Server-Corvit:~#`
*   `ali@Linux-Server-Corvit:~$`

### 1. The Directory Context
In the Linux Unified Filesystem structure, directory context defines your location relative to the top-level anchor:
*   `~` (Tilde): Represents the **Home Directory** of the currently authenticated user.
*   `/` (Forward Slash): Represents the absolute **Root Directory**; the base of the entire operating system paradigm.
*   `/etc`: The centralized system configuration directory housing core administration files.

### 2. Privilege Levels
*   `#` (Hash/Pound): Indicates **Root Privilege**. The shell possesses unrestricted systemic capability.
*   `$` (Dollar Sign): Indicates a **Local / Standard User Privilege**. Operations are heavily constrained by the kernel's access control boundaries.

### 3. The "Three Faces of Root" (Critical Architectural Distinctions)
A vital engineering requirement is differentiating between the three distinct contexts where the term "Root" is applied:
1.  **Root User (`#`):** The master administrator account possessing ultimate execution priority and system privileges.
2.  **Root Directory (`/`):** The foundational directory layout holding all system files, binaries, configurations, and mount points (Analogous to the `C:\` drive in Windows environments).
3.  **Root Home (`/root`):** The isolated, secure home directory reserved exclusively for storage of the root user's operational files.

---

## 🛠️ Verification & Command Execution Ledger

The following foundational tools were utilized to verify structural navigation and identity parsing on the newly provisioned Rocky Linux node:

| Command | Technical Purpose | Applied Execution Context |
| :--- | :--- | :--- |
| **`whoami`** | Displays the effective user ID of the active shell session. | Verifying identity transition between `ali` and `root`. |
| **`pwd`** | *Present Working Directory*. Outputs the absolute path of the current directory. | Used to confirm tracking paths when switching between `/`, `~`, and `/etc`. |
| **`ls`** | Lists directory contents, files, and metadata folders. | Employed to inspect system configurations inside `/etc`. |
| **`cd [path]`** | *Change Directory*. Migrates the shell context to a specified path target. | e.g., `cd /etc` to navigate out of user home directories. |
| **`su [user]`** | *Switch User*. Switches the active shell session identity to another user. | Used to elevate permissions from a standard user to superuser (`su -`). |

![Rocky Linux Terminal Shell Prompt Verification Console](rocky-linux-root-terminal-verification.png)
*Figure 2: Active console terminal window verifying automated parsing of user string context, host identifier, and administrative '#' hash privilege state boundaries.*

---

## 🛡️ Portfolio Alignment Summary
This lab satisfies the core operational baseline for **Track 02 (Linux & Systems Security)**. By establishing a hardened Host-Only virtualization anchor (`Linux-Server-Corvit`), future defensive engineering labs (such as system log parsing, service daemon auditing, and firewall deployment) can execute within a strictly controlled blast radius.
