# Lab 12: Network Management

## 📝 Lab Overview
This laboratory documents how a Linux server gets its network addresses and how it is reached remotely. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers the two VMware virtual networks, checking interfaces, assigning a static IP address with `nmcli`, testing connectivity in both directions, and enabling secure remote access over SSH.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Network Adapters:** `ens160` on the NAT network (VMnet8), configured by DHCP, and `ens192` on the host-only network (VMnet1), configured manually
*   **Host Machine:** its VMnet1 adapter is set to `192.168.1.1` with the subnet mask `255.255.255.0`
*   **Remote Access Client:** MobaXterm on the host machine

---

## 🔍 Deep-Dive: Understanding Network Management

### 1. VMware Virtual Networks
| Network | Type | Purpose |
| :--- | :--- | :--- |
| **VMnet8** | NAT | Gives the virtual machine access to the internet |
| **VMnet1** | Host-only | A private network that exists on both the virtual machine and the base machine, used for a private server |

### 2. Assigning an IP Address
An address can be added **manually** or assigned automatically by **DHCP**. This lab uses one of each.

| Interface | Network | Method | Address |
| :--- | :--- | :--- | :--- |
| **`ens160`** | VMnet8 (NAT) | DHCP, shown as `dynamic` | `192.168.49.128/24` |
| **`ens192`** | VMnet1 (host-only) | Manual | `192.168.1.2/24` |

### 3. The `nmcli` Settings
| Setting | Meaning |
| :--- | :--- |
| **`ipv4.address`** | The IP address with its prefix. `/24` stands for the subnet mask `255.255.255.0`. |
| **`ipv4.gateway`** | The router address used for traffic that leaves the network. It is written without a prefix. |
| **`ipv4.method`** | `manual` means the address is set by hand. |
| **`ipv4.dns`** | The DNS server used to resolve names. |

*   The connection has to be taken down and brought up again for the new settings to apply.

### 4. Remote Access: Telnet vs. SSH
*   **Telnet:** communication is in clear text, so it is not safe, and it is disabled by default in Linux.
*   **SSH:** the secure form of remote access, where the exchange is encrypted. It is provided by the `sshd` service.
*   **Root Login:** by default root cannot log in over SSH with a password, because `PermitRootLogin` is set to `prohibit-password`. Changing it to `yes` allows it, and the service has to be restarted after the change.
*   **Lab-only setting:** allowing root to log in with a password over SSH is acceptable in a lab, but it should stay disabled on a production server.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to configure and test the network:

### 🔎 Interface Inspection
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`ip a`** | Lists the network interfaces and their addresses. | `ip a` |
| **`ifconfig`** | Lists the network interfaces with an older command. | `ifconfig` |
| **`nmcli device`** | Lists the interfaces known to NetworkManager and their connection state. | `nmcli device` |

### ⚙️ Static IP Configuration
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`nmcli connection modify [connection] ipv4.address [address/prefix]`** | Sets the IP address of a connection. | `nmcli connection modify ens192 ipv4.address 192.168.1.2/24` |
| **`nmcli connection modify [connection] ipv4.gateway [gateway]`** | Sets the gateway of a connection. | `nmcli connection modify ens192 ipv4.gateway 192.168.1.1` |
| **`nmcli connection modify [connection] ipv4.method manual`** | Switches the connection to a manually set address. | `nmcli connection modify ens192 ipv4.method manual` |
| **`nmcli connection modify [connection] ipv4.dns [server]`** | Sets the DNS server of a connection. | `nmcli connection modify ens192 ipv4.dns 8.8.8.8` |
| **`nmcli connection down [connection]`** | Deactivates a connection. | `nmcli connection down ens192` |
| **`nmcli connection up [connection]`** | Activates a connection, applying its saved settings. | `nmcli connection up ens192` |

### 📶 Connectivity Testing
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`ping [address]`** | Tests whether another machine replies. On Linux it runs until stopped with `Ctrl + C`. | `ping 192.168.1.1` from the VM, `ping 192.168.1.2` from the host |
| **`ip a \| grep '[interface]'`** | Shows only the lines of one interface. | `ip a \| grep 'ens192'` |

