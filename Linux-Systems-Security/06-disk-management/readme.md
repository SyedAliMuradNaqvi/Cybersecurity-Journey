# Lab 06: Disk Management

## 📝 Lab Overview
This laboratory documents how disks are represented in Linux and how a new disk is prepared for use. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers adding virtual disks, setting the boot drive, partitioning with `fdisk`, installing file systems, mounting them, and making the mounts persistent through `/etc/fstab`.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Boot Disk:** 30 GB NVMe disk holding the Linux installation
*   **Added Storage:** three 40 GB SATA hard disks (`/dev/sda`, `/dev/sdb`, `/dev/sdc`)

---

## 🔍 Deep-Dive: Understanding Linux Disk Management

### 1. Disks as Files
In Linux everything is a file, so disks are represented as files too.

| Device | Meaning |
| :--- | :--- |
| **`/`** | The root of the filesystem. In Windows the first drive is `C:`, and in Linux it is the root `/`. |
| **`/dev/sda`** | The first disk |
| **`/dev/sdb`** | The second disk |
| **`/dev/sdc`** | The third disk |

*   Only root has access to disk management tasks.
*   `fdisk` is the common tool for disk management, and `df -h` shows disk space details.

### 2. Adding Disks to a Server
*   **Cold Swappable:** done on virtual servers, where a disk is added after the machine is powered off.
*   **Hot Swappable:** done on physical servers, where hard disks are added without turning the machine off.
*   **Boot Drive:** the disk on which Linux is installed has to be the primary boot drive, which is set in the BIOS.

### 3. From New Disk to Usable Storage
| Step | Action | Tool |
| :--- | :--- | :--- |
| **1** | Create partitions | `fdisk` |
| **2** | Install file systems | `mkfs` |
| **3** | Create mount points | `mkdir -p` |
| **4** | Mount the file systems | `mount` |
| **5** | Make the mounts persistent | `/etc/fstab` |

*   A **mount point** is the directory through which a partition is accessed.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to inspect, partition, format, and mount disks:

### 💽 Disk Inspection
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`df -h`** | Displays disk space details in a user-friendly format. | `df -h` |
| **`lsblk`** | Lists disks and their partitions in a tree layout. | `lsblk` |
| **`lsblk -f`** | Adds the file system type, UUID, free space, and mount points to the listing. | `lsblk -f` |
| **`cat /proc/partitions`** | Displays the partitions known to the kernel. | `cat /proc/partitions` |
| **`fdisk -l`** | Shows the details of all disks and their partitions. | `fdisk -l` |

### 🧱 Partitioning
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`fdisk [disk]`** | Opens the partition utility for a disk, which can create, delete, and manage partitions. | `fdisk /dev/sda` |
| **`m` / `n` / `d` / `p` / `w`** | *(Inside fdisk)* `m` prints the help menu, `n` creates a new partition, `d` deletes a partition, `p` prints the partition table, and `w` writes the changes to disk. | Help, new partition, delete, print table, and save |

### 🗂️ File Systems & Mounting
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`ls /sbin/mkfs*`** | Lists the file system types that can be created. | `ls /sbin/mkfs*` |
| **`mkfs.ext4 [partition]`** | Installs an ext4 file system on a partition. | `mkfs.ext4 /dev/sda1` |
| **`mkfs.xfs [partition]`** | Installs an xfs file system on a partition. | `mkfs.xfs /dev/sdb1` |
| **`mkdir -p [mount point]`** | Creates a mount point directory, including any missing parent directories. | `mkdir -p /mnt/projects` |
| **`mount [partition] [mount point]`** | Attaches a file system to a mount point. | `mount /dev/sda1 /mnt/projects` |
| **`mount \| grep /mnt`** | Filters the list of mounted file systems down to those under `/mnt`. | `mount \| grep /mnt` |

### 📝 Persistent Configuration
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`vi /etc/fstab`** | Edits the file that lists the file systems to mount at boot, using `vi` or `nano`. | `vi /etc/fstab` |
| **`cat /etc/fstab`** | Displays the contents of the mount configuration file. | `cat /etc/fstab` |

---

## 🔧 Hands-on Case Study: Adding Virtual Disks & Setting the Boot Drive

This objective documents adding three disks to the virtual server and confirming the boot drive.

1.  Power off the Linux server.
2.  In the virtual machine settings, add three SATA hard disks of 40 GB each.
3.  In the BIOS, make the disk where Linux is installed the primary boot drive.
4.  Power on the server and verify the disks:
    ```bash
    lsblk
    cat /proc/partitions
    ```
