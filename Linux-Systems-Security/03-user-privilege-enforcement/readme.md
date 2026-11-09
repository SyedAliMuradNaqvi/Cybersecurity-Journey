# Lab 03: User Privilege Enforcement: Users, Groups & File Permissions

## 📝 Lab Overview
This laboratory documents the Linux user types, the full lifecycle of user and group accounts, login shell control, and file permission enforcement. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers password management, account expiry policies, primary and secondary group membership, the `/etc/passwd` record format, and `chmod` permission changes tested by switching between `root` and a standard user, plus ACL-based permission exceptions using `setfacl` and `getfacl`.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Test Accounts:** `ali` (standard user) and `meow` (temporary lab user)

---

## 🔍 Deep-Dive: Understanding Linux Users, Groups & Permissions

### 1. User Types
| User Type | UID Range | Default Shell | Purpose |
| :--- | :--- | :--- | :--- |
| **Root** | `0` | `/bin/bash` | Full system control |
| **Regular** | `1000`-`60000` | `/bin/bash` | Limited system control for human users |
| **System** | `1`-`999` | `/sbin/nologin` | Runs services and application-to-application communication, not human login |

*   Only root can create, delete, or modify users.
*   Installing a service such as Apache (turning a normal server into a web server) automatically creates a system user for it.

### 2. Primary vs. Secondary Groups
A group applies uniform permissions and policies to many users at once. For example, to block a website for IT staff with users `it1` to `it100`, the groups are created first and the users are added afterwards.
*   **Primary Group:** Every user has exactly one, set with `-g`. It is recorded in `/etc/passwd`.
*   **Secondary Groups:** A user can have many, set with `-G`. They are listed in `/etc/group`.

### 3. The Permission Model
A regular user can do anything inside their own home directory, but elsewhere can only read, and some areas, such as other users' home directories, cannot be read at all. Permissions are enforced on normal users, while root is never restricted by them.

| Permission | Symbol | Meaning |
| :--- | :--- | :--- |
| **Read** | `r` | View the file or directory |
| **Write** | `w` | Change it (create, delete, modify) |
| **Execute** | `x` | Enter the directory or run the file |

*   **Three Levels:** each permission is controlled separately for the **user** (file creator and owner), the **group**, and **other** (everyone else on the system).
*   **Execute First:** on a directory, execute permission has to be granted first, because without it read and write have no practical effect.
*   **Default Permissions:** a new directory is created as `drwxr-xr-x`, meaning the user has `rwx`, the group has `r-x`, and others have `r-x`.

### 4. Numeric Permissions & ACL Exceptions
Permissions can also be handled numerically, with one value per permission:

| Value | Permission |
| :--- | :--- |
| **`0`** | No permission |
| **`1`** | Execute |
| **`2`** | Write |
| **`4`** | Read |

*   **Adding Values:** the values are added together for each level, so `rwx` is `7`, `r-x` is `5`, and `rw-` is `6`.
*   **ACL Exceptions:** standard permissions only cover one owner, one group, and everyone else. An ACL adds an exception for a specific user or group without changing the general permissions.
*   **Mask:** the maximum limit of permissions that can be given through ACL entries.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to verify identities, manage accounts and groups, and enforce permissions:

### 🔎 Identity & Verification
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`id [user]`** | Displays the UID, primary GID, and group memberships of a user. | `id root`, `id ali` |
| **`echo $SHELL`** | Prints the shell assigned to the current session. | `echo $SHELL` |

### 🔑 Password Management
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`passwd`** | Sets the password of the current user. In a root shell it changes the root password, and a normal user runs it to change their own. | `passwd` |
| **`passwd [user]`** | Used from root level to set the password of another user. | `passwd ali` |

### 👤 User Management
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`useradd [user]`** | Creates a user. Default behavior assigns a UID, a GID, and a primary group with the same name. | `useradd meow` |
| **`useradd -g [group] [user]`** | Creates a user with the specified primary group. | `useradd -g fin meow` |
| **`useradd -g [group] -G [groups] [user]`** | Creates a user with a primary group and one or more secondary groups. | `useradd -g it -G accounts,fin,hr Waseem` |
| **`useradd -s /sbin/nologin [user]`** | Creates a user whose shell blocks interactive login, as used for service accounts. | `useradd -s /sbin/nologin [user]` |
| **`usermod -g [group] [user]`** | Moves a user to a different primary group. | `usermod -g hr ali` |
| **`usermod -g [group] -G [groups] [user]`** | Sets the primary group and replaces the secondary groups of a user. | `usermod -g hr -G fin,it ali` |
| **`usermod -s [shell] [user]`** | Changes the login shell of a user. | `usermod -s /sbin/nologin meow`, `usermod -s /bin/bash [user]` |
| **`chage -l [user]`** | Lists the account aging details of a user, including expiry. The default is never. | `chage -l meow` |
| **`usermod -e` / `chage -E [YYYY-MM-DD] [user]`** | Sets the date on which the account expires. | `usermod -e 2026-12-31 meow` |
| **`chage -W [days] [user]`** | Changes the number of warning days before a password expires. | `chage -W 3 meow` |
| **`userdel [user]`** | Deletes a user. The `-r` flag also removes the home directory. | `userdel -r meow` |

