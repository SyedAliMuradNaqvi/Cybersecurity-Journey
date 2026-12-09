# Lab 17: Sudo Access

## 📝 Lab Overview
This laboratory documents how administrators give users controlled administrative rights without sharing the root login. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers the two ways of granting `sudo`, editing the sudoers file safely with `visudo`, `sudo` with and without a password, limiting a user to one specific command, and checking the `sudo` log. It builds on the users, groups, and least privilege ideas of Lab 03.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Test Users:** `ali`, `saad`, and `abbas`

---

## 🔍 Deep-Dive: Understanding sudo

### 1. What sudo Is
`sudo` stands for superuser do. It lets a user carry out administrative commands without logging in as root. By default it asks for the user's own password.

### 2. Two Ways to Grant sudo
| Method | How |
| :--- | :--- |
| **`wheel` group** | Add the user to the `wheel` group |
| **sudoers file** | Add a rule for the user in `/etc/sudoers`, edited with `visudo` |

### 3. The sudoers File & `visudo`
`/etc/sudoers` holds the `sudo` permissions. If it becomes corrupt, users can no longer use `sudo`, so it must only be edited with `visudo`:
*   It opens the file in `vi` by default.
*   It locks the file while it is being edited.
*   It checks the syntax and warns before saving.

A rule follows the pattern `user MACHINE=COMMANDS`. Taking `saad ALL=(ALL) ALL` as an example:

| Part | Meaning |
| :--- | :--- |
| **`saad`** | The user the rule applies to. A `%` in front, as in `%wheel`, means a group. |
| **`ALL`** (before the `=`) | The machines the rule applies to |
| **`(ALL)`** | The users the commands may be run as |
| **`ALL`** (last) | The commands that are allowed. A specific command is written with its full path. |

The `wheel` group has two modes in the file:

| Line | Meaning |
| :--- | :--- |
| **`%wheel ALL=(ALL) ALL`** | Members of `wheel` run all commands, with a password. This line is active. |
| **`# %wheel ALL=(ALL) NOPASSWD: ALL`** | The same without a password. This line is commented out. |

### 4. With and Without a Password
*   **Default:** `sudo` asks for a password.
*   **`NOPASSWD`:** automation and monitoring systems, such as backup and maintenance scripts, cannot type a password, so a rule without one is configured for them.
*   **`sudo -k`:** removes the password from the cache, so the next `sudo` asks again.
*   **Rule order:** when several rules match a command, the last matching rule is used.

### 5. Best Practices & Recovery
*   Never use another editor instead of `visudo`.
*   Grant only the commands a user needs, not all of them.
*   Give `NOPASSWD` only for service commands, not to normal users in general.
*   Always make a copy of the sudoers file first.
*   **If `sudo` is broken:** reboot, log in through single-user or rescue mode, and correct the mistake with `visudo`.
*   **If there is no root access:** boot from a live CD or recovery disk, which takes time but is reliable.

---

## 🛠️ Verification & Command Execution Ledger

The following commands and rules were deployed to grant and check `sudo` access:

### 👑 Using sudo
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`sudo [command]`** | Runs one command with administrator rights after asking for the user's own password. | `sudo ls /root`, `sudo whoami` |
| **`sudo -k`** | Clears the cached password, so the next `sudo` asks again. | `sudo -k` |
| **`whoami`** | Shows the current user. | `whoami` |

### 👥 Granting Access
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`useradd [user]` / `passwd [user]`** | Creates a user and sets the password, as in Lab 03. | `useradd saad`, `passwd saad` |
| **`usermod -aG wheel [user]`** | Adds a user to the `wheel` group, which grants `sudo`. | `usermod -aG wheel ali` |
| **`visudo`** | Edits `/etc/sudoers` safely by locking it and checking the syntax before saving. | `visudo` |
| **`[user] ALL=(ALL) ALL`** | Rule that gives a user full `sudo` rights. | `saad ALL=(ALL) ALL` |
| **`[user] ALL=(ALL) NOPASSWD: [command]`** | Rule that lets a user run one command without a password. | `saad ALL=(ALL) NOPASSWD: /usr/bin/systemctl status sshd` |
| **`[user] ALL=(ALL) [command]`** | Rule that limits a user to one specific command. | `abbas ALL=(ALL) /usr/bin/systemctl status firewalld` |

### 🔎 Verification & Logs
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`cat /etc/group \| grep [user]`** | Shows the groups that match a user name. | `cat /etc/group \| grep abbas` |
| **`sudo tail /var/log/secure`** | Shows the last lines of the log where `sudo` use is recorded. | `sudo tail /var/log/secure` |
| **`sudo tail /var/log/secure \| grep sudo`** | Filters the log down to the `sudo` entries. | `sudo tail /var/log/secure \| grep sudo` |

---

## 🔧 Hands-on Case Study: Granting sudo with the wheel Group

This objective documents a user who cannot use `sudo`, and giving access by adding the user to `wheel`.

