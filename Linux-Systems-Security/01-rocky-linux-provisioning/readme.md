# Lab 01: Secure Hypervisor Provisioning & Baseline Linux Navigation

## 📝 Lab Overview
This laboratory documents the initial provisioning, network isolation, structural navigation, and core filesystem administration boundaries for enterprise Linux engineering. Using **Rocky Linux** (a stable, enterprise-grade RHEL downstream distribution) hosted on **VMware Workstation Pro**, this exercise establishes a secure sandbox environment, details the conceptual anatomy of paths, maps critical directory dependencies, and executes verified hostname alterations using native CLI configuration tools and text editors.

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
*   **`/etc/passwd` (User Information Ledger):** A universally readable system configuration file containing essential account metrics, including user IDs, group identifiers, home folder paths, and the default execution shell shell.
*   **`/etc/shadow` (Cryptographic Password Vault):** A highly restricted system file accessible only by root. It contains the actual encrypted password strings (hashes) and account password expiration constraints.

---

## 🛠️ Verification & Command Execution Ledger

The following foundational tools, configurations, and functional syntax parameters were deployed to construct filesystem hierarchies, audit directory metadata, manage assets, and modify flat-file text buffers:

| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`man [command]`** | Reference tool used to check the core system manual and parameter documentation for any binary. | `man ls` |
| **`-[flag]`** | Structural options added directly to primary commands to append extended operational features. | Tuning command behavior profiles |
| **`ls -l`** | Enforces the **Long Listing Format** (`-l`) flag to display extended file permissions, sizes, timelines, and ownership tracking data. | `ls -l /etc` |
| **`ls -ld [directory]`** | Isolates details related strictly to a specific directory node itself (`-d`) instead of mapping out its interior contents. | `ls -ld /data` |
| **`cat [file]`** | *Concatenate*. Streams and displays the raw text contents of a targeted configuration file directly into the terminal interface. | `cat /etc/passwd` |
| **`nano [file]`** | Initializes an inline text editor matrix to modify internal configuration flat-files. | `nano /etc/hostname` |
| **`[utility]ctl`** | Automation tool suites (binaries ending in `ctl`) used to execute hardware, system daemon, or runtime status alterations. | `hostnamectl` |
| **`mkdir [dir1] [dir2]`** | Instantiates multiple standalone directories simultaneously across specified absolute or relative pathways using space separation. | `mkdir /data abc /Linux /ccna wxyz` |
| **`touch [files]`** | Programmatically creates blank file stubs instantly or updates the metadata modification timestamps on existing nodes. | `touch myfile Lahore test` |
| **`cp [source] [dest]`** | Copies and pastes an asset. Automatically handles programmatic target renaming if the destination path string is unique. | `cp /etc/DIR1/file1 /etc/DIR2/file3` |
| **`mv [source] [dest]`** | Executes a cut-and-paste action by migrating path addresses. Also acts as an absolute file renaming facility. | Moving configuration payloads |
| **`rm [file]`** | Removes files completely by stripping their pointer entries from the active system reference grids. | `rm /etc/DIR1/file4` |
| **`tree [directory]`** | Formats and displays the localized asset distribution layout in an easy-to-read tree layout map. | `tree /etc/DIR1 /etc/DIR2` |
| **`vi [file]`** | Standard screen-oriented visual text parser deploying distinct command-driven execution environments. | `vi /etc/DIR2/file3` |
| **`Shift + I`** | *(Inside vi)* Command instruction sequence used to transition from command mode into insert mode at the start of the current line. | Initializing document data input |
| **`Escape`** | *(Inside vi)* Resets operational state back to Command Mode to exit insert mode text typing. | Halting file text writing loops |
| **`:wq`** | *(Inside vi Command Line)* Core atomic terminal instruction to **Write** active data alterations down to persistent blocks and **Quit** back to shell. | Finalizing asset preservation loops |
| **`cp -r [source] [dest]`** | Recursive replication. The `-r` switch is compulsory whenever directories are copied. | `cp -r /dir/* [destination]` |
| **`cp [source] .`** | Copies an asset into the current working location using the `.` local-location utility. | `cp source .` |
| **`rm -r [directory]`** | Removes a non-empty directory recursively, prompting for confirmation on each contained file. | Non-empty directory deletion |
| **`rm -rf [directory]`** | Forcefully and recursively purges an entire directory tree without prompting for each contained file. | Silent bulk directory purge |
| **`rm -rf *`** | Wildcard (`*`) variant that deletes everything in the current location. | Wildcard mass deletion |
| **`mkdir .[directory]`** | Provisions a hidden directory by prefixing the node name with a dot. | Hidden directory provisioning |
| **`touch .[file]`** | Provisions a hidden file by prefixing the node name with a dot. | Hidden file provisioning |
| **`ls -a`** | Reveals hidden files and directories within a listing. | Hidden node enumeration |
| **`ls -al`** | Reveals hidden files and directories in the long listing format. | Hidden node metadata auditing |
| **`mkdir -p [a/b/c/d/e]`** | Allocates nested directories inside directories in a single command. | `mkdir -p a/b/c/d/e` |
| **`ls -R`** | Recursively outputs parent-child directory relationships. | Hierarchy relationship listing |
| **`mkdir /dir/{1..10}`** | Brace expansion that creates ten numbered directories at once. | `mkdir /dir/{1..10}` |
| **`touch /dir/{a..h}`** | Brace expansion that creates files named `a` through `h` at once. | `touch /dir/{a..h}` |
| **`cp -r /dir/* [destination]`** | Wildcard replication of everything inside a directory to a destination. | `cp -r /dir/* [destination]` |
| **`cp -r /etc/*.conf [destination]`** | Wildcard extraction of every file with the `.conf` extension from a directory to a destination. | `cp -r /etc/*.conf [destination]` |
| **`more [file]`** | Displays file contents in a page-by-page view. | Paged file inspection |
| **`head [file]`** | Displays the first ten lines of a file. | First-ten-lines inspection |
| **`tail [file]`** | Displays the last ten lines of a file. | Last-ten-lines inspection |
| **`nl [file]`** | Displays file contents with sequence-numbered lines. | Numbered line inspection |

