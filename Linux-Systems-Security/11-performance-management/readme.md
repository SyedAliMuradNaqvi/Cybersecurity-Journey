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
| **`dnf install [package] -y`** | Installs a package. The `-y` switch confirms the prompts automatically. | `dnf install epel-release -y`, `dnf install htop -y` |

### 🔝 CPU & Process Monitoring
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`gnome-system-monitor`** | Opens the graphical task manager of Linux. | `gnome-system-monitor` |
| **`top`** | Shows CPU and memory use per process in real time. | `top` |
| **`pstree`** | Displays the running processes as a parent-child tree. | `pstree` |
| **`htop`** | Shows the same data with a clearer layout, per-core meters, and a function-key menu, including `F6` SortBy and `F9` Kill. | `htop` |

### 🛑 Process Termination
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`pgrep [name]`** | Returns the PID of a process without opening `top` or `htop`. | `pgrep firefox` |
| **`kill [PID]`** | Terminates the exact process identified by its PID. | `kill 4562` |
| **`pkill [name]`** | Terminates the processes that match a name. | `pkill yes` |
| **`yes`** | Prints the letter `y` in an endless loop, which makes it a safe dummy process for practice. | `yes` |

### 🌐 Network Monitoring
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`ifconfig`** | Shows the network interfaces. | `ifconfig` |
| **`iftop`** | Shows live bandwidth between the host and its peers. The `-i` switch selects one interface. | `iftop`, `iftop -i ens160` |
| **`nload`** | Shows incoming and outgoing traffic of an interface, with current, average, minimum, maximum, and total values. | `nload` |

### 🗂️ System Activity Reporting
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`systemctl status` / `start` / `enable sysstat`** | Shows the state of the `sysstat` service, starts data collection, and makes it start automatically at boot. | `systemctl status sysstat` |
| **`clock`** | Displays the current date and time from the hardware clock. | `clock` |
| **`sar`** | Reports the system activity recorded by `sysstat`, which collects a sample every 10 minutes by default. | `sar` |
| **`sar -f [file]`** | Reads a historical data file, where `sa` is followed by the day of the month. | `sar -f /var/log/sa/sa24` |
| **`/usr/lib64/sa/sa1 1 1`** | Records one sample immediately, so there is no need to wait for the next 10-minute collection. | `/usr/lib64/sa/sa1 1 1` |
| **`sar -u [interval] [count]`** | Shows CPU utilization reports at a set interval. | `sar -u 1 3`, `sar -u 2 5` |
| **`sar -u -f [file]`** | Shows the recorded CPU utilization for a day. | `sar -u -f /var/log/sa/sa24` |

### 💾 Storage, Memory & Load Monitoring
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`iostat`** | Reports CPU averages and per-device disk statistics. `%iowait` is the time the CPU spends waiting on disk I/O, and `iostat 1` repeats the report every second. | `iostat` |
| **`atop`** | Monitors CPU, RAM, disk, and network together in one view. | `atop` |
| **`vmstat [interval] [count]`** | Reports processes, memory, swap, I/O, system, and CPU activity. The `si` and `so` columns show swap activity. | `vmstat 1 5` |
| **`uptime`** | Shows the uptime and the load averages, a key check for server overload. | `uptime` |

---

## 🔧 Hands-on Case Study: Monitoring Processes with top & htop

This objective documents viewing CPU and memory use per process, and installing `htop` for a clearer view.

```bash
gnome-system-monitor
top
pstree
dnf install epel-release -y
dnf install htop -y
htop
```
*   **`top`:** the snapshot reported 343 total tasks (1 running, 342 sleeping, 0 stopped, 0 zombie), a load average of `0.44, 0.41, 0.21`, and 90.6% CPU idle time. Memory sat at 1410.2 MiB used of 5417.1 MiB, with the 3072 MiB swap space unused. The heaviest consumers were `ptyxis` at 7.9% CPU and `gnome-shell` at 5.6% CPU.
*   **`htop`:** it showed two CPU meters, 1.456G of 5.29G memory in use, 0K of 3.00G swap in use, 117 tasks with 355 threads, a load average of `0.39, 0.50, 0.35`, and an uptime of `00:25:33`.

![top Process Listing](rocky-linux-top-processes.png)
*Figure 1: Terminal console showing the `top` summary and process list, with 343 tasks, a low load average, and no zombie processes.*

![htop Process Viewer](rocky-linux-htop.png)
*Figure 2: Terminal console showing `htop` with per-core meters, memory and swap use, task counts, the load average, and the function-key menu.*

---

## 📂 Hands-on Case Study 2: Terminating Processes

This objective documents ending a process by name and by PID.

