# Lab 04: Backup & Compression

## 📝 Lab Overview
This laboratory documents backup strategy fundamentals and the command-line tools used to archive and compress data. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers the 3-2-1 backup rule, disaster recovery planning concepts, creating and extracting archives with `tar`, and comparing `bzip2` and `gzip` compression by file size.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Backup Directory:** `/backup`

---

## 🔍 Deep-Dive: Understanding Backup Strategy & Archiving

### 1. The 3-2-1 Backup Rule
| Number | Requirement |
| :--- | :--- |
| **`3`** | Three copies of the data |
| **`2`** | Two storage types, such as local and cloud |
| **`1`** | One copy stored offsite and offline |

*   The `/etc` directory holds the global system configuration, so it is a necessary backup target.

### 2. Backup Tools
*   `rsync` for file synchronization, `tar` for archiving, cron jobs for scheduled automation, and enterprise backup tools for large environments.

### 3. Disaster Recovery Plan (DRP)
The recovery time and the backup frequency should be defined in a Disaster Recovery Plan. A DRP has two parts:
*   **Active Site:** where the live data is kept.
*   **Standby Site:** where the data is replicated from the active site.
*   **Why Backups Still Matter:** replication copies everything from the active site to the standby site, including a virus. A DRP does not replace backups, which have their own significance.

### 4. Archiving vs. Compression
*   **Archive:** combining multiple files and directories into a single file. `tar` stands for tape archive, and `-c` creates the archive.
*   **Compression:** reducing the size of a file. `tar` can compress while archiving with `-z` (gzip), `-j` (bzip2), or `-J` (xz).
*   **bzip2 vs. gzip:** bzip2 gives better compression, while gzip is good but not comparable to bzip2.

### 5. Comparison of Compression Tools
| Tool | Default Extension | Compression Ratio | Speed | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **gzip** | `.gz` | Medium | Fast | Most common on Linux, single-file only |
| **bzip2** | `.bz2` | High | Slow | Better compression than gzip |
| **zip** | `.zip` | Medium | Medium | Cross-platform, supports multi-file archives |
| **7zip** | `.7z` | Very High | Slowest | Best compression, supports many formats |

*   **Choosing a Tool:** use gzip for speed, bzip2 for better compression, zip for Windows sharing, and 7z for maximum compression.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to archive, restore, compress, and measure data:

### 🗄️ Archiving
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`tar -cf [archive] [source]`** | Creates an archive by combining files and directories into a single file. `-c` creates and `-f` names the archive file. | `tar -cf /backup/etc.tar /etc/*` |
| **`tar -xf [archive]`** | Extracts an archive into the current directory. | `tar -xf etc.tar` |
| **`tar -c[z/j/J]f [archive] [source]`** | Archives and compresses in one step with gzip (`-z`), bzip2 (`-j`), or xz (`-J`). | Archive with built-in compression |

### 🗜️ Compression
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`bzip2 [file]`** | Compresses a file with bzip2 and replaces it with a `.bz2` file. Offers better compression than gzip. | `bzip2 etc.tar` |
| **`bzip2 -d [file]`** | Decompresses a bzip2 file. | `bzip2 -d etc.tar.bz2` |
| **`gzip [file]`** | Compresses a file with gzip and replaces it with a `.gz` file. | `gzip etc.tar` |
| **`gzip -d [file]`** | Decompresses a gzip file. | `gzip -d etc.tar.gz` |

### 📏 Size Verification
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`du -h [file]`** | Displays the size of a file. The `-h` switch gives a user-friendly output. | `du -h etc.tar` |

---

## 🔧 Hands-on Case Study: Archiving & Restoring the `/etc` Directory

This objective documents backing up `/etc` into `/backup` as `etc.tar` and extracting the archive.

```bash
mkdir /backup
tar -cf /backup/etc.tar /etc/*
ls /backup
cd /backup
tar -xf etc.tar
ls
```
*   **Verification:** `ls /backup` shows `etc.tar`. After `tar -xf etc.tar`, `ls` shows both the extracted `etc` directory and `etc.tar`.
*   **Note:** `tar` removes the leading `/` from member names, so the archive is extracted into `/backup/etc` instead of overwriting `/etc`.

A full system backup uses the same command with the root directory as the source:
```bash
tar -cf /backup/linux.tar /*
```
*   **Note:** this command was not executed, because the lab environment did not have enough storage.
*   **Note:** in real use, `/*` also includes `/backup` itself and virtual directories such as `/proc` and `/sys`, which are normally excluded from a full system backup.

![Rocky Linux tar Backup and Extraction](rocky-linux-tar-backup-extract.png)
*Figure 1: Terminal console creating an archive of `/etc` with `tar -cf`, extracting it with `tar -xf`, and the cancelled full system backup command.*

---

## 📂 Hands-on Case Study 2: Compression & Size Comparison

This objective documents compressing and decompressing the archive with `bzip2` and `gzip`, and comparing the resulting sizes.

```bash
bzip2 etc.tar
ls
du -h etc.tar.bz2
bzip2 -d etc.tar.bz2
du -h etc.tar
gzip etc.tar
du -h etc.tar.gz
gzip -d etc.tar.gz
du -h etc.tar
```

| File | Size |
| :--- | :--- |
| **`etc.tar`** | 26M |
| **`etc.tar.bz2`** | 4.6M |
| **`etc.tar.gz`** | 5.5M |

*   **Verification:** `bzip2` replaces `etc.tar` with `etc.tar.bz2` at 4.6M, and decompressing restores `etc.tar` at 26M. `gzip` produces `etc.tar.gz` at 5.5M, and decompressing restores the same 26M file.
*   **Comparison:** bzip2 gives the smaller file, confirming it has the better compression.

![Rocky Linux bzip2 and gzip Compression Comparison](rocky-linux-bzip2-gzip-compression.png)
*Figure 2: Terminal console compressing and decompressing `etc.tar` with `bzip2` and `gzip`, with file sizes checked through `du -h`.*