*   **Verification:** the three new 40 GB disks appear as `sda`, `sdb`, and `sdc` next to the NVMe boot disk.

![VMware Virtual Disk Settings](rocky-linux-vm-disk-settings.png)
*Figure 1: VMware Workstation Pro hardware settings listing the three added 40 GB SATA hard disks next to the 30 GB NVMe boot disk.*

![Rocky Linux BIOS Boot Order](rocky-linux-bios-boot-order.png)
*Figure 2: BIOS boot menu with the NVMe disk, where Linux is installed, listed first under Hard Drive ahead of the three VMware SATA drives.*

---

## 📂 Hands-on Case Study 2: Partitioning Disks with fdisk

This objective documents splitting each 40 GB disk into two 20 GB partitions.

```bash
fdisk /dev/sda
fdisk /dev/sdb
fdisk /dev/sdc
lsblk
```
Each `fdisk` session follows the same prompt flow:
```text
n        new partition
p        primary partition
1        partition number
Enter    default first sector
+20G     last sector, set by size
```
*   **Second Partition:** the same steps are repeated with partition number `2`, and `w` then writes the changes to disk.
*   **Verification:** `lsblk` shows `sda`, `sdb`, and `sdc` as 40G disks, each containing two 20G partitions (`sda1` and `sda2`, `sdb1` and `sdb2`, `sdc1` and `sdc2`).
*   **Note:** at the partition type prompt, the choices are primary and extended, and primary was selected.

![Rocky Linux Disk Partitions](rocky-linux-disk-partitions.png)
*Figure 3: Terminal console listing the three 40G disks, each divided into two 20G partitions, with `lsblk`.*

---

## 🧪 Hands-on Case Study 3: File Systems & Mounting

This objective documents installing a file system on the first partition of each disk and mounting it.

| Partition | File System | Mount Point |
| :--- | :--- | :--- |
| **`/dev/sda1`** | ext4 | `/mnt/projects` |
| **`/dev/sdb1`** | xfs | `/mnt/backup` |
| **`/dev/sdc1`** | ext4 | `/mnt/data` |

```bash
ls /sbin/mkfs*
mkfs.ext4 /dev/sda1
mkfs.xfs /dev/sdb1
mkfs.ext4 /dev/sdc1
lsblk -f
mkdir -p /mnt/projects
mkdir -p /mnt/backup
mkdir -p /mnt/data
mount /dev/sda1 /mnt/projects
mount /dev/sdb1 /mnt/backup
mount /dev/sdc1 /mnt/data
lsblk -f
```
*   **Verification:** `lsblk -f` lists `ext4` on `sda1`, `xfs` on `sdb1`, and `ext4` on `sdc1`, each with its UUID, free space, and mount point.
*   **Note:** the second 20G partition on each disk has no file system yet.
*   **Note:** mounts made with `mount` are removed after a reboot, so the next case study makes them persistent.

![Rocky Linux File Systems and Mount Points](rocky-linux-filesystems-mounts.png)
*Figure 4: Terminal console mounting the three partitions with `mount` and confirming file system types, UUIDs, and mount points with `lsblk -f`.*

---

## 🛡️ Hands-on Case Study 4: Making Mounts Persistent with `/etc/fstab`

This objective documents adding the three partitions to `/etc/fstab` so they are mounted automatically at boot.

1.  Copy the UUID of each partition from the `lsblk -f` output.
2.  Open `/etc/fstab` with `vi` or `nano`, paste one line per partition, then save and quit.
    ```bash
    vi /etc/fstab
    cat /etc/fstab
    ```
Each added line follows this format:
```text
UUID=[uuid of sda1]  /mnt/projects  ext4  defaults  0 0
UUID=[uuid of sdb1]  /mnt/backup    xfs   defaults  0 0
UUID=[uuid of sdc1]  /mnt/data      ext4  defaults  0 0
```
*   **Fields:** each line holds the device identified by UUID, the mount point, the file system type, the mount options, the dump flag, and the file system check order.
*   **Verification:** `cat /etc/fstab` shows the three new lines below the existing entries for `/`, `/boot`, and swap.
*   **Note:** the file's own comment advises running `systemctl daemon-reload` after editing it, to update the systemd units generated from it.

![Rocky Linux Persistent Mounts in fstab](rocky-linux-fstab-persistent-mounts.png)
*Figure 5: Terminal console showing `/etc/fstab` with the UUID entries for `/mnt/projects`, `/mnt/backup`, and `/mnt/data`.*