```bash
yes
pkill yes
pgrep firefox
kill 4562
```
*   **By name:** `yes` runs in the first terminal, and `pkill yes` from a second terminal ends the loop. The first terminal then reports `Terminated`.
*   **By PID:** with Firefox open, `pgrep firefox` returned PID `4562`, and `kill 4562` sent the termination signal to that process.
*   **Which is better:** killing by PID is more precise, because a name can match more than one process.

![pkill yes](rocky-linux-kill-by-name.png)
*Figure 3: Two terminals showing `yes` printing `y` in a loop in one and `pkill yes` ending it, with the loop reporting `Terminated`.*

![kill by PID](rocky-linux-kill-by-pid.png)
*Figure 4: Terminal console finding the PID of Firefox with `pgrep firefox` and sending `kill 4562`, next to the open Firefox window.*

---

## 🧪 Hands-on Case Study 3: Network Monitoring with iftop & nload

This objective documents finding the network interfaces and watching their traffic.

```bash
ifconfig
dnf install iftop -y
iftop
iftop -i ens160
dnf install nload -y
nload
```
*   **`iftop`:** it tracked traffic between `Linux-Server-Corvit` and `_gateway`, reaching 276B transmitted and 486B received (762B in total), with peaks of 1.08Kb TX and 1.90Kb RX.
*   **`nload`:** on `ens160`, the totals reached 398.41 MByte incoming and 4.57 MByte outgoing, with the current rate idle at 0.00 Bit/s.

![iftop](rocky-linux-iftop.png)
*Figure 5: Terminal console showing `iftop` traffic between the server and `_gateway`, with transmit and receive totals and peaks.*

![nload](rocky-linux-nload.png)
*Figure 6: Terminal console showing `nload` incoming and outgoing traffic statistics for `ens160`.*

---

## 🛡️ Hands-on Case Study 4: System Activity Reporting with sar

This objective documents installing `sysstat`, starting data collection, and reading the `sar` reports.

```bash
dnf install sysstat -y
systemctl status sysstat
systemctl start sysstat
systemctl enable sysstat
systemctl status sysstat
clock
sar -f /var/log/sa/sa24
/usr/lib64/sa/sa1 1 1
sar
sar -u 1 3
sar -u 2 5
sar -u -f /var/log/sa/sa24
```
*   **Service:** `sysstat` was already `enabled` but `inactive (dead)` before `systemctl start`, and showed `active (exited)` afterwards.
*   **Historical data:** before the immediate sample, `sar -f /var/log/sa/sa24` lists only the restart marker. After `sa1`, `sar` lists the collected records.
*   **Live CPU reports:** the `sar -u 1 3` run averaged 2.33% user, 3.00% system, and 94.67% idle.
*   **Daily CPU history:** the file for the day averaged 2.26% user, 2.29% system, and 95.44% idle.

![sar Reports](rocky-linux-sar-reports.png)
*Figure 7: Terminal console starting and enabling `sysstat`, then showing `sar` reports from the historical file, an immediate sample, and live CPU readings.*

---

## 🔒 Hands-on Case Study 5: Storage, Memory & Load Monitoring

This objective documents checking disk activity, watching everything at once, and reading memory and load.

```bash
iostat
dnf install atop -y
atop
vmstat
vmstat 1 5
uptime
```
*   **`iostat`:** the report showed `0.09%` iowait and `91.08%` idle across 2 CPUs. The devices were `dm-0`, `dm-1`, `nvme0n1`, `sda`, `sdb`, and `sr0`, and `nvme0n1` had the most activity at 6.87 transfers per second.
*   **`atop`:** the view listed 327 processes, a load average of `0.53, 0.19, 0.15`, 5.3G of total memory with 3.7G available, 3.0G of unused swap, the LVM volumes `rl-root` and `rl-swap`, the disks `nvme0n1`, `sda`, and `sdb`, and the interfaces `ens160`, `ens192`, and `lo`.
*   **`vmstat`:** `si` and `so` stayed at `0` with 91 to 98% CPU idle, which shows no swapping pressure.
*   **`uptime`:** it reported `1:34` of uptime with a load average of `0.22, 0.23, 0.17`.

![iostat](rocky-linux-iostat.png)
*Figure 8: Terminal console showing `iostat` CPU averages and per-device disk statistics.*

![atop](rocky-linux-atop.png)
*Figure 9: Terminal console showing the `atop` summary of processes, CPU, memory, swap, LVM, disks, and network interfaces.*

![vmstat and uptime](rocky-linux-vmstat-uptime.png)
*Figure 10: Terminal console showing `vmstat` reports with no swap activity and `uptime` with the load averages.*