---

## 🔧 Hands-on Case Study: Enterprise Hostname Modification

During this module, the system hostname was altered using two separate enterprise methodologies to observe how values refresh inside the system configurations.

### Methodology A: Automated Binary Abstraction (`hostnamectl`)
1. Navigated to the configuration plane: `cd /etc`
2. Executed a targeted control modification to adjust the machine identifier name to `L1`:
```bash
   hostnamectl hostname L1
```
3. Verified immediate parameter registration via path concatenation: `cat hostname`

### Methodology B: Direct Text Buffer Manipulation (`nano`)
1. Checked active configurations using an absolute pathway targeting the text database: `nano /etc/hostname`
2. Erased the previous entry string, typed out the updated value asset `L2`, and executed an exit write-out command (`Ctrl + X`).
3. Running a manual log-out and log-in session verified that modifications updated the shell environment completely.

![Rocky Linux Terminal Shell Prompt Verification Console](rocky-linux-root-terminal-verification.png)
*Figure 2: Active console terminal window verifying automated parsing of user string context, host identifier, and administrative '#' hash privilege state boundaries.*

![Rocky Linux Hostname Customization Interface Verification](rocky-linux-hostname-modification.png)
*Figure 3: Active configuration workspace recording hostname adjustment validation strings via automated system controls (`hostnamectl`) paired with visual system text buffer operations.*

---

## 📂 Hands-on Case Study 2: Filesystem Navigation & Buffer Processing

This objective documents nested path construction, validation verification through custom directories, file replication rules, and string creation via interactive modal editors.

### 1. Hierarchical Directory Mapping
To analyze structural tracking frameworks, multiple target directories (`DIR1` and `DIR2`) were created, populated with reference files, and audited using the system `tree` utility.

```bash
tree /etc/DIR1 /etc/DIR2
```

![Linux Filesystem Tree Topology Layout](rocky-linux-filesystem-engineering.png)
*Figure 4: Terminal console workspace confirming directory structures, verification file parameters, file deletion, and direct input modifications using vi.*

```text
/etc/DIR1
└── file1
/etc/DIR2
├── file2
└── file3

2 directories, 3 files
```

### 2. Operational Transit Scenarios
*   **File Transfer Validation (`cp`):** Cloned `/etc/DIR1/file1` out into `/etc/DIR2` while simultaneously appending a custom identifier tag, outputting as `file3`.
```bash
    cp /etc/DIR1/file1 /etc/DIR2/file3
```
*   **Staging Isolation and Removal (`touch` / `rm`):** Anchored a temporary security tracking file `file4` within `DIR1` and subsequently cleared it to verify proper node destruction capabilities:
```bash
    touch /etc/DIR1/file4
    rm /etc/DIR1/file4
```

### 3. Text Editing Modifications via `vi`
To update configurations or append file parameters within production text areas, the interactive model framework of `vi` was deployed:
```bash
vi /etc/DIR2/file3
```

#### 🔄 Modal State Execution Lifecycle
[Command Mode] ──( Shift + I )──> [Insert Mode (Write: "HELLO CORVIT")]
▲                                       │
└───────────( Escape Key )──────────────┘
│
( Input: :wq )
▼
[Save Data & Quit to Shell]

1.  **Command Mode Initial Entry:** Initializing the file structure positions the terminal buffer within command interception constraints.
2.  **Insert Mode Transition:** Issued `Shift + I` to alter execution context, dropping the writing focus line directly to the beginning of the file.
3.  **Data Payload Entry:** Authored the verification tracking string: `"HELLO CORVIT"`.
4.  **Escape Protocol:** Clicked the `Escape` key to stop the editing write loop and return to baseline command listening.
5.  **Persistent Storage Commit:** Input the combined command sequence `:wq` to commit changes down to disk blocks and safely terminate the runtime screen space.

