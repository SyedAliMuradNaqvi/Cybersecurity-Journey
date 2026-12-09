# 🐧 Linux & Systems Security Track

Welcome to the Linux & Systems Security track of my engineering portfolio. This track documents my hands-on Linux administration labs on Rocky Linux, covering the command line, users and permissions, storage, networking, and scripting.

To maintain network isolation, systems in this track are deployed in virtualized hypervisor topologies, primarily using host-only networks.

---

## 🗺️ Module Architecture & Navigation

### 🛠️ Core System Architecture & Provisioning
Establishes the foundational command-line footprint, unified filesystem navigation rules, and virtual system isolation baselines.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 01`** | [Secure Hypervisor Provisioning & Baseline Navigation](./01-rocky-linux-provisioning/) | Rocky Linux deployment, VMware VMnet1 Host-Only configurations (`Linux-Server-Corvit`), structural shell prompt parsing (`PS1`), identity evaluation (`whoami`, `su`), navigation and terminal utilities (`pwd`, `cd`, `clear`, `echo`), Absolute vs. Relative pathing mechanics, impact assessment of critical directories (`/etc`, `/usr`), user/password identity anchors (`/etc/passwd`, `/etc/shadow`), programmatically modifying system hostnames, bulk node allocation arrays (`mkdir`, `touch`), metadata directory auditing (`ls -ld`), file migration mechanics (`cp`, `mv`, `rm`), tree topology visualization mapping (`tree`), and visual buffer state adjustments using modal editing constraints (`vi`, `Shift + I`, `:wq`), plus recursive directory replication (`cp -r`), recursive and forced directory purging (`rm -r`, `rm -rf`, wildcard mass deletion), local working-directory anchoring (`.`), hidden node provisioning and enumeration (`mkdir .dir`, `touch .file`, `ls -a`, `ls -al`), nested parent-child tree allocation (`mkdir -p`, `ls -R`), brace expansion batch generation, wildcard bulk extraction by extension (`cp -r /etc/*.conf`), file content stream inspection (`cat`, `more`, `head`, `tail`, `nl`), and pattern matching with content measurement (`grep`, `wc`, `wc -m`, `wc -c`), validated through a hands-on case study within isolated scratch directories (`~/practice`, `~/PRACTICE`). | ✅ Deployed |

### ⚙️ Command Operators & Workflow Control
Establishes output redirection, command chaining, and conditional workflow control across single-line command sequences.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 02`** | [Command Operators, Redirection & Workflow Control](./02-command-operators/) | Output redirection (`>`), append redirection (`>>`), command separator behavior (`;`), pipe-based text stream chaining, logical OR backup fallbacks, and logical AND conditional workflow chaining (`&&`), validated through success and failure case comparisons. | ✅ Deployed |

### 🔐 User Privilege Enforcement
Establishes user identity types, group-based policy, login control, and permission boundaries for standard users.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 03`** | [User Privilege Enforcement: Users, Groups & File Permissions](./03-user-privilege-enforcement/) | Root, regular, and system user types with UID ranges, identity verification (`id`) and active shell checks, password management (`passwd`), account lifecycle and expiry policies (`useradd`, `usermod`, `chage`, `userdel`), primary and secondary group membership (`groupadd`, `-g`, `-G`), `/etc/passwd` record structure, login shell blocking (`nologin`), permission enforcement across user, group, and other levels (`chmod`, `ls -ld`), numeric permission handling, and ACL-based exceptions with mask review (`setfacl`, `getfacl`), validated through success and denial comparisons. | ✅ Deployed |

### 🗄️ Backup & Compression
Establishes backup strategy, archive creation and extraction, and file compression comparisons.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 04`** | [Backup & Compression](./04-backup-compression/) | Backup strategy (3-2-1 rule), disaster recovery planning concepts, archive creation and extraction (`tar -cf`, `tar -xf`), bzip2 and gzip compression and decompression, file size verification (`du -h`), validated through compression ratio comparison. | ✅ Deployed |

### ⏰ Scheduling System Tasks
Establishes time-based task automation using cron.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 05`** | [Scheduling System Tasks with Cron](./05-task-scheduling-cron/) | Cron daemon concepts, per-user crontab management (`crontab -e`, `crontab -l`, `crontab -r`), five-field time syntax (minute, hour, day, month, weekday), scheduled backups with `tar`, and reboot scheduling patterns using lists and wildcards, validated through hardware clock checks (`clock`). | ✅ Deployed |

### 💽 Disk Management
Establishes disk partitioning, file system creation, mounting, and persistent mount configuration.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 06`** | [Disk Management](./06-disk-management/) | Disk device naming (`/dev/sda`), cold and hot swappable disks, boot drive selection, disk inspection (`lsblk`, `fdisk -l`, `df -h`), partitioning with `fdisk`, file system creation (`mkfs.ext4`, `mkfs.xfs`), mount points and mounting (`mount`), and persistent mounts through `/etc/fstab`, validated through `lsblk -f` listings. | ✅ Deployed |

### 🧩 Logical Volume Management
Establishes flexible storage pooling and online volume resizing with LVM.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 07`** | [Logical Volume Management (LVM)](./07-logical-volume-management/) | Physical volumes, volume groups, and logical volumes (`pvcreate`, `vgcreate`, `lvcreate`), XFS file system creation and mounting on logical volumes, volume resizing with `lvextend` and `xfs_growfs`, and storage pooling across multiple disks with `vgextend`, validated through `df -h` and `lsblk` listings. | ✅ Deployed |

### 🔁 Swap Space
Establishes swap space as virtual memory, including creating, enabling, and expanding swap partitions.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 08`** | [Swap Space](./08-swap-space/) | Swap space concepts, memory and swap monitoring (`free -m`), swap partition creation (`fdisk`, `mkswap`), enabling and disabling swap (`swapon`, `swapoff`), and adding swap capacity, validated through `lsblk` and `free -m` listings. | ✅ Deployed |

### 🧠 Kernel & Modules
Establishes the kernel's file locations and the management of kernel modules.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 09`** | [Kernel & Modules](./09-kernel-modules/) | Kernel release check (`uname -r`), kernel files in `/boot`, module storage in `/lib/modules`, module listing and inspection (`lsmod`, `modinfo`), and module removal and reloading (`rmmod`, `modprobe`), validated through network connectivity tests (`ping`) with the `vmxnet3` driver unloaded and loaded. | ✅ Deployed |

### 🔍 Finding Files
Establishes file searching with real-time and database-based tools.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 10`** | [Finding Files: find and locate](./10-find-locate/) | Real-time searching with `find` and database searching with `locate`, database updates (`updatedb`), and `find` filters for name, type, emptiness, owner, and size (`-name`, `-type`, `-empty`, `-user`, `-size`), validated through a side-by-side comparison of both tools. | ✅ Deployed |

### 📈 Performance Management
Establishes monitoring of CPU, memory, disk, and network performance, along with process control.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 11`** | [Performance Management](./11-performance-management/) | The performance cycle (monitor, analyze, tune), process monitoring (`top`, `htop`, `pstree`), process termination (`pgrep`, `kill`, `pkill`), network monitoring (`iftop`, `nload`), system activity reporting (`sar`, `sysstat`), and storage and memory monitoring (`iostat`, `atop`, `vmstat`, `uptime`), validated through live readings of each tool. | ✅ Deployed |

### 🌐 Network Management
Establishes IP addressing, interface configuration, connectivity testing, and secure remote access.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 12`** | [Network Management](./12-network-management/) | VMware NAT (VMnet8) and host-only (VMnet1) networks, DHCP and manual addressing, interface inspection (`ip a`, `ifconfig`, `nmcli device`), static IP configuration with `nmcli connection`, connectivity testing (`ping`) in both directions, and SSH remote access with `sshd` configuration, validated through ping tests and a root SSH session. | ✅ Deployed |

### 📦 Package Management
Establishes software installation, dependency handling, and package removal.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 13`** | [Package Management](./13-package-management/) | Package management concepts (packages, repositories, low-level and high-level tools), a comparison of `rpm`, `yum`, and `dnf`, package queries, installation, and removal with `rpm` (`-q`, `-i`, `-e`), package downloads with `yum download`, dependency failures with `rpm` compared against automatic dependency resolution with `yum install` and `dnf install`, validated through `httpd`, `wireshark`, and `nginx` examples. | ✅ Deployed |

### 📜 Shell Scripting
Establishes how the shell works and how to automate tasks with bash scripts.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenets | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 14`** | [Shell Scripting](./14-shell-scripting/) | Shell architecture and shell types (`bash`, `sh`, `ksh`, `csh`), script structure (shebang, comments, commands, statements), script creation and execution (`nano`, `chmod a+x`, `./`), variables, user input (`read`) and output (`echo`), and control flow with `if`/`else` and `for` loops, validated through seven working scripts. | ✅ Deployed |

### 🔥 Linux Host Security
Establishes host-based network filtering and mandatory access control.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenants | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 15`** | [Linux Host Security: Firewall & SELinux](./15-firewall-selinux/) | The move from `iptables` to `firewalld`, zones and default services, firewall service management (`systemctl`), permanent service and port rules (`firewall-cmd`), listening port checks (`netstat -atnp`), SELinux modes (enforcing, permissive, disabled), mode changes through the configuration file and `setenforce`, and SELinux booleans (`getsebool`, `setsebool -P`), validated through live rule and mode changes. | ✅ Deployed |

### 🐳 Docker Containers
Establishes container concepts and running containers with Docker.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenants | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 16`** | [Docker Containers](./16-docker-containers/) | Container concepts and benefits, containers compared with virtual machines, Docker and its container lifecycle, Docker installation through the Docker repository (`dnf config-manager`, `dnf install`), Docker service management (`systemctl`), and running a first container (`docker run`, `docker ps -a`), validated through the `hello-world` container. | ✅ Deployed |

### 👑 Sudo Access
Establishes controlled administrative access for standard users.

| Lab Code | Laboratory Exercise | Focus & Core Technical Tenants | Status |
| :--- | :--- | :--- | :--- |
| **`Lab 17`** | [Sudo Access](./17-sudo-access/) | Granting `sudo` through the `wheel` group and the sudoers file, safe editing with `visudo`, sudoers rule syntax, `sudo` with and without a password (`NOPASSWD`, `sudo -k`), limiting a user to a specific command, and auditing `sudo` use in `/var/log/secure`, validated through allowed and refused commands. | ✅ Deployed |

---

## 🛠️ Track Technical Toolkit
*   **Platform:** Rocky Linux (RHEL downstream), VMware Workstation Pro, host-only network isolation (`VMnet1`)
*   **Filesystem & Navigation:** Unified filesystem layout (`/`, `/root`, `/etc`), `pwd`, `cd`, `ls`, `tree`, hidden files, directory metadata auditing (`ls -ld`)
*   **File & Directory Operations:** `mkdir`, `touch`, `cp`, `mv`, `rm`, recursive operations, wildcards, brace expansion
*   **Text Editing, Inspection & Search:** `vi`, `nano`, `hostnamectl`, `cat`, `more`, `head`, `tail`, `nl`, `grep`, `wc`, `find`, `locate`, `updatedb`
*   **Command Operators:** Output and append redirection (`>`, `>>`), command separator (`;`), pipe, logical OR, logical AND (`&&`)
*   **Identity & Access Control:** Root and standard user privilege levels, `id`, `passwd`, `useradd`, `usermod`, `userdel`, `chage`, `groupadd`, login shell control (`nologin`), `chmod`, ACLs (`setfacl`, `getfacl`)
*   **Backup & Automation:** 3-2-1 backup rule, `tar`, `bzip2`, `gzip`, `du -h`, `crontab`, `clock`
*   **Storage Management:** `fdisk`, `lsblk`, `df -h`, `mkfs`, `mount`, `/etc/fstab`, LVM (`pvcreate`, `vgcreate`, `vgextend`, `lvcreate`, `lvextend`, `xfs_growfs`, `pvdisplay`, `vgdisplay`, `lvdisplay`), swap (`mkswap`, `swapon`, `swapoff`, `free -m`)
*   **Kernel & Modules:** `uname -r`, `lsmod`, `modinfo`, `rmmod`, `modprobe`, `/boot`, `/lib/modules`
*   **Performance Monitoring:** `top`, `htop`, `pstree`, `pgrep`, `kill`, `pkill`, `iftop`, `nload`, `sar`, `iostat`, `atop`, `vmstat`, `uptime`
*   **Network Management:** `ip a`, `ifconfig`, `nmcli`, `ping`, `ssh`, `sshd`
*   **Package Management:** `rpm -q`, `rpm -i`, `rpm -e`, `yum download`, `yum install`, `dnf install`
*   **Shell Scripting:** `bash`, shebang, `echo`, `read`, variables, `if`/`else`, `for`, `chmod a+x`
*   **Host Security:** `firewalld`, `firewall-cmd`, `netstat`, `sestatus`, `getenforce`, `setenforce`, `getsebool`, `setsebool`
*   **Docker Containers:** `dnf config-manager`, `docker --version`, `docker run`, `docker ps -a`, `systemctl` for the Docker service
*   **Sudo Access:** `sudo`, `sudo -k`, `visudo`, `/etc/sudoers`, `wheel` group, `/var/log/secure`
