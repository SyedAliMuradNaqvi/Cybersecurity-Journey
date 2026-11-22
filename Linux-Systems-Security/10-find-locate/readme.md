# Lab 10: Finding Files: find and locate

## 📝 Lab Overview
This laboratory documents the two main tools for searching the file system, `find` and `locate`. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise compares real-time searching with database searching, updates the `locate` database, and uses `find` filters for name, emptiness, owner, and size.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`

---

## 🔍 Deep-Dive: Understanding find & locate

### 1. Real-Time vs. Database Search
*   **`find`** searches the file system in real time.
*   **`locate`** searches a pre-built database.
*   The database is updated by `updatedb`, and by default it is refreshed after 24 hours, so a newly created file does not appear in `locate` until the database is updated.

### 2. Comparison Table
| Feature | `locate` | `find` |
| :--- | :--- | :--- |
| **Speed** | Very fast | Slower |
| **Real-time** | No, it uses a database | Yes |
| **Search criteria** | Basic, by name only | Advanced, such as size, type, and permissions |
| **Recursive** | Yes, always | Yes, configurable |
| **Database required** | Yes | No |
| **Can execute commands** | No | Yes, with the `-exec` option |
| **Permission-based search** | No | Yes |
| **Size-based search** | No | Yes |
| **Time-based search** | No | Yes |

*   **Choosing a Tool:** `locate` is best for a quick lookup by name, and `find` is best when the result must be current or the search needs more than a name.

### 3. find Syntax & Filters
A `find` command starts with the directory to search, followed by the filters:
```text
find [where to search] [filters]
```

| Filter | Meaning | Example |
| :--- | :--- | :--- |
| **`-name`** | Match by file name | `find /etc -name fstab` |
| **`-type f`** | Regular files only | `find /var -type f` |
| **`-empty`** | Empty files | `find . -type f -empty` |
| **`-user [name]`** | Files owned by a user | `find /home -user ali` |
| **`-size +1M`** | Files larger than 1 MB | `find /var -size +1M` |

*   A `.` as the starting point means the current directory.
*   Quotes around a pattern such as `"*.log"` keep the shell from expanding the wildcard before `find` receives it.

---

## 🛠️ Verification & Command Execution Ledger

The following commands were deployed to search for files:

### 🔎 Real-Time Search with find
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`find [path] [filters]`** | Searches in real time starting at a path, filtering by name, type, size, owner, and more. | `find TEST`, `find /etc -name fstab` |
| **`find [path] -type f -empty`** | Finds empty regular files, searching the subdirectories as well. | `find . -type f -empty` |
| **`find [path] -user [user]`** | Finds the files owned by a user. | `find /home -user ali` |
| **`find [path] -type f -name "[pattern]" -size +[size]`** | Combines the file type, a name pattern, and a minimum size in one search. | `find /var -type f -name "*.log" -size +1M` |

### 📇 Database Search with locate
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`locate [text]`** | Searches the pre-built database and lists every path that contains the text. | `locate TEST` |
| **`updatedb`** | Updates the database that `locate` searches. | `updatedb` |

---

## 🔧 Hands-on Case Study: find vs. locate

This objective documents searching for a newly created directory with both tools, updating the `locate` database, and searching by name.

```bash
mkdir TEST
ls | grep "TEST"
find TEST
locate TEST
updatedb
locate TEST
find /etc -name fstab
```
*   **`find`:** `find TEST` finds the new directory immediately, because it searches in real time.
*   **`locate` before the update:** the first `locate TEST` fails, because its database file, `/var/lib/plocate/plocate.db`, does not exist yet. On a system that already has a database, it would instead return nothing until the database is updated.
*   **`locate` after the update:** once `updatedb` has run, `locate TEST` lists `/TEST`.
*   **Name search:** `find /etc -name fstab` returns `/etc/fstab`.
*   **Note:** `locate` lists every path that contains the text, which is why other paths such as `TEST-PQ.pmod` and the `EVP_RAND` manual pages also appear.

![Rocky Linux find vs locate](rocky-linux-find-vs-locate.png)
*Figure 1: Terminal console comparing `find` and `locate` on a new `TEST` directory, updating the database with `updatedb`, and searching `/etc` for `fstab` by name.*

---

## 📂 Hands-on Case Study 2: Filtering with find

This objective documents searching for empty files, files owned by a user, and large log files.

```bash
cd /etc
find . -type f -empty
find /home -user ali
find /var -type f -name "*.log" -size +1M
```
*   **Empty files:** `find . -type f -empty` lists the empty regular files under `/etc` and its subdirectories, such as `./crypttab`, `./cron.deny`, `./motd`, and `./exports`.
*   **Owner:** `find /home -user ali` lists everything owned by `ali`, starting with `/home/ali` and including hidden files such as `.bashrc` and `.bash_profile`.
*   **Size and name:** `find /var -type f -name "*.log" -size +1M` returns one file, `/var/log/anaconda/journal.log`.

![Rocky Linux find Empty Files](rocky-linux-find-empty-files.png)
*Figure 2: Terminal console listing the empty regular files under `/etc` with `find . -type f -empty`.*

![Rocky Linux find by User and Size](rocky-linux-find-user-size.png)
*Figure 3: Terminal console searching for files owned by `ali` in `/home`, and for log files larger than 1 MB in `/var`.*