```bash
useradd ali
passwd ali
su ali
sudo ls /root
su root
usermod -aG wheel ali
su ali
sudo ls /root
sudo whoami
whoami
```
*   **Before:** `sudo ls /root` as `ali` is refused with `ali is not in the sudoers file.`
*   **After:** once `ali` is in the `wheel` group, the same command asks for his password and lists the contents of `/root`.
*   **Verification:** `sudo whoami` prints `root`, while `whoami` still prints `ali`. `sudo` runs only that one command as root.

![Rocky Linux sudo with the wheel Group](rocky-linux-sudo-wheel-group.png)
*Figure 1: Terminal console showing `sudo` refused for `ali`, `ali` added to the `wheel` group with `usermod -aG`, and `sudo ls /root` and `sudo whoami` then working.*

---

## 📂 Hands-on Case Study 2: Adding a User with visudo

This objective documents giving a user `sudo` rights by adding a rule to the sudoers file.

```bash
useradd saad
passwd saad
visudo
su saad
sudo ls /root
whoami
sudo whoami
```
In `visudo`, this rule is added under the line for `root`, and the file is saved with `:wq`:
```text
saad ALL=(ALL) ALL
```
*   **Verification:** as `saad`, the first `sudo` use shows the standard `sudo` reminder message, asks for the password, and lists `/root`. `whoami` prints `saad`, and `sudo whoami` prints `root`.

![Rocky Linux sudoers File in visudo](rocky-linux-visudo-sudoers-file.png)
*Figure 2: Terminal console showing the sudoers file in `visudo`, with the rule for `saad` under `root` and the `wheel` group lines.*

![Rocky Linux sudo for saad](rocky-linux-sudo-user-saad.png)
*Figure 3: Terminal console showing `saad` using `sudo` to list `/root`, with `whoami` printing `saad` and `sudo whoami` printing `root`.*

---

## 🧪 Hands-on Case Study 3: sudo With and Without a Password

This objective documents running one command without a password while all others still ask for it.

```bash
su saad
sudo pwd
sudo -k
su root
visudo
su saad
sudo systemctl status sshd
sudo -k
sudo pwd
```
The rules in the sudoers file are:
```text
saad ALL=(ALL) ALL
saad ALL=(ALL) NOPASSWD: /usr/bin/systemctl status sshd
```
*   **With a password:** `sudo pwd` asks for the password and prints `/root`.
*   **Without a password:** after the `NOPASSWD` rule is added, `sudo systemctl status sshd` shows that `sshd` is `active (running)` and `enabled` without asking for a password.
*   **Other commands:** after `sudo -k` clears the cache, `sudo pwd` asks for the password again, since `NOPASSWD` covers only that one command.
*   **Note:** the specific rule comes after the general one, and the last matching rule is the one used.

![Rocky Linux sudo With and Without a Password](rocky-linux-sudo-nopasswd.png)
*Figure 4: Terminal console showing `sudo pwd` asking for a password, `sudo systemctl status sshd` running without one, and `sudo pwd` asking again after `sudo -k`.*

---

## 🛡️ Hands-on Case Study 4: Limiting a User to One Command

This objective documents a user who can run exactly one command with `sudo`.

```bash
useradd abbas
cat /etc/group | grep abbas
passwd abbas
su abbas
sudo ls
su root
visudo
su abbas
sudo systemctl status firewalld
sudo ls
```
The rule added in `visudo` is:
```text
abbas ALL=(ALL) /usr/bin/systemctl status firewalld
```
*   **Not in `wheel`:** `cat /etc/group | grep abbas` shows only his own group, `abbas:x:1002:`, and `sudo ls` is refused with `abbas is not in the sudoers file.`
*   **Allowed command:** after the rule is added, `sudo systemctl status firewalld` works and shows the state of the firewall service.
*   **Any other command:** `sudo ls` is now refused with `Sorry, user abbas is not allowed to execute '/bin/ls' as root`.
*   **Note:** the warning lines in the `firewalld` log output are unrelated to `sudo`.

![Rocky Linux sudo Limited to One Command](rocky-linux-sudo-specific-command.png)
*Figure 5: Terminal console showing `abbas` refused for `sudo ls`, allowed to run `sudo systemctl status firewalld`, and refused again for `sudo ls` once the rule is in place.*

---

## 🚀 Hands-on Case Study 5: Checking the sudo Log

This objective documents reading the log where `sudo` records its use.

```bash
sudo tail /var/log/secure
sudo ls
sudo tail /var/log/secure
sudo tail /var/log/secure | grep sudo
```
*   **What a line shows:** an entry such as `saad : TTY=pts/0 ; PWD=/root ; USER=root ; COMMAND=/bin/ls` records who ran the command, from which terminal and directory, as which user, and which command.
*   **Sessions:** each use opens and closes a session for root, and the log also records a failed password attempt as an `authentication failure`.
*   **Self-logging:** `sudo tail /var/log/secure` appears in the log as well, because every `sudo` command is recorded.
*   **Checking for misuse:** `grep sudo` filters the log down to the `sudo` entries.

![Rocky Linux sudo Log](rocky-linux-sudo-secure-log.png)
*Figure 6: Terminal console reading the `sudo` entries in `/var/log/secure`, with the user, terminal, directory, and command of each use.*
