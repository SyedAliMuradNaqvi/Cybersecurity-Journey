# Lab 01: Secure Hypervisor Provisioning & Baseline Linux Navigation

## 📝 Lab Overview
This laboratory documents the initial provisioning, network isolation, structural navigation, and core filesystem administration boundaries for enterprise Linux engineering. Using **Rocky Linux** (a stable, enterprise-grade RHEL downstream distribution) hosted on **VMware Workstation Pro**, this exercise establishes a secure sandbox environment, details the conceptual anatomy of paths, maps critical directory dependencies, and executes verified hostname alterations alongside advanced directory structures and terminal text editing operations.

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

### 2. Privilege Levels
*   `#` (Hash/Pound): Indicates **Root Privilege**. The shell possesses unrestricted systemic capability.
*   `$` (Dollar Sign): Indicates a **Local / Standard User Privilege**. Operations are heavily constrained by the kernel's access control boundaries.

### 3. The "Three Faces of Root" (Critical Architectural Distinctions)
A vital engineering requirement is differentiating between the three distinct contexts where the term "Root" is applied:
1.  **Root User (`#`):** The master administrator account possessing ultimate execution priority and system privileges.
2.  **Root Directory (`/`):** The foundational directory layout holding all system files, binaries, configurations, and mount points (Analogous to the `C:\` drive in Windows environments).
3.  **Root Home (`/root`):** The isolated, secure home directory reserved exclusively for storage of the root user's operational files.

---

## 🗺️ Pathing Paradigms & Directory Impact Assessment

RHCSA proficiency requires an explicit understanding of file targeting paths and the asset value of standard Linux directories.

### Absolute vs. Relative Paths
*   **Absolute Path:** Defines a structural link starting explicitly from the root (`/`) baseline. It is globally static regardless of the user's current folder location.
    *   *Example:* `cat /etc/hostname`
*   **Relative Path:** Defines a structural link calculated strictly in relation to the current active directory.
    *   *Example:* When inside `/etc`, reading the file requires only: `cat hostname`

### Critical System Directory Analysis
*   **`/etc` (Configuration Space):** Houses all global system configuration files, script daemons, and system-wide service settings.
    *   *Business Impact:* **Critical Assets.** If `/etc` directories are modified incorrectly or deleted, it represents a **severe operational loss**, breaking system startup and daemon initialization.
*   **`/usr` (Universal System Resources):** Houses compiled user binaries, shared program files, documentation libraries, and supporting read-only program assets.
*   **User Workspaces:** Compared to the core system structures, individual user files represent local execution assets; their removal does not result in systemic core operating failure.

### Core Security Identity Files
*   **`/etc/passwd` (User Information Ledger):** A universally readable system configuration file containing essential account metrics, including user IDs, group identifiers, home folder paths, and the default execution shell.
*   **`/etc/shadow` (Cryptographic Password Vault):** A highly restricted system file accessible only by root. It contains the actual encrypted password strings (hashes) and account password expiration constraints.

---

## 🛠️ Verification & Command Execution Ledger

The following foundational tools and options were utilized to explore path structures, generate object files, read databases, and manipulate system parameters:

| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`man [command]`** | Reference tool used to check the system manual and documentation for any binary. | `man ls` |
| **`-[flag]` / `--[option]`** | Modifiers appended to primary commands to expand operational capabilities. | Tuning command output profiles |
| **`ls -ld [dir]`** | Evaluates long-listing attributes targeting the specific directory structure rather than its internal contents. | `ls -ld /etc` |
| **`mkdir [paths]`** | *Make Directory*. Generates brand new directory nodes. Accepts multiple space-separated targets to spin up distinct structural buckets concurrently. | `mkdir /data abc /Linux /ccna wxyz` |
| **`touch [files]`** | Generates empty file containers at target locations. Accepts multiple targets simultaneously. | `touch myfile Lahore test` |
| **`cp [src] [dst]`** | *Copy*. Replicates an object file from a source location to a destination, optionally renaming the asset at the target endpoint. | `cp /etc/DIR1/file1 /etc/DIR2/file3` |
| **``mv [src] [dst]`** | *Move*. Cuts an object file out of its source vector and pastes it into the destination path, acting as a native renaming mechanism. | Moving and renaming operational assets. |
| **`rm [target]`** | *Remove*. Permanently deletes targeted files or objects from the file system storage layer. | `rm /etc/DIR1/file4` |
| **`tree [dir]`** | Renders directories and internal components visually inside a clean, hierarchical tree layout string. | `tree /etc/DIR1 /etc/DIR2` |
| **`cat [file]`** | *Concatenate*. Streams and displays the raw text contents of a target file directly into the terminal window. | `cat hostname` |
| **`nano [file]`** | Initializes the standard terminal visual text buffer to modify internal configurations. | `nano hostname` |
| **`vi [file]`** | Native visual mode text editor used to author, parse, and commit structural changes to text databases. | `vi /etc/DIR2/file3` |
| **`[utility]ctl`** | System control software suites (binaries ending in `ctl`) used to execute configurations via automated terminal interfaces. | `hostnamectl` |

### 📝 Text Manipulation Workspace Controls

#### Visual Buffer Operations (`nano`)
*   **`Ctrl + X`** — Halts execution loop and triggers exit sequence prompt to return to primary shell layout.
*   *Note:* Refreshing active parameters modified inside text layers requires logging out the running user context and establishing a fresh login initialization.

#### Native Mode Editing Operations (`vi`)
*   **`Shift + I`** — Enforces the editor shell to jump to the beginning of the active line and engage **Insert Mode**, allowing manual data insertion.
*   **`Esc`** — Terminates the active editing mode and drops the editor back into baseline Command Mode.
*   **`:wq`** — Writes out active session modifications to disk memory storage layer and safely quits the editor framework (`Write and Quit`).

---

## 🔧 Hands-on Case Studies

### 1. Enterprise Hostname Modification
During this module, the system hostname was altered using two separate enterprise methodologies to observe how values refresh inside the system configurations.
*   **Methodology A:** Navigated to `/etc` and executed `hostnamectl hostname L1`, verifying parameter registration via `cat hostname`.
*   **Methodology B:** Altered the underlying text database directly by running `nano /etc/hostname`, writing out the string value `L2`, and verifying changes upon a fresh terminal shell initialization.

### 2. Structural File & Directory Engineering
To demonstrate complete proficiency over path construction and standard file operations, a multi-stage structural deployment was executed within the `/etc` space:
1.  **Hierarchical Verification:** Rendered the directory trees of `DIR1` and `DIR2` to verify structural alignments (`2 directories, 3 files`).
2.  **Object Duplication:** Copied the asset file from `DIR1/file1` over to `DIR2/file3` using explicit absolute pathways.
3.  **Transient File Creation & Purge:** Provisioned a transient object container via `touch /etc/DIR1/file4` and immediately verified system purge mechanics by running `rm /etc/DIR1/file4`.
4.  **Terminal Database Customization:** Opened the target file matrix using the native visual interface editor (`vi /etc/DIR2/file3`), engaged insert mode primitives to append the text value string `"HELLO CORVIT"`, and committed changes back to storage via command controls (`:wq`).

![Rocky Linux Terminal Shell Prompt Verification Console](rocky-linux-root-terminal-verification.png)