---

## 🗂️ Lecture Notes 3: Recursive Directory Operations, Hidden Nodes & File Content Inspection

This objective documents recursive directory replication and deletion, hidden node provisioning, nested parent-child allocation, brace expansion batch generation, wildcard extraction, and the core utilities used to read file contents.

### 1. Creating, Deleting & Copying Directories
*   **Recursive Replication (`cp -r`):** The `-r` switch is compulsory when copying directories.
```bash
    cp -r [source] [destination]
```
*   **Local Location Utility (`.`):** The dot represents the current working location and can be used as a destination.
```bash
    cp [source] .
```
*   **Non-Empty Directory Deletion (`rm -r`):** Removes a non-empty directory recursively and asks for confirmation on each contained file.
*   **Forced Recursive Deletion (`rm -rf`):** Deletes the entire directory forcefully and recursively without asking about each file inside it.
```bash
    rm -rf [directory]
```
*   **Wildcard Mass Deletion (`rm -rf *`):** The `*` wildcard targets everything in the current location.
```bash
    rm -rf *
```

### 2. Hidden Directories & Files
```bash
mkdir .[directory]    # make a hidden directory
touch .[file]         # make a hidden file
ls -a                 # see hidden files and directories
ls -al                # see hidden files and directories in long listing format
```

### 3. Parental Relationships & Batch Generation
*   **Nested Allocation (`mkdir -p`):** Creates directories inside directories in a single command.
*   **Hierarchy Output (`ls -R`):** Outputs parent-child directory relationships.
*   **Brace Expansion:** Generates sequences of directories or files in one command.
*   **Wildcard Replication (`cp -r`):** Copies everything in a directory, or only files matching an extension, to a destination.
```bash
    mkdir -p a/b/c/d/e
    ls -R
    mkdir /dir/{1..10}                  # make 10 directories
    touch /dir/{a..h}                   # make files from a to h
    cp -r /dir/* [destination]          # copy everything in a directory to destination
    cp -r /etc/*.conf [destination]     # copy all .conf files in a directory to destination
```

### 4. Commands to Read Contents of a File
| Command | Output Behavior |
| :--- | :--- |
| **`cat`** | Detail view of the full file |
| **`more`** | Page-by-page view |
| **`head`** | Shows the first ten lines of the file |
| **`tail`** | Shows the last ten lines of the file |
| **`nl`** | Shows lines with sequence numbers |

---

## 🧪 Hands-on Case Study 3: Recursive Operations, Hidden Nodes & File Inspection

This objective practices recursive copy, hidden nodes, nested directories, brace expansion, wildcards, and file reading commands inside a safe scratch directory (`~/practice`).

### 1. Nested Directories & Hierarchy
```bash
mkdir ~/practice
cd ~/practice
mkdir -p a/b/c/d/e
ls -R
```
*   **Verification:** `ls -R` shows `a` containing `b`, `c`, `d`, and `e` in sequence.

### 2. Brace Expansion Batch Generation
```bash
mkdir dir
mkdir dir/{1..10}
touch dir/{a..h}
ls dir
```
*   **Verification:** `dir` contains 10 directories (`1` to `10`) and 8 files (`a` to `h`).

![Rocky Linux Nested Directories and Brace Expansion Verification](rocky-linux-nested-brace-expansion.png)
*Figure 5: Terminal console workspace verifying nested directory allocation via `mkdir -p`, recursive hierarchy output via `ls -R`, and batch node generation using brace expansion.*

### 3. Hidden Nodes
```bash
mkdir .secretdir
touch .secretfile
ls
ls -a
ls -al
```
*   **Verification:** `ls` hides both nodes, while `ls -a` and `ls -al` reveal them.

![Rocky Linux Hidden Nodes Enumeration](rocky-linux-hidden-nodes.png)
*Figure 6: Terminal console comparing standard `ls` output against `ls -a` and `ls -al`, revealing hidden directory and file nodes.*

### 4. Recursive Copy & Local Location Utility
```bash
mkdir backup backup2
cp -r dir backup
cp -r dir/* backup2
cp .secretfile .
```
*   **Verification:** `backup/dir` holds a full copy of `dir`, while `backup2` holds its contents directly.
*   **Note:** Copying a directory without `-r` returns an error.

### 5. Wildcard Extraction
```bash
mkdir confs
cp /etc/*.conf confs
ls confs
```
*   **Verification:** Only files ending in `.conf` appear in `confs`.

![Rocky Linux Recursive Copy and Wildcard Extraction](rocky-linux-recursive-copy-wildcard.png)
*Figure 7: Terminal console confirming recursive replication via `cp -r` and wildcard extraction of `.conf` files into the `confs` directory.*

### 6. Reading File Contents
```bash
cd ~/practice/confs
cat passwd
more passwd
head passwd
tail passwd
nl passwd
```
*   **Verification:** `cat` shows the full file, `more` pages it, `head` and `tail` show ten lines each, and `nl` numbers the lines.
