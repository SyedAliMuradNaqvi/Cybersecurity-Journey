# Lab 08: Swap Space

## 📝 Lab Overview
This laboratory documents swap space, which is disk space used as virtual RAM when physical memory is full. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers checking memory with `free -m`, creating a swap partition with `mkswap`, enabling it with `swapon`, and adding more swap space later.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Boot Disk:** 30 GB NVMe disk holding the Linux installation
*   **Added Storage:** two new 30 GB hard disks (`/dev/sda` and `/dev/sdb`), with `/dev/sdb` used for swap in this lab
*   **Note:** these are new disks, separate from the 40 GB disks used in Labs 06 and 07.

---

## 🔍 Deep-Dive: Understanding Swap Space

### 1. What Swap Space Is
A swap partition is a dedicated area on disk used as virtual RAM when physical RAM is full, preventing crashes.
*   Improves stability but is slower than RAM.
*   Created with `mkswap`.
*   Not a regular mounted file system, so it has no mount point.
*   Enabled with `swapon` and disabled with `swapoff` as needed.
*   Shows in `free -m` output under "Swap".

### 2. Reading `free -m`
The `-m` switch displays the values in MiB.

| Column | Meaning |
| :--- | :--- |
| **`total`** | Total memory or swap |
| **`used`** | Memory in use, which already leaves out the cache |
| **`free`** | Memory not used at all |
| **`buff/cache`** | Memory used for caching, which the system can reclaim |
| **`available`** | Estimate of the memory still available to applications |

### 3. The Swap Workflow
| Step | Action | Tool |
| :--- | :--- | :--- |
| **1** | Create a partition | `fdisk` |
| **2** | Format it as swap | `mkswap` |
| **3** | Enable it | `swapon` |
| **4** | Verify | `lsblk`, `free -m` |

*   The workflow is similar to Lab 06, but swap has no regular file system and no mount point.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to check memory and create swap space:

### 🧠 Memory Inspection
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`free -m`** | Displays memory and swap details in MiB. | `free -m` |
| **`lsblk`** | Lists disks and partitions. Active swap partitions show `[SWAP]` as their mount point. | `lsblk` |

### 🧱 Partitioning
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`fdisk [disk]`** | Creates the partition that will hold the swap space. | `fdisk /dev/sdb` |

### 🔁 Swap Management
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`mkswap [partition]`** | Formats a partition as swap space and prints its UUID. | `mkswap /dev/sdb1` |
| **`swapon [partition]`** | Enables a swap partition. | `swapon /dev/sdb1` |
| **`swapoff [partition]`** | Disables a swap partition. | Disabling swap space |

---

## 🔧 Hands-on Case Study: Creating a 10G Swap Partition

This objective documents creating a 10G partition on `sdb`, turning it into swap space, and enabling it.

```bash
fdisk /dev/sdb
mkswap /dev/sdb1
swapon /dev/sdb1
lsblk
free -m
```
Inside `fdisk`, the partition is created with this prompt flow:
```text
n        new partition
p        primary partition
1        partition number
Enter    default first sector
+10G     last sector, set by size
w        write the changes and exit
```
*   **Verification:** `mkswap` reports a 10 GiB swap space with its UUID. `lsblk` shows `sdb1` at 10G with `[SWAP]` as its mount point, and `free -m` shows the Swap total with nothing used yet.
*   **Note:** the Swap total of 13311 includes the system's own 3G swap volume, `rl-swap`, as well as the new 10G partition.

![Rocky Linux 10G Swap Partition](rocky-linux-swap-10g.png)
*Figure 1: Terminal console creating a 10G swap partition on `sdb1` with `mkswap`, enabling it with `swapon`, and verifying it with `lsblk` and `free -m`.*

---

## 📂 Hands-on Case Study 2: Adding 6G More Swap Space

This objective documents adding a second swap partition while the system is running.

```bash
fdisk /dev/sdb
mkswap /dev/sdb2
swapon /dev/sdb2
lsblk
free -m
```
The `fdisk` prompt flow is the same, with partition number `2` and a size of `+6G`.
*   **Verification:** `mkswap` reports a 6 GiB swap space. `lsblk` shows both `sdb1` and `sdb2` as `[SWAP]`, and the Swap total in `free -m` grows from 13311 to 19455.

![Rocky Linux Additional 6G Swap Partition](rocky-linux-swap-add-6g.png)
*Figure 2: Terminal console adding a second 6G swap partition on `sdb2`, with `lsblk` showing both partitions as swap and `free -m` showing the larger swap total.*
