# Lab 09: Kernel & Modules

## 📝 Lab Overview
This laboratory documents where the Linux kernel and its modules are stored, and how modules are inspected, removed, and loaded. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers checking the kernel release, listing loaded modules, and removing and reloading the `vmxnet3` network module to show its effect on connectivity.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`

---

## 🔍 Deep-Dive: Understanding the Kernel & Its Modules

### 1. Kernel and Modules
The kernel is the core of the operating system. A kernel module is a loadable piece of the kernel, such as the driver for a hardware device. The `vmxnet3` module handles networking for the virtual network adapters of this server.

### 2. Where Things Live
| Item | Location | Command |
| :--- | :--- | :--- |
| **Kernel release** | Reported by the running kernel | `uname -r` |
| **Kernel files** | `/boot` | `ls /boot` |
| **Kernel modules** | `/lib/modules` | `ls /lib/modules` |
| **Loaded modules** | The memory of the running kernel | `lsmod` |

*   `/boot` holds the kernel image (`vmlinuz`), its supporting files, and the boot loader files.
*   `/lib/modules` has a directory named after each kernel release.

### 3. Loaded vs. Stored Modules
*   `rmmod` removes a module from the memory of the running kernel only. The module file stays on disk under `/lib/modules`.
*   `modprobe` loads the module back into memory.
*   The module file itself must not be deleted, because without it the module cannot be loaded again. If it has to be taken out of its location, it should be moved rather than deleted.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to locate the kernel and manage its modules:

### 🧬 Kernel Information
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`uname -r`** | Displays the release of the running kernel. | `uname -r` |
| **`ls /boot`** | Lists the kernel files stored in `/boot`. | `ls /boot` |
| **`ls /lib/modules`** | Lists the kernel modules directory, which has a folder for each kernel release. | `ls /lib/modules` |

### 🧩 Module Management
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`lsmod`** | Lists the modules currently loaded in the kernel. | `lsmod \| grep "vmxnet3"` |
| **`modinfo [module]`** | Displays the details of a module, including the actual location of its file. | `modinfo vmxnet3` |
| **`rmmod [module]`** | Removes a module from the memory of the running kernel. | `rmmod vmxnet3` |
| **`modprobe [module]`** | Loads a module back into the kernel. | `modprobe vmxnet3` |

### 🌐 Network Verification
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`ping [address]`** | Tests connectivity to a host. `Ctrl + C` stops it. | `ping 8.8.8.8` |
| **`ifconfig`** | Displays the network interfaces and their addresses. | `ifconfig` |

---

## 🔧 Hands-on Case Study: Locating the Kernel & Its Modules

This objective documents finding the kernel release, its files, and its modules, and confirming the network module is loaded.

```bash
uname -r
ls /boot
ls /lib/modules
lsmod | grep "vmxnet3"
ping 8.8.8.8
ifconfig
```
*   **Verification:** `uname -r` shows the kernel release `6.12.0-211.16.1.el10_2.0.1.x86_64`. `ls /boot` lists the kernel image `vmlinuz-6.12.0-211.16.1.el10_2.0.1.x86_64` with its supporting files, and `/lib/modules` has a directory named after the same release.
*   **Module Check:** `lsmod` shows `vmxnet3` is loaded. `ping 8.8.8.8` gets replies, and `ifconfig` lists the interfaces `ens160` and `ens192`.

![Rocky Linux Kernel and Modules Locations](rocky-linux-kernel-modules-location.png)
*Figure 1: Terminal console showing the kernel release, the kernel files in `/boot`, the modules directory, the loaded `vmxnet3` module, a working `ping`, and the network interfaces.*

---

## 📂 Hands-on Case Study 2: Removing & Reloading a Kernel Module

This objective documents removing the `vmxnet3` network module from the running kernel and loading it back.

```bash
rmmod vmxnet3
ping 8.8.8.8
modprobe vmxnet3
ping 8.8.8.8
modinfo vmxnet3
```

| Step | Command | Ping Result |
| :--- | :--- | :--- |
| **Module loaded** | none | Replies received |
| **Module removed** | `rmmod vmxnet3` | "Network is unreachable" |
| **Module loaded again** | `modprobe vmxnet3` | Replies received, 0% packet loss |

*   **Verification:** after `rmmod`, `ping` fails because `vmxnet3` handles the networking. After `modprobe`, the pings succeed again, with 3 packets transmitted and 3 received.
*   **Note:** only the module in memory was removed and loaded again. The module file stays under `/lib/modules`, and `modinfo vmxnet3` shows its actual location.

![Rocky Linux Module Removal and Reload](rocky-linux-module-remove-reload.png)
*Figure 2: Terminal console removing the `vmxnet3` module with `rmmod`, showing the failed `ping`, and loading it back with `modprobe` to restore connectivity.*
