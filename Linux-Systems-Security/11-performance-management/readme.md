# Lab 11: Performance Management

## 📝 Lab Overview
This laboratory documents the tools used to monitor the performance of a Rocky Linux server and to control its processes. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers CPU and process monitoring, terminating processes, network monitoring, system activity reporting with `sar`, and storage and memory monitoring.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Internet Access:** the NAT adapter, used to download the extra tools

---

## 🔍 Deep-Dive: Understanding Performance Management

### 1. The Performance Cycle
Performance work follows a continuous cycle: **Monitor, Analyze, Tune, Repeat**.
*   **Rule #1:** measure first, change one thing, and verify the improvement.
*   **Graphical Option:** `gnome-system-monitor` is the task manager of Linux and offers the same monitoring through a graphical tool.

### 2. Finding the Bottleneck
| Resource | Bottleneck Indicator | Primary Tools |
| :--- | :--- | :--- |
| **CPU** | Load average greater than the core count, high `%us` | `top`, `htop` |
| **Memory** | Excessive swapping (`si` and `so` in `vmstat`) | `free -h`, `vmstat` |
| **Disk** | `%util` near 100%, long `await` | `iostat -x 1` |
| **Disk Space** | Filesystems approaching capacity | `df -h` |
| **Network** | Packet drops, retransmits | `iftop`, `nload` |
| **System** | Overall load across CPU, memory, I/O, and processes | `vmstat 1`, `uptime` |

### 3. Process States
The **S** column in `top` shows the state of each process.

| State | Meaning |
| :--- | :--- |
| **`S`** | Sleeping, waiting for work |
| **`R`** | Running |
| **`Z`** | Zombie, a process that has finished but still holds an entry in the process table. It is neither fully alive nor fully removed, which makes it worth investigating. |

### 4. Installing Extra Tools
Rocky Linux ships with a bare-minimum set of packages, so the base system stays small. Extra tools are installed with `dnf`, the package manager. The `epel-release` package provides Extra Packages for Enterprise Linux and is installed first.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to monitor performance and control processes:

### 📦 Installing Tools
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
|
