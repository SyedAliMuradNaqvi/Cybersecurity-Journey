# 📈 Lab 11: Performance Management

This laboratory documents the monitoring, analysis, and process-control toolchain used to evaluate the health of a Rocky Linux server. The engineering focus is centered on locating resource bottlenecks across CPU, memory, disk, and network layers, terminating runaway processes, and capturing historical system activity data.

---

## 🔄 Performance Management Methodology
Performance work follows a continuous cycle: **Monitor → Analyze → Tune → Repeat**.

> **Rule #1:** Measure first. Change one thing. Verify the improvement.

| Resource | Bottleneck Indicator | Primary Tools |
| :--- | :--- | :--- |
| **CPU** | Load average greater than the core count, high `%us` | `top`, `htop` |
| **Memory** | Excessive swapping (`si` / `so` in `vmstat`) | `free -h`, `vmstat` |
| **Disk** | `%util` near 100%, long `await` | `iostat -x 1` |
| **Disk Space** | Filesystems approaching capacity | `df -h` |
| **Network** | Packet drops, retransmits | `iftop`, `nload` |
| **System** | Overall load across CPU, memory, I/O, and processes | `vmstat 1`, `uptime` |

A graphical alternative is also available through **`gnome-system-monitor`**, the Linux equivalent of a task manager.

---

## ⚙️ CPU & Process Monitoring

### 🔝 `top`: Real-Time Process Viewer
`top` displays CPU and memory consumption per process in real time. The **S (status)** column reports each process state:
*   **`S`:** Sleeping (idle, waiting for work).
*   **`R`:** Running.
*   **`Z`:** Zombie. A process that has finished but still holds a process-table entry. It is neither fully alive nor fully removed, which makes it a state worth investigating.

**Lab Observation:** The `top` snapshot reported 343 total tasks (1 running, 342 sleeping, 0 stopped, 0 zombie), a load average of `0.44, 0.41, 0.21`, and 90.6% CPU idle time. Memory sat at 1410.2 MiB used of 5417.1 MiB, with the 3072 MiB swap space completely unused. The heaviest consumers were `ptyxis` (7.9% CPU) and `gnome-shell` (5.6% CPU).

![top process listing](./screenshots/rocky-linux-top-processes.png)

### 🌳 `pstree`: Process Hierarchy
`pstree` renders the running processes as a parent-child tree, making process ancestry visible at a glance.

### 📦 Installing Extra Tools with `dnf`
Rocky Linux ships with a bare-minimum package set so the base system stays small. `dnf` is the package manager used to add the remaining tools. Additional utilities are published in the **Extra Packages for Enterprise Linux (EPEL)** repository, which is enabled first:

```bash
dnf install epel-release -y
dnf install htop -y
```

### 📊 `htop`: Enhanced Process Viewer
`htop` presents the same CPU and process data with a clearer layout, per-core usage meters, and a function-key menu (including `F9` Kill and `F6` SortBy).

**Lab Observation:** `htop` showed two CPU meters, 1.456G of 5.29G memory in use, 0K of 3.00G swap in use, 117 tasks with 355 threads, a load average of `0.39, 0.50, 0.35`, and an uptime of `00:25:33`.

![htop process viewer](./screenshots/rocky-linux-htop.png)

---

## 🛑 Process Termination
Processes can be terminated by **name** or by **process ID (PID)**.

| Method | Command | Behavior |
| :--- | :--- | :--- |
| **By name** | `pkill <name>` | Terminates processes matching the given name. |
| **By PID** | `kill <PID>` | Terminates the exact process identified by its PID. |
| **PID lookup** | `pgrep <name>` | Returns the PID without opening `top` or `htop`. |

*   **Dummy process test:** `yes` is a utility that prints the letter `y` in an endless loop, which makes it a safe stand-in for a runaway process. Running `pkill yes` from a second terminal ended the loop, and the first terminal reported `Terminated`.
*   **Application test:** With Firefox open, `pgrep firefox` returned PID `4562`, and `kill 4562` closed the browser.

![pkill yes](./screenshots/rocky-linux-kill-by-name.png)
![kill by PID](./screenshots/rocky-linux-kill-by-pid.png)

---

## 🌐 Network Monitoring

### 🔌 Interface Discovery
`ifconfig` lists the available network interfaces so a specific one can be targeted by the monitoring tools.

### 📡 `iftop`: Per-Connection Bandwidth
`iftop` is installed from the extra enterprise repository and shows live bandwidth between the host and its peers. Use `iftop -i <interface>` to monitor one specific interface.

