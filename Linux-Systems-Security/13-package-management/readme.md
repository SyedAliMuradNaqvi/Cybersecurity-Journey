# Lab 13: Package Management

## 📝 Lab Overview
This laboratory documents how software is installed and removed on Rocky Linux, starting with what package management is and which tools each Linux family uses. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise compares installing a package file by hand with `rpm` against installing it with the package managers `yum` and `dnf`, which handle dependencies automatically, and shows how a package is queried and removed. Lab 11 already used `dnf install` to add monitoring tools, and this lab explains how that installation works.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Internet Access:** the NAT adapter, which reaches the software repositories

---

## 🔍 Deep-Dive: Understanding Package Management

### 1. What Package Management Is
Package management installs, updates, configures, and removes software in a consistent, automated way, using a package manager instead of hunting down programs by hand. A package manager:
*   **Installs software** from trusted online repositories.
*   **Resolves dependencies**, pulling in the libraries a program needs.
*   **Updates everything** on the system with one command.
*   **Removes software** cleanly, with no leftovers.
*   **Verifies integrity**, because signed packages prove nothing was tampered with.

### 2. Key Concepts
| Concept | Meaning |
| :--- | :--- |
| **Package** | An archive of the program, its metadata, and its dependencies, in formats such as `.deb` and `.rpm` |
| **Dependencies** | Other packages that the software needs in order to run |
| **Repository** | A server hosting collections of packages |
| **Low-level tool** | Handles individual package files, such as `dpkg` and `rpm` |
| **High-level tool** | Handles repositories and dependencies, such as `apt` and `dnf` |

### 3. Common Package Managers
| Distro Family | Format | Tools |
| :--- | :--- | :--- |
| **Debian / Ubuntu / Kali** | `.deb` | `apt`, `dpkg` |
| **RHEL / Fedora / Rocky** | `.rpm` | `dnf`, `yum`, `rpm` |
| **Arch** | `.pkg.tar.zst` | `pacman` |
| **openSUSE** | `.rpm` | `zypper` |

*   **Debian / Ubuntu example:** this is the lecture slide's example for another distribution, and it was not run in this lab.
    ```bash
    sudo apt update          # refresh package lists
    sudo apt install nmap    # install a package
    sudo apt upgrade         # upgrade all packages
    sudo apt remove nmap     # remove a package
    ```
*   Rocky Linux belongs to the RHEL family, so this lab uses `rpm`, `yum`, and `dnf`.

### 4. RPM vs. YUM vs. DNF
| Aspect | `rpm` | `yum` | `dnf` |
| :--- | :--- | :--- | :--- |
| **Full form** | Red Hat Package Manager | Yellowdog Updater, Modified | Dandified YUM |
| **What it does** | Installs individual `.rpm` files | Installs packages and resolves dependencies | Next-generation `yum` with faster dependency resolution |
| **Dependency handling** | Manual, not resolved automatically | Automatic, from configured repositories | Automatic, with a faster resolver (`libsolv`) |
| **Example command** | `rpm -ivh package.rpm` | `yum install package` | `dnf install package` |

### 5. Which One to Use
*   **`rpm`** is like installing software manually, where you track down and install every dependency yourself.
*   **`yum`** is like an early app store, because it fetches packages and their dependencies for you automatically.
*   **`dnf`** is the modern replacement for `yum`, with the same convenience, better performance, and cleaner internals.

| Tool | Current Usage |
| :--- | :--- |
| **`dnf`** | The modern default on Fedora, RHEL 8/9, and CentOS 8+ |
| **`yum`** | Legacy, for RHEL 7 and older |
| **`rpm`** | Still used for local installs and package queries |

*   **Note:** this lab runs Rocky Linux 10, where `dnf` is the default and `yum` is kept as an alias, which is why both `yum download` and `yum install` worked.

### 6. `rpm` Switches
| Switch | Meaning |
| :--- | :--- |
| **`-q`** | Query whether a package is installed |
| **`-i`** | Install a package file, which needs the complete file name |
| **`-e`** | Erase a package |
| **`-ivh`** | Install with verbose output and a progress bar of hash marks, the common combined form |