### 👥 Group Management
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`groupadd [group]`** | Creates a group. | `groupadd hr ; groupadd fin ; groupadd it` |
| **`groupmod` / `groupdel [group]`** | Modifies or deletes an existing group. | Group modification and removal |
| **`cat /etc/group`** | Displays the information and secondary memberships of all groups. | `cat /etc/group` |
| **`tail -n [N] /etc/passwd`** | Displays the last lines of the user account database to review recent accounts. | `tail -n 2 /etc/passwd` |

### 🔐 Permission Management
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`ls -ld`** | Displays the permission string of a directory itself. | `ls -ld /public` |
| **`chmod [a/u/g/o][+/-/=][rwx] [path]`** | Changes permissions. `a`, `u`, `g`, `o` select all, user, group, or others, while `+` adds, `-` removes, and `=` sets exactly. | `chmod a+rwx /public` |
| **`chmod og-r [path]`** | Removes the read permission from group and others. | `chmod og-r /public` |
| **`chmod a=r-- [path]`** | Sets read-only for all levels, removing every other permission. | `chmod a=r-- /public` |
| **`su [user]`** | Switches the shell to another user to test permissions. Switching to root asks for the root password. | `su ali`, `su root` |
| **`chmod a-rwx [path]`** | Removes all permissions for everyone, as a starting point for granting access only through an ACL. | `chmod a-rwx /noc` |
| **`chmod [###] [path]`** | Sets permissions numerically with one digit each for user, group, and other, where read is `4`, write is `2`, execute is `1`, and `0` is none. | Numeric permission handling |
| **`setfacl -m u:[user]:[perms] [path]`** | Modifies the ACL to give a specific user exact permissions, overriding the general permissions for that user. | `setfacl -m u:ali:r-x /oracle` |
| **`setfacl -m g:[group]:[perms] [path]`** | Modifies the ACL to give a specific group exact permissions, overriding the general permissions for that group. | `setfacl -m g:it:--- /oracle`, `setfacl -m g:noc:rwx /noc` |
| **`getfacl [path]`** | Displays the permissions and ACL entries of a file or directory, including the mask. | `getfacl /noc` |

---

## 🔧 Hands-on Case Study: User Types, Verification & Passwords

This objective documents verifying user identities and setting passwords from root level.

```bash
id root
id ali
echo $SHELL
passwd
passwd ali
```
*   **Verification:** `id root` returns UID `0`, while `id ali` returns UID `1000` with its group memberships. `echo $SHELL` prints `/bin/bash`, and `passwd` and `passwd ali` both end with "password updated successfully".
*   **Note:** short passwords trigger a warning, but root is allowed to continue. Password input is hidden on screen.

![Rocky Linux User Types and Password Verification](rocky-linux-user-types-passwords.png)
*Figure 1: Terminal console verifying the root and standard user identities with `id`, the active shell with `echo $SHELL`, and setting passwords with `passwd` and `passwd ali`.*

---

## 📂 Hands-on Case Study 2: User Management & Account Expiry

This objective documents creating a user, inspecting and changing account aging settings, and deleting the user.

```bash
useradd meow
id meow
chage -l meow
usermod -e 2026-12-31 meow
chage -l meow
chage -W 3 meow
chage -l meow
userdel -r meow
```
*   **Verification:** `useradd` assigns UID `1001` and a primary group with the same name. `chage -l` first shows the account expiry as `never`, then shows a date after `usermod -e`, and shows the warning days changed from `7` to `3` after `chage -W 3`. `userdel -r` removes the user.

![Rocky Linux User Management and Account Expiry](rocky-linux-user-management-chage.png)
*Figure 2: Terminal console showing user creation with `useradd`, account aging inspection with `chage -l`, expiry and warning day changes, and user removal with `userdel -r`.*

---

## 🧪 Hands-on Case Study 3: Groups, Primary & Secondary Membership

This objective documents creating groups and assigning primary and secondary memberships.

```bash
groupadd hr ; groupadd fin ; groupadd it
useradd -g fin meow
id meow
usermod -g hr ali
id ali
usermod -g hr -G fin,it ali
id ali
```
*   **Verification:** `meow` is created with `fin` as its primary group. `ali` is moved to `hr` as the primary group, then `-G fin,it` adds `fin` and `it` as secondary groups, so `id ali` shows all three.
*   **Note:** `usermod -G` without `-a` replaces all existing secondary groups instead of adding to them.

![Rocky Linux Primary and Secondary Group Membership](rocky-linux-groups-membership.png)
*Figure 3: Terminal console creating groups with `groupadd`, assigning a primary group with `useradd -g`, and changing primary and secondary memberships with `usermod -g` and `-G`.*

---

## 🛡️ Hands-on Case Study 4: `/etc/passwd` Format & Shell Control

This objective documents the structure of `/etc/passwd` and blocking a user's login by changing the shell.

