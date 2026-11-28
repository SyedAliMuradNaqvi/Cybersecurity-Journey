# Lab 13: Package Management

## 📝 Lab Overview
This laboratory documents how software is installed and removed on Rocky Linux. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise compares installing a package file by hand with `rpm` against installing it with the package managers `yum` and `dnf`, which handle dependencies automatically, and shows how a package is queried and removed. Lab 11 already used `dnf install` to add monitoring tools, and this lab explains how that installation works.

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

### 1. Packages, `rpm` & `yum` / `dnf`
*   **Package:** software distributed as an `.rpm` file.
*   **Dependencies:** other packages that the software needs in order to run.
*   **`rpm`:** works on a package file that is already downloaded, to install, query, or erase it. It does not fetch missing dependencies, so it fails with a "Failed dependencies" error when any are missing.
*   **`yum` and `dnf`:** the package managers. They download the package and everything it depends on from the software repositories, then install it. On Rocky Linux `yum` is an alias for `dnf`.
*   **Confirmation:** `dnf` asks `Is this ok [y/N]` before installing, and the `-y` switch answers yes automatically, as used in Lab 11.

### 2. `rpm` Switches
| Switch | Meaning |
| :--- | :--- |
| **`-q`** | Query whether a package is installed |
| **`-i`** | Install a package file, which needs the complete file name |
| **`-e`** | Erase a package |

### 3. Manual vs. Automatic Installation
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
