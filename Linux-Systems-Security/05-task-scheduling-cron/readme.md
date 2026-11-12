# Lab 05: Scheduling System Tasks with Cron

## 📝 Lab Overview
This laboratory documents how to automate repetitive tasks with cron, the time-based job scheduler. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers the crontab commands, the five-field time syntax, a scheduled backup of `/etc`, and five different reboot schedules.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Backup Directory:** `/backup` (carried over from Lab 04)

---

## 🔍 Deep-Dive: Understanding Cron

### 1. What Cron Is
Cron is a time-based job scheduler used to automate repetitive tasks at specific times or intervals.
*   **Daemon:** it runs silently in the background.
*   **Per-User Tasks:** each user defines their own scheduled tasks.
*   **Simple Syntax:** a task is defined with a time and date pattern followed by the command to run.

### 2. Common Uses
*   System backups
*   Service restarts, such as Apache or MySQL
*   Log file cleanup
*   Sending automated emails or reports
*   Running scripts for monitoring or data collection
*   Rescheduling reboots during maintenance windows

### 3. Cron Syntax
Each task is one line made of five time fields followed by the command:
```text
minute hour day month weekday command
```

| Field | Allowed Values |
| :--- | :--- |
| **Minute** | `0`-`59` |
| **Hour** | `0`-`23` |
| **Day of Month** | `1`-`31` |
| **Month** | `1`-`12` |
| **Weekday** | `0`-`7`, where `0` and `7` are Sunday |

*   **`*`** means every value of that field.
*   **`,`** separates a list of values, such as `1,15`.
*   The minute comes before the hour, so 6:30 AM is written `30 6`.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to schedule tasks and verify them:

### ⏰ Crontab Management
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`crontab -e`** | Opens the crontab of the current user in an editor to create or change scheduled tasks. Saving with `:wq` installs the new crontab. | `crontab -e` |
| **`crontab -l`** | Lists the tasks that are already scheduled. | `crontab -l` |
| **`crontab -r`** | Removes the scheduled tasks. | Task removal |

### 🕒 Time Verification
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`clock`** | Displays the current date and time from the hardware clock, used to follow when a job is due. | `clock` |

---

## 🔧 Hands-on Case Study: Scheduling a Backup of `/etc`

This objective documents scheduling a `tar` backup of `/etc` and checking that the job runs.

```bash
mkdir /backup
clock
crontab -e
```
The following task is typed into the editor and saved with `:wq`:
```text
15 * * * * tar -cf /backup/etc.tar /etc/*
```
```bash
crontab -l
clock
ls /backup
```
*   **Verification:** `crontab -l` lists the scheduled task. The first `clock` reading shows 01:10, and once the clock passes 01:15 the job runs and `ls /backup` shows `etc.tar`.
*   **Note:** `15 * * * *` means minute 15 of every hour, so this job runs at 01:15, 02:15, and so on.

![Rocky Linux Cron Backup Job](rocky-linux-cron-backup-job.png)
*Figure 1: Terminal console scheduling a `tar` backup of `/etc` with `crontab -e`, listing it with `crontab -l`, and checking the clock and `/backup` around the scheduled time.*

---

## 📂 Hands-on Case Study 2: Scheduling Reboots with Different Time Patterns

This objective documents five schedule patterns for a reboot task. For each case, `crontab -e` is used to type the new entry and save it with `:wq`, and `crontab -l` confirms the result.

```bash
crontab -e
crontab -l
```

| Case | Schedule | Cron Entry |
| :--- | :--- | :--- |
| **1** | Every Saturday at 6:30 AM | `30 6 * * 6 /sbin/reboot` |
| **2** | Daily at 6:30 AM | `30 6 * * * /sbin/reboot` |
| **3** | First of every month at 6:30 AM | `30 6 1 * * /sbin/reboot` |
| **4** | First and fifteenth of every month at 6:30 AM | `30 6 1,15 * * /sbin/reboot` |
| **5** | First and fifteenth of every month at 6:30 AM and 6:30 PM | `30 6,18 1,15 * * /sbin/reboot` |

*   **Verification:** after each change, `crontab -l` shows the new entry in place of the previous one.
*   **Weekday and Lists:** `6` in the weekday field is Saturday, `1,15` selects two days of the month, and `6,18` selects 6 AM and 6 PM.
*   **Note:** each time the crontab is changed, cron reports that a backup of the previous crontab was saved to `/root/.cache/crontab/crontab.bak`.

![Rocky Linux Cron Schedule Cases](rocky-linux-cron-schedule-cases.png)
*Figure 2: Terminal console editing the crontab through five reboot schedules and listing each result with `crontab -l`.*
