# Lab 07: Logical Volume Management (LVM)

## 📝 Lab Overview
This laboratory documents Logical Volume Manager (LVM), which pools disk partitions into flexible storage that can be resized. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers creating physical volumes, a volume group, and a logical volume, installing and mounting a file system on it, and growing it first inside the volume group and then by adding a second disk.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01 and the extra disks added in Lab 06.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Disks Used:** `/dev/sdb` and `/dev/sdc`, 40 GB each, from Lab 06

---

## 🔍 Deep-Dive: Understanding LVM

### 1. What LVM Is
LVM groups partitions from one or more hard disks into a single storage pool, from which volumes are created. A volume can span several hard disks.
*   **Flexible Resizing:** volumes can be extended while in use, without downtime.
*   **Storage Pooling:** the space of several disks is managed as one pool.
*   **Note:** pooling spreads a volume across disks but does not protect against a disk failure on its own, so backups are still needed.

### 2. LVM Building Blocks
| Layer | Abbreviation | Created With | Verified With |
| :--- | :--- | :--- | :--- |
| **Physical Volume** | PV | `pvcreate` | `pvdisplay` |
| **Volume Group** | VG | `vgcreate` | `vgdisplay` |
| **Logical Volume** | LV | `lvcreate` | `lvdisplay` |

*   **PV Name:** it cannot be changed and is always the same as the partition name, such as `/dev/sdb1`.
*   **VG Name:** it can be changed.
*   **LV Name:** a logical volume is addressed as `/dev/[volume group]/[logical volume]`, such as `/dev/vg1/lv1`.
*   **Extending:** a PV is not extended. Extra capacity comes from adding another PV to the VG, while the VG and the LV can both be extended.

### 3. The Layered Workflow
Physical disks hold partitions, partitions become PVs, PVs form a VG, an LV is carved from the VG, and a file system goes on the LV. The workflow resembles Lab 06 disk management, with the PV, VG, and LV steps inserted between the partitions and the file systems.

| Step | Action | Tool |
| :--- | :--- | :--- |
| **1** | Create partitions | `fdisk` |
| **2** | Create physical volumes | `pvcreate` |
| **3** | Create a volume group | `vgcreate` |
| **4** | Create a logical volume | `lvcreate` |
| **5** | Install a file system | `mkfs.xfs` |
| **6** | Create a mount point and mount | `mkdir -p`, `mount` |

### 4. Growing a Volume
Growing a volume takes two steps. First the LV is extended with `lvextend`, then the file system is grown with `xfs_growfs`. If the VG has no free space left, a new PV is added to the VG with `vgextend` first.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to build, mount, and resize logical volumes:

### 💽 Preparation & Verification
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`umount [partition]`** | Detaches a mounted file system, which is required before its partition is deleted. | `umount /dev/sdb1` |
| **`fdisk [disk]`** | Deletes the old partitions and creates the new one. | `fdisk /dev/sdb` |
| **`df -h`** | Displays disk space details, including the size of the mounted logical volume. | `df -h` |
| **`lsblk`** | Lists disks and partitions, showing logical volumes with the type `lvm`. | `lsblk` |

### 🧱 Physical Volumes
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`pvcreate [partition]`** | Creates a physical volume on a partition. | `pvcreate /dev/sdb1` |
| **`pvdisplay`** | Displays the details of physical volumes. | `pvdisplay` |

### 🗃️ Volume Groups
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`vgcreate [vg] [pv]`** | Creates a volume group from a physical volume. | `vgcreate vg1 /dev/sdb1` |
| **`vgextend [vg] [pv]`** | Adds another physical volume to an existing volume group, increasing its capacity. | `vgextend vg1 /dev/sdc1` |
| **`vgdisplay`** | Displays the details of volume groups. | `vgdisplay` |

### 💾 Logical Volumes
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`lvcreate -L [size] -n [name] [vg]`** | Creates a logical volume of the given size in a volume group. `-L` sets the size and `-n` sets the name. | `lvcreate -L +10G -n lv1 vg1` |
| **`lvextend -L [+size] [lv]`** | Extends the size of a logical volume. | `lvextend -L +20G /dev/vg1/lv1` |
| **`lvdisplay`** | Displays the details of logical volumes. | `lvdisplay` |

### 🗂️ File Systems & Mounting
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`mkfs.xfs [lv]`** | Installs an XFS file system on a logical volume. | `mkfs.xfs /dev/vg1/lv1` |
| **`mkdir -p [mount point]`** | Creates the mount point directory. | `mkdir -p /mnt/bigdata` |
| **`mount [lv] [mount point]`** | Attaches the logical volume to its mount point. | `mount /dev/vg1/lv1 /mnt/bigdata` |
| **`xfs_growfs [mount point]`** | Grows a mounted XFS file system to fill its extended logical volume. | `xfs_growfs /mnt/bigdata` |

---

## 🔧 Hands-on Case Study: Preparing the Disk

