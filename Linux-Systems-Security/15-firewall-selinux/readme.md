# Lab 15: Linux Host Security: Firewall & SELinux

## 📝 Lab Overview
This laboratory documents two security layers of a Linux host. The firewall, `firewalld`, controls which network traffic is allowed in, and SELinux controls what processes may access, based on labels and policy. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers checking the firewall, adding a service and a port permanently, checking which ports have a program listening, switching the SELinux mode, and changing an SELinux boolean.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Network Interfaces:** `ens160` and `ens192`, both in the `public` firewall zone

---

## 🔍 Deep-Dive: Understanding the Firewall & SELinux

### 1. From `iptables` to `firewalld`
*   **`iptables`:** the older Linux firewall. Its default policy accepted all traffic, and the rules were written one by one, with no zones and no named services.
*   **`firewalld`:** the newer firewall, also called the firewall daemon. By default it rejects everything except a few services, and its changes can be applied without restarting the firewall.
*   **Service:** `firewalld` runs as a service that is managed with `systemctl`.

### 2. Zones, Services & Ports
*   **Zone:** `public` is the default zone, meant for untrusted networks such as the internet. Both interfaces of this server are in it.
*   **Default services:** `cockpit`, `dhcpv6-client`, and `ssh`.
*   **Service vs. port:** a service is a named set of ports, such as `samba`, while a port can also be opened directly, such as `23/tcp`.
*   **`--permanent`:** a rule added with this switch is saved in the permanent configuration. It becomes active when `firewalld` loads the configuration again, which this lab did by restarting the service.

### 3. What SELinux Is
SELinux, Security-Enhanced Linux, is a kernel security feature that enforces mandatory access control. Every process and file gets a label, and the policy says which labels may interact.

| Mode | Behavior |
| :--- | :--- |
| **`enforcing`** | The SELinux rules are active |
| **`permissive`** | Nothing is blocked, and only warnings are logged |
| **`disabled`** | No SELinux policy is loaded |

*   **Lab-only mode:** `permissive` is useful for testing and troubleshooting, but a production server should run in `enforcing` mode.

### 4. Changing the SELinux Mode
| Method | Takes Effect | Survives a Reboot | Can Disable SELinux |
| :--- | :--- | :--- | :--- |
| **Edit `/etc/sysconfig/selinux`** | After a reboot | Yes | Yes |
| **`setenforce 0` or `1`** | Immediately | No | No |

*   Switching to `disabled`, or changing the mode through the file, needs a reboot. `setenforce` is the better choice for a quick change, because it switches between `permissive` (`0`) and `enforcing` (`1`) without one.

### 5. SELinux Booleans
The rules of SELinux are controlled by booleans, which are on or off switches. `getsebool -a` lists all of them. A change made with `setsebool` is lost at the next reboot unless the `-P` switch is added to make it persistent.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to manage the firewall and SELinux:

### 🔥 Firewall Service
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`systemctl status [service]`** | Shows whether a service is active. | `systemctl status firewalld` |
| **`systemctl start [service]`** | Starts a service. | `systemctl start firewalld` |
| **`systemctl restart [service]`** | Restarts a service. | `systemctl restart firewalld` |
| **`systemctl enable [service]`** | Makes a service start at boot, which makes it persistent. | `systemctl enable firewalld` |

### 🧱 Firewall Rules
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`firewall-cmd`** | Without options, reports `State: running` and notes that no options were specified. | `firewall-cmd` |
| **`firewall-cmd --list-all`** | Lists the active zone with its interfaces, services, ports, and other settings. | `firewall-cmd --list-all` |
| **`firewall-cmd --add-service=[service] --permanent`** | Allows a named service and saves the rule. | `firewall-cmd --add-service=samba --permanent` |
| **`firewall-cmd --add-port=[port/protocol] --permanent`** | Opens a port and saves the rule. | `firewall-cmd --add-port=23/tcp --permanent` |
| **`netstat -atnp`** | Lists the TCP connections and the program listening on each port. `-a` shows all, `-t` limits it to TCP, `-n` uses numbers, and `-p` shows the program. | `netstat -atnp` |

### 🛡️ SELinux Status & Modes
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`sestatus`** | Shows the status of SELinux. | `sestatus` |
| **`nano /etc/sysconfig/selinux`** | Edits the persistent SELinux mode through the `SELINUX=` line. | `nano /etc/sysconfig/selinux` |
| **`getenforce`** | Shows the current SELinux mode. | `getenforce` |
| **`setenforce [0/1]`** | Sets `permissive` (`0`) or `enforcing` (`1`) immediately. | `setenforce 1` |