```bash
tail -n 2 /etc/passwd
usermod -s /sbin/nologin meow
tail -n 3 /etc/passwd
```
Each line of `/etc/passwd` follows this format:
```text
username : x : UID : primary GID : comment : home directory : shell
ali:x:1000:1001::/home/ali:/bin/bash
```
*   **Verification:** the entry for `meow` changes from `/bin/bash` to a `nologin` shell, while the system account `tcpdump` already shows `nologin`, since service accounts are not meant for human login.

![Rocky Linux passwd Format and Shell Control](rocky-linux-passwd-shell-control.png)
*Figure 4: Terminal console showing `/etc/passwd` entries with `tail`, and the shell of `meow` changing from `/bin/bash` to `nologin` through `usermod -s`.*

---

## 🚀 Hands-on Case Study 5: Default Permissions & `chmod` on a Directory

This objective documents the default permissions of a new directory and the effect of granting all permissions and then read-only to everyone.

```bash
mkdir /public
cd /public
ls -ld
chmod a+rwx /public
su ali
ls
touch file.txt
ls
su root
chmod a=r-- /public
ls -ld
su ali
ls
```
*   **Default:** `ls -ld` shows `drwxr-xr-x`, meaning `rwx` for the user and `r-x` for group and others.
*   **After `chmod a+rwx`:** `ali`, who is in the "other" level for this directory, creates `file.txt` successfully.
*   **After `chmod a=r--`:** the permissions become `dr--r--r--` and `ali` gets "Permission denied" when listing the directory. Read alone is not enough without execute, and root is unaffected.
*   **Note:** the trailing `.` in `ls -ld` output indicates a security context label.

![Rocky Linux Default Permissions and chmod for All](rocky-linux-permissions-chmod-all.png)
*Figure 5: Terminal console comparing the default directory permissions, granting all permissions with `chmod a+rwx`, and restricting everyone to read-only with `chmod a=r--`.*

---

## 🔐 Hands-on Case Study 6: Removing Read from Group & Others

This objective documents how removing only the read permission changes what a standard user can do.

```bash
chmod a+rwx /public
ls -ld
chmod og-r /public
ls -ld
su ali
ls
touch ali.conf
su root
ls -ld
ls
```
*   **Verification:** the permissions change from `drwxrwxrwx` to `drwx-wx-wx`. As `ali`, `ls` is denied because read is removed, but `touch ali.conf` succeeds because write and execute remain. As root, `ls` lists both `ali.conf` and `file.txt`.

![Rocky Linux Removing Read Permission](rocky-linux-permissions-remove-read.png)
*Figure 6: Terminal console showing `chmod og-r` removing read from group and others, with the standard user unable to list the directory yet still able to create a file in it.*

---

## 🎯 Hands-on Case Study 7: ACL Exceptions for a Specific User & Group

This objective documents restricting one user and one group on a directory that is otherwise open to everyone. `ali` is limited to `r-x`, and the group `it` is denied everything.

```bash
useradd ali
useradd saad
groupadd it
usermod -g it saad
mkdir /oracle
chmod a+rwx /oracle
touch /oracle/a b c
setfacl -m u:ali:r-x /oracle
setfacl -m g:it:--- /oracle
su ali
cd /oracle
ls
touch a
su root
su saad
cd /oracle
ls
su root
getfacl /oracle
```
*   **Verification as `ali`:** `ls` works and lists `a`, but `touch a` fails with "Permission denied", since `ali` has read and execute but no write.
*   **Verification as `saad`:** `saad` belongs to the `it` group, so both `cd /oracle` and `ls` fail with "Permission denied".
*   **ACL Review:** `getfacl /oracle` lists `user:ali:r-x` and `group:it:---` next to the base entries, showing that the ACL entries override the open `rwx` permissions for those two targets.

![Rocky Linux ACL Exceptions for a User and Group](rocky-linux-acl-user-group-exceptions.png)
*Figure 7: Terminal console applying `setfacl` to limit `ali` to `r-x` and deny the `it` group on `/oracle`, tested as both users and reviewed with `getfacl`.*

---

## 🔒 Hands-on Case Study 8: Group-Only Access with ACLs & the Mask

This objective documents making a directory accessible to one group only, by removing every permission first and then granting the group access through an ACL.

```bash
groupadd noc
mkdir /noc
usermod -g noc ali
chmod a-rwx /noc
setfacl -m g:noc:rwx /noc
getfacl /noc
```
*   **Verification:** `chmod a-rwx` removes every permission for everyone, then `setfacl -m g:noc:rwx` grants the `noc` group full access. `getfacl /noc` shows `user::---`, `group::---`, `other::---`, and the exception `group:noc:rwx`.
*   **Mask:** `mask::rwx` is the maximum limit of permissions that can be given, and here it allows the full `rwx` granted to `noc`.
*   **Membership:** `usermod -g noc ali` makes `noc` the primary group of `ali`, so `ali` is part of the only group that can access `/noc`.

![Rocky Linux Group-Only ACL Access](rocky-linux-acl-group-only-access.png)
*Figure 8: Terminal console removing all permissions on `/noc`, granting the `noc` group access with `setfacl`, and reviewing the result and mask with `getfacl`.*
