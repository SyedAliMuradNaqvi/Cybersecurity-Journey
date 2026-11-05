# Lab 02: Command Operators, Redirection & Workflow Control

## 📝 Lab Overview
This laboratory documents the operators that control where command output goes and how multiple commands are chained together in a single line. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers output and append redirection, command separators, pipes, and logical OR and AND chaining, and demonstrates how each one behaves when the first command succeeds or fails.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Working Directory:** `~/PRACTICE` (carried over from Lab 01)

---

## 🔍 Deep-Dive: Understanding Command Success, Failure & Flow Control

Every command finishes with either a success or a failure result. Operators use that result, or the command's output, to decide what runs next.

| Operator | Name | Command 2 Runs When | Output of Command 1 |
| :--- | :--- | :--- | :--- |
| **`;`** | Command Separator | Always, independent of Command 1 | Not passed on |
| **`\|`** | Pipe | Always, regardless of Command 1 | Becomes the input of Command 2 |
| **`\|\|`** | Logical OR | Only if Command 1 fails | Not passed on |
| **`&&`** | Logical AND | Only if Command 1 succeeds | Not passed on |

*   **`>` and `>>`** work differently. They do not chain commands, but send output into a file instead of the screen.

---

## 🛠️ Verification & Command Execution Ledger

The following operators were deployed to redirect output, chain commands, and build conditional workflows:

### 📝 Output Redirection
| Operator | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`>`** | Output redirect. Writes output to a file, overwriting any existing content, and creates the file if it does not exist. | `echo HELLO CORVIT > PRACTICE/log.txt` |
| **`>>`** | Append redirect. Adds output to the end of a file without overwriting its existing content. | `echo HELLO WORLD >> log.txt` |

### 🔗 Command Chaining
| Operator | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`;`** | Command separator. Runs each command one after another, independent of whether earlier commands succeed or fail. | `mkdir /root/dir1 ; cd`, `ls none ; cd /` |
| **`\|`** | Pipe (command concatenator). Always runs command 2 regardless of whether command 1 succeeds or fails, feeding the output of command 1 in as the input of command 2. Works with plain text content only. | `ls PRACTICE \| grep "log"`, `ls NONE \| wc -c` |
| **`\|\|`** | Logical OR. Runs the second command only when the first fails, which makes it suited to creating backups. | `cat backup1 \|\| cat backup2` |
| **`&&`** | Logical AND. Runs the second command only when the first succeeds, which makes it suited to deployment pipelines and building workflows. | `mkdir ALI && cd ALI && touch {1..10} && ls` |

---

## 🔧 Hands-on Case Study: Output & Append Redirection

This objective documents writing command output into a file with `>` and adding to it with `>>`.

```bash
mkdir PRACTICE
echo HELLO CORVIT > PRACTICE/log.txt
cat PRACTICE/log.txt
cd PRACTICE
echo HELLO WORLD >> log.txt
cat log.txt
```
*   **Verification:** `>` writes `HELLO CORVIT` into `log.txt`. `>>` adds `HELLO WORLD` beneath it, so the final `cat` shows both lines.
*   **Note:** `PRACTICE` already exists from Lab 01, so `mkdir` reports that it exists and the redirection still works.

![Rocky Linux Output and Append Redirection](output%20redirect%20%26%20append%20redirect.png)
*Figure 1: Terminal console demonstrating output redirection via `>` creating `log.txt`, followed by append redirection via `>>` adding a second line to the same file.*

---

## 📂 Hands-on Case Study 2: Command Separator (`;`)

This objective documents how `;` runs the second command whether the first succeeds or fails.

```bash
mkdir /root/dir1 ; cd
ls
ls none ; cd /
ls
```
*   **Case 1 (success):** `mkdir` succeeds, then `cd` with no argument returns to the home directory, where `ls` shows the new `dir1`.
*   **Case 2 (failure):** `ls none` fails with "No such file or directory", but `cd /` still runs and `ls` lists the root directory.

![Rocky Linux Command Separator Behavior](command%20separator.png)
*Figure 2: Terminal console comparing `;` after a successful command and after a failed command, confirming the second command runs in both cases.*

---

## 🧪 Hands-on Case Study 3: Pipe (`|`)

This objective documents how `|` passes the output of one command into the input of the next.

```bash
ls PRACTICE | grep "log"
ls NONE | wc -c
```
*   **Case 1 (success):** the file listing from `ls` becomes the input of `grep`, which displays only the `log.txt` line.
*   **Case 2 (failure):** `ls NONE` fails and its error appears on screen, but the pipe still runs `wc -c`, which counts `0` bytes because the failed command passed no output through. This confirms that `|` runs command 2 regardless of whether command 1 succeeds.

![Rocky Linux Pipe Behavior](pipe.png)
*Figure 3: Terminal console demonstrating `ls` output filtered by `grep` through a pipe, and `wc -c` still running when the first command fails.*

---

## 🛡️ Hands-on Case Study 4: Logical OR (`||`) for Backups

This objective documents how `||` falls back to a second command only when the first one fails.

```bash
touch backup1 backup2
echo hello > backup1 ; echo hola > backup2
cat backup1 || cat backup2
rm backup1
cat backup1 || cat backup2
```
*   **Case 1 (first succeeds):** `cat backup1` prints `hello` and `cat backup2` never runs.
*   **Case 2 (first fails):** after `backup1` is removed, `cat backup1` fails with "No such file or directory", so `cat backup2` runs and prints `hola`.
*   **Note:** the `rm` confirmation prompt comes from the root shell's `rm -i` alias.

![Rocky Linux Logical OR Backup Fallback](Logical%20OR.png)
*Figure 4: Terminal console showing `||` skipping the second command when the first succeeds, and falling back to the backup file when the first fails.*

---

## 🚀 Hands-on Case Study 5: Logical AND (`&&`) for Workflows

This objective documents how `&&` chains commands so each one runs only if the previous one succeeded.

```bash
mkdir ALI && cd ALI && touch {1..10} && ls
```
*   **Verification:** the directory is created, entered, and filled with ten files, and `ls` lists `1` to `10`. Each step ran only because the one before it succeeded.

![Rocky Linux Logical AND Workflow Chain](Logical%20AND.png)
*Figure 5: Terminal console chaining `mkdir`, `cd`, `touch`, and `ls` with `&&`, creating the `ALI` directory and ten files in a single conditional workflow.*