### 🔘 SELinux Booleans
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`getsebool -a`** | Lists all the SELinux booleans. | `getsebool -a \| grep ftp` |
| **`setsebool -P [boolean] [on/off]`** | Sets a boolean. The `-P` switch makes the change persistent. | `setsebool -P ftpd_anon_write on` |

---

## 🔧 Hands-on Case Study: Checking the Firewall

This objective documents checking the state of `firewalld` and listing its active settings.

```bash
systemctl status firewalld
systemctl enable firewalld
firewall-cmd
firewall-cmd --list-all
```
*   **Service:** `firewalld` is `active (running)` and `enabled`.
*   **`firewall-cmd`:** on its own it reports `State: running` and then notes that no options were specified.
*   **Active settings:** `--list-all` shows the `public (default, active)` zone with the interfaces `ens160` and `ens192`, the services `cockpit`, `dhcpv6-client`, and `ssh`, no open ports, and `forward: yes`.

![Rocky Linux firewalld Status](rocky-linux-firewalld-status.png)
*Figure 1: Terminal console showing `firewalld` active and enabled, followed by `firewall-cmd --list-all` listing the public zone with its interfaces and default services.*

---

## 📂 Hands-on Case Study 2: Adding a Service & a Port

This objective documents allowing a service by name and a port by number, then checking which programs are listening.

```bash
firewall-cmd --add-service=samba --permanent
firewall-cmd --add-port=23/tcp --permanent
systemctl restart firewalld
firewall-cmd --list-all
netstat -atnp
```
*   **Rules:** both `firewall-cmd` commands report `success`. After the restart, `--list-all` shows `samba` among the services and `23/tcp` among the ports.
*   **Listening programs:** `netstat -atnp` shows `sshd` on port `22`, `cupsd` on port `631` for local connections only, and `systemd` on port `9090`. Nothing is listening on port `23`.
*   **Note:** opening a port in the firewall does not start a service behind it.
*   **Lab-only rule:** port `23` is `telnet`, which sends everything in clear text, as covered in Lab 12.

![Rocky Linux firewalld Added Rules](rocky-linux-firewalld-add-rules.png)
*Figure 2: Terminal console adding the `samba` service and port `23/tcp` permanently, restarting `firewalld`, listing the new rules, and checking the listening ports with `netstat`.*

---

## 🧪 Hands-on Case Study 3: The SELinux Configuration File

This objective documents where the persistent SELinux mode is set.

```bash
sestatus
nano /etc/sysconfig/selinux
```
The file ends with two settings:
```text
SELINUX=permissive
SELINUXTYPE=targeted
```
| Setting | Allowed Values |
| :--- | :--- |
| **`SELINUX`** | `enforcing`, `permissive`, or `disabled` |
| **`SELINUXTYPE`** | `targeted` protects targeted processes, `minimum` modifies the targeted policy so only selected processes are protected, and `mls` adds Multi Level Security |

*   **Verification:** the file shows `SELINUX=permissive` and `SELINUXTYPE=targeted`.
*   **Note:** a change in this file takes effect only after a reboot.

![Rocky Linux SELinux Configuration File](rocky-linux-selinux-config.png)
*Figure 3: Terminal console showing the SELinux configuration file in the `nano` editor, with `SELINUX` set to `permissive` and `SELINUXTYPE` set to `targeted`.*

---

## 🛡️ Hands-on Case Study 4: Switching the Mode Without a Reboot

This objective documents changing the SELinux mode immediately with `setenforce`.

```bash
getenforce
setenforce 1
getenforce
```
*   **Verification:** the first `getenforce` reports `Permissive`. After `setenforce 1`, it reports `Enforcing`.
*   **Note:** `setenforce 0` switches back to `permissive`. The change lasts until the next reboot, when the mode comes from the configuration file again.

![Rocky Linux SELinux Mode Switch](rocky-linux-selinux-enforce-mode.png)
*Figure 4: Terminal console checking the SELinux mode with `getenforce`, switching it with `setenforce 1`, and confirming the new `Enforcing` mode.*

---

## 🚀 Hands-on Case Study 5: SELinux Booleans

This objective documents listing SELinux booleans and turning one on persistently.

```bash
getsebool -a | grep ftp
setsebool -P ftpd_anon_write on
```
*   **Listing:** the `grep` filter shows 12 FTP-related booleans, all `off`, including `ftpd_anon_write`.
*   **Change:** `setsebool -P ftpd_anon_write on` runs without an error. This boolean controls whether the FTP daemon may let anonymous users write.
*   **Persistence:** the `-P` switch saves the change, and without it the boolean would return to `off` at the next reboot.

![Rocky Linux SELinux Booleans](rocky-linux-selinux-booleans.png)
*Figure 5: Terminal console filtering the SELinux booleans for `ftp`, then turning `ftpd_anon_write` on persistently with `setsebool -P`.*