### 7. Manual vs. Automatic Installation
*   `rpm` works on a package file that is already downloaded and does not fetch missing dependencies, so it fails with a "Failed dependencies" error when any are missing.
*   `yum` and `dnf` download the package and everything it depends on from the software repositories, then install it.
*   `dnf` asks `Is this ok [y/N]` before installing, and the `-y` switch answers yes automatically, as used in Lab 11.

| Step | With `rpm` | With `yum` / `dnf` |
| :--- | :--- | :--- |
| **Check if installed** | `rpm -q [package]` | `rpm -q [package]` |
| **Get the package** | `yum download [package]` | Automatic |
| **Dependencies** | Each one has to be found and installed first | Resolved and installed automatically |
| **Install the software** | `rpm -i [complete file name]` | `yum install [package]` |

*   With `rpm` the whole process is download, install the dependencies, then install the software, which is very lengthy.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to query, install, and remove packages:

### 🔎 Querying & Downloading
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`rpm -q [package]`** | Checks whether a package is installed. | `rpm -q httpd`, `rpm -q nginx` |
| **`yum download [package]`** | Downloads the package file without installing it. | `yum download httpd` |

### 📥 Installing
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`rpm -i [complete file name]`** | Installs a package file. The complete file name is required, and missing dependencies cause a "Failed dependencies" error. | `rpm -i httpd-2.4.63-13.el10_2.8.x86_64.rpm` |
| **`rpm -ivh [complete file name]`** | Installs a package file with verbose output and a progress bar. | `rpm -ivh package.rpm` |
| **`yum install [package]`** | Downloads and installs a package together with its dependencies. | `yum install httpd` |
| **`dnf install [package]`** | Does the same as `yum install` and asks for confirmation. The `-y` switch answers yes automatically. | `dnf install nginx` |

### 🗑️ Removing
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`rpm -e [package]`** | Erases an installed package. | `rpm -e nginx` |

---

## 🔧 Hands-on Case Study: Installing with rpm vs. yum

This objective documents installing `httpd` by hand with `rpm`, seeing it fail on dependencies, and then installing it with `yum`.

```bash
rpm -q httpd
yum download httpd
rpm -i httpd-2.4.63-13.el10_2.8.x86_64.rpm
yum install httpd
```
*   **Query:** `rpm -q httpd` reports `package httpd is not installed`.
*   **Download:** `yum download httpd` saves `httpd-2.4.63-13.el10_2.8.x86_64.rpm`, a 49 kB file, in the current directory.
*   **`rpm` install:** `rpm -i` fails with `Failed dependencies`, because it needs `httpd-core` and `system-logos(httpd-logo-ng)`.
*   **`yum` install:** `yum install httpd` resolves the dependencies and lists `httpd`, 7 dependencies, and 3 weak dependencies, all from the `appstream` repository, which makes 11 packages in total. All 11 packages are then installed.

The `wireshark` example follows the same flow:
```bash
rpm -q wireshark
yum download wireshark
rpm -i wireshark-4.4.2-10.el10_3.8.x86_64.rpm
yum install wireshark
```
*   **Result:** `rpm -i` fails with a list of about twenty missing requirements, mostly Qt 6 libraries, and `yum install wireshark` resolves them automatically.

![Rocky Linux rpm vs yum for httpd](rocky-linux-rpm-vs-yum-httpd.png)
*Figure 1: Terminal console showing `rpm -q`, `yum download`, a failed `rpm -i` with missing dependencies, and `yum install httpd` resolving the dependencies.*

---

## 📂 Hands-on Case Study 2: Installing & Removing nginx

This objective documents installing `nginx` with `dnf`, removing it with `rpm`, and confirming it is gone.

```bash
dnf install nginx
rpm -e nginx
rpm -q nginx
```
*   **Install:** `dnf` lists `nginx` with the dependencies `nginx-core` and `nginx-filesystem`, which makes 3 packages with a 704 kB download and 1.9 MB installed. After the prompt is answered with `y`, the transaction check and test succeed and the install ends with `Complete!`.
*   **Removal:** after `rpm -e nginx`, `rpm -q nginx` reports `package nginx is not installed`.

![Rocky Linux dnf Install of nginx](rocky-linux-dnf-install-nginx.png)
*Figure 2: Terminal console installing `nginx` with `dnf install`, removing it with `rpm -e`, and confirming with `rpm -q` that it is not installed.*