This objective documents clearing the old Lab 06 partitions on `sdb` and creating a single 40 GB partition for LVM.

```bash
umount /dev/sdb1
umount /dev/sdc1
fdisk /dev/sdb
lsblk
```
Inside `fdisk`, the old partitions are deleted and one new partition fills the disk:
```text
d        delete a partition, repeated for each old partition
n        new partition
p        primary partition
1        partition number
Enter    default first sector
Enter    default last sector, the whole 40 GB
w        write the changes and exit
```
*   **Verification:** `lsblk` shows `sdb` with a single 40G partition, `sdb1`.
*   **Note:** the old mounts of `sdb` and `sdc` are unmounted first, since a mounted partition cannot be deleted safely.

---

## 📂 Hands-on Case Study 2: Creating & Mounting a Logical Volume

This objective documents building the three LVM layers on `sdb1` and mounting the result.

| Layer | Name | Size |
| :--- | :--- | :--- |
| **PV** | `/dev/sdb1` | 40G |
| **VG** | `vg1` | 40G |
| **LV** | `/dev/vg1/lv1` | 10G |

```bash
pvcreate /dev/sdb1
pvdisplay
vgcreate vg1 /dev/sdb1
vgdisplay
lvcreate -L +10G -n lv1 vg1
lvdisplay
mkfs.xfs /dev/vg1/lv1
mkdir -p /mnt/bigdata
mount /dev/vg1/lv1 /mnt/bigdata
df -h
lsblk
```
*   **Verification:** each create command reports success. `df -h` lists `/dev/mapper/vg1-lv1` at 10G mounted on `/mnt/bigdata`, and `lsblk` shows `vg1-lv1` of type `lvm` under `sdb1`.
*   **Note:** `/dev/vg1/lv1` and `/dev/mapper/vg1-lv1` are two names for the same logical volume.

![Rocky Linux LVM Volume Creation](rocky-linux-lvm-create-volumes.png)
*Figure 1: Terminal console creating a physical volume, a volume group, and a 10G logical volume with `pvcreate`, `vgcreate`, and `lvcreate`, then installing an XFS file system and mounting it on `/mnt/bigdata`.*

![Rocky Linux LVM Mount Verification](rocky-linux-lvm-verify-mount.png)
*Figure 2: Terminal console verifying the mounted 10G logical volume `vg1-lv1` with `df -h` and `lsblk`.*

---

## 🧪 Hands-on Case Study 3: Extending a Logical Volume by 20G

This objective documents adding 20G to the volume using free space already in the volume group.

```bash
lvextend -L +20G /dev/vg1/lv1
xfs_growfs /mnt/bigdata
df -h
lsblk
```
*   **Verification:** `lvextend` reports the size changed from 10.00 GiB to 30.00 GiB, and `xfs_growfs` reports the data blocks changed from 2621440 to 7864320. `lsblk` shows `vg1-lv1` at 30G.
*   **Note:** `lvextend` grows the logical volume but not the file system, so `df -h` keeps showing 10G until `xfs_growfs` runs. The file system is grown, not created again.

![Rocky Linux LVM Volume Extension](rocky-linux-lvm-extend-volume.png)
*Figure 3: Terminal console extending `lv1` by 20G with `lvextend` and growing the XFS file system with `xfs_growfs`, with `lsblk` showing the new 30G size.*

---

## 🛡️ Hands-on Case Study 4: Adding a Second Disk to the Pool

This objective documents adding 40G more when the volume group has no room left. The 40G volume group already holds the 30G logical volume, so only 10G is free, and a second physical volume is needed.

```bash
fdisk /dev/sdc
pvcreate /dev/sdc1
vgextend vg1 /dev/sdc1
lvextend -L +40G /dev/vg1/lv1
xfs_growfs /mnt/bigdata
df -h
lsblk
```
*   **Disk Preparation:** the old partitions on `sdc` are removed with `fdisk` and one 40G partition, `sdc1`, is created, using the same prompt flow as the first case study.
*   **Verification:** `vgextend` reports the volume group was extended, and `lvextend` reports the size changed from 30.00 GiB to 70.00 GiB. `xfs_growfs` reports the data blocks changed from 7864320 to 18350080, and `lsblk` shows `vg1-lv1` at 70G under both `sdb1` and `sdc1`, so the volume now spans two disks.

| Stage | Operation | Logical Volume Size |
| :--- | :--- | :--- |
| **Created** | `lvcreate -L +10G` | 10G |
| **Case 1** | `lvextend -L +20G` | 30G |
| **Case 2** | `vgextend`, then `lvextend -L +40G` | 70G |

![Rocky Linux LVM Second Disk Expansion](rocky-linux-lvm-add-second-disk.png)
*Figure 4: Terminal console adding `/dev/sdc1` to `vg1` with `vgextend`, extending `lv1` by 40G, and growing the file system, with `lsblk` showing the 70G volume spanning two disks.*