**Lab Observation:** `iftop` tracked traffic between `Linux-Server-Corvit` and `_gateway`. Cumulative transfer reached 276B transmitted and 486B received (762B total), with peaks of 1.08Kb TX and 1.90Kb RX.

![iftop](./screenshots/rocky-linux-iftop.png)

### 📶 `nload`: Incoming & Outgoing Traffic
```bash
dnf install nload -y
```
`nload` graphs incoming and outgoing traffic per interface, with current, average, minimum, maximum, and total values.

**Lab Observation:** On `ens160`, the totals reached 398.41 MByte incoming and 4.57 MByte outgoing, with the current rate idle at 0.00 Bit/s.

![nload](./screenshots/rocky-linux-nload.png)

---

## 🗂️ System Activity Reporting with `sar`
`sar` (System Activity Reporter) records machine performance into data files, by default collecting a sample every 10 minutes. Its prerequisite is the **`sysstat`** package.

```bash
dnf install sysstat -y
systemctl status sysstat      # check service state
systemctl start sysstat       # start data collection
systemctl enable sysstat      # persist across reboots
```

*   **Historical data:** `sar -f /var/log/sa/sa24` reads the file for the 24th of the month (`sa` followed by the date).
*   **Immediate sample:** `/usr/lib64/sa/sa1 1 1` forces one record right away, so `sar` returns output without a 10-minute wait.
*   **Live CPU reports:** `sar -u 1 3` prints 3 CPU utilization reports at 1-second intervals; `sar -u 2 5` prints 5 reports at 2-second intervals.
*   **Daily CPU history:** `sar -u -f /var/log/sa/sa24` shows the recorded CPU utilization for the day.

**Lab Observation:** `sysstat` moved from `inactive (dead)` to `active (exited)` and `enabled` after the start and enable commands. The live `sar -u 1 3` run averaged 2.33% user, 3.00% system, and 94.67% idle, while the daily file averaged 2.26% user, 2.29% system, and 95.44% idle.

![sar reports](./screenshots/rocky-linux-sar-reports.png)

---

## 💾 Storage Monitoring

### 📀 `iostat`
`iostat` reports CPU averages and per-device disk statistics. The `%iowait` value is the time the CPU spends waiting on disk I/O. Running `iostat 1` repeats the report every second.

**Lab Observation:** The report showed `0.09%` iowait and `91.08%` idle across 2 CPUs. Devices listed were `dm-0`, `dm-1`, `nvme0n1`, `sda`, `sdb`, and `sr0`, with `nvme0n1` carrying the most activity at 6.87 transfers per second.

![iostat](./screenshots/rocky-linux-iostat.png)

---

## 🧰 All-in-One Monitoring with `atop`
`atop` monitors CPU, RAM, disk, and network together in a single view.

```bash
dnf install atop
```

**Lab Observation:** The `atop` view listed 327 processes, a load average of `0.53, 0.19, 0.15`, 5.3G total memory (3.7G available), 3.0G of unused swap, LVM volumes (`rl-root`, `rl-swap`), disks (`nvme0n1`, `sda`, `sdb`), and the network interfaces `ens160`, `ens192`, and `lo`.

![atop](./screenshots/rocky-linux-atop.png)

---

## 🧠 Memory & Load Monitoring

*   **`vmstat 1 5`:** Prints 5 reports at 1-second intervals covering processes, memory, swap, I/O, system, and CPU. The `si` / `so` columns show swap-in and swap-out activity, and sustained high swapping is a troubleshooting signal.
*   **`uptime`:** Shows uptime and the load average values, a key check for server overload.

**Lab Observation:** `vmstat` reported `0` for both `si` and `so` with 91-98% CPU idle, confirming no swapping pressure. `uptime` reported `1:34` of uptime with a load average of `0.22, 0.23, 0.17`.

![vmstat and uptime](./screenshots/rocky-linux-vmstat-uptime.png)

---

## 🛠️ Lab Technical Toolkit
*   **Process Monitoring:** `top`, `htop`, `pstree`, `gnome-system-monitor`
*   **Process Control:** `pgrep`, `pkill`, `kill`
*   **Network Monitoring:** `ifconfig`, `iftop`, `nload`
*   **Historical Reporting:** `sar`, `sysstat`, `systemctl` (`status`, `start`, `enable`)
*   **Storage & Memory Monitoring:** `iostat`, `vmstat`, `atop`, `uptime`
*   **Package Installation:** `dnf install`, EPEL repository

---

## 🎯 Verification & Status
*   **Status:** All monitoring tools executed and validated on the Rocky Linux server (`Linux-Server-Corvit`).