### 🔐 Remote Access
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`systemctl status sshd`** | Shows the state of the SSH service. | `systemctl status sshd` |
| **`nano /etc/ssh/sshd_config`** | Opens the SSH server configuration file. | `nano /etc/ssh/sshd_config` |
| **`systemctl restart sshd`** | Restarts the SSH service, which is compulsory after a configuration change. | `systemctl restart sshd` |
| **`ssh [user]@[address]`** | Opens an encrypted remote session. MobaXterm was used as the client. | SSH session from MobaXterm |

---

## 🔧 Hands-on Case Study: Checking the Networks & Interfaces

This objective documents the host-only adapter on the base machine and the interfaces of the virtual machine.

```bash
ip a
ifconfig
nmcli device
```
*   **Host machine:** the VMnet1 adapter is set to `192.168.1.1` with the subnet mask `255.255.255.0`, and has no gateway or DNS server.
*   **Virtual machine:** `ip a` lists the loopback interface `lo`, `ens160` with the dynamic address `192.168.49.128/24` from DHCP, and `ens192`.

![VMnet1 Adapter on the Host Machine](rocky-linux-vmnet1-host-adapter.png)
*Figure 1: Windows IPv4 properties of the VMware Network Adapter VMnet1 on the host machine, set to 192.168.1.1 with the subnet mask 255.255.255.0.*

![Rocky Linux Interfaces Before the Change](rocky-linux-ip-addresses-before.png)
*Figure 2: Terminal console listing the loopback interface, `ens160` with its dynamic DHCP address, and `ens192` with `ip a`.*

---

## 📂 Hands-on Case Study 2: Assigning a Static IP Address

This objective documents giving `ens192` a manual address in the same network as the host's VMnet1 adapter, then testing it in both directions.

```bash
nmcli connection modify ens192 ipv4.address 192.168.1.2/24
nmcli connection modify ens192 ipv4.gateway 192.168.1.1
nmcli connection modify ens192 ipv4.method manual
nmcli connection modify ens192 ipv4.dns 8.8.8.8
nmcli connection down ens192
nmcli connection up ens192
ip a | grep 'ens192'
ping 192.168.1.1
```
From the host machine, in a Command Prompt:
```text
ping 192.168.1.2
```
*   **Verification:** `nmcli connection down` and `up` both report success, and `ip a | grep 'ens192'` shows `inet 192.168.1.2/24`.
*   **From the VM:** `ping 192.168.1.1` received 4 replies with 0% packet loss and an average of 3.8 ms.
*   **From the host:** `ping 192.168.1.2` received 4 replies with 0% packet loss and an average of 1 ms.

![Static IP Configuration with nmcli](rocky-linux-nmcli-static-ip.png)
*Figure 3: Terminal console setting a static address, gateway, method, and DNS server on `ens192` with `nmcli`, then taking the connection down and up.*

![Ping to the Gateway from the VM](rocky-linux-ping-gateway.png)
*Figure 4: Terminal console showing the new address on `ens192` and a successful `ping` to the gateway at 192.168.1.1.*

![Ping to the VM from the Host](rocky-linux-ping-from-host.png)
*Figure 5: Windows Command Prompt on the host machine pinging the VM at 192.168.1.2 and receiving four replies.*

---

## 🧪 Hands-on Case Study 3: Remote Access with SSH

This objective documents allowing root to log in over SSH and connecting from MobaXterm.

```bash
systemctl status sshd
nano /etc/ssh/sshd_config
systemctl restart sshd
```
In the configuration file, `PermitRootLogin prohibit-password` is changed to the following line, with no `#` in front of it:
```text
PermitRootLogin yes
```
*   **Before the change:** an SSH login as root from MobaXterm was not possible.
*   **After the change and restart:** root can log in from MobaXterm. The session shows the last-login line, and `ip a` inside it lists both interfaces, including `ens192` at `192.168.1.2/24`.
*   **Note:** this is a lab-only setting, and root login over SSH should stay disabled on a production server.

![SSH Session as Root from MobaXterm](rocky-linux-ssh-root-login.png)
*Figure 6: Terminal console of the MobaXterm SSH session logged in as root, showing the last-login line and `ip a` listing both interfaces.*
