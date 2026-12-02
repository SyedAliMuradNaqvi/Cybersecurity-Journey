# Lab 14: Shell Scripting

## 📝 Lab Overview
This laboratory documents what the shell is and how to automate tasks with shell scripts. Using the same **Rocky Linux** environment hosted on **VMware Workstation Pro**, this exercise covers the shell types, the structure of a script, creating and running scripts, variables, user input and output, and control flow with `if` statements and `for` loops.

---

## ⚙️ Infrastructure & Environment Topology
This lab reuses the isolated sandbox built in Lab 01.

*   **Hypervisor Platform:** VMware Workstation Pro
*   **Operating System:** Rocky Linux (Minimal / Default Server Installation)
*   **Host-Only Isolation Plane:** `VMnet1`
*   **Virtual Network Name:** `Linux-Server-Corvit`
*   **Script Directory:** `/myscripts`

---

## 🔍 Deep-Dive: Understanding the Shell & Shell Scripts

### 1. What a Shell Is
The shell is the interface between you and the Linux kernel. It reads the commands you type and passes them to the operating system.

| Layer | Role |
| :--- | :--- |
| **User** | Interacts with the system |
| **Application** | Programs you run |
| **Shell** | Interprets your commands |
| **Kernel** | Manages the hardware resources |
| **Hardware** | The physical components |

### 2. Types of Shell
| Shell | Name | Description |
| :--- | :--- | :--- |
| **`sh`** | Bourne shell | The original Unix shell |
| **`bash`** | Bourne Again Shell | The default on most Linux systems |
| **`ksh`** | Korn shell | Common in Unix environments |
| **`csh`** | C shell | Uses C-like syntax |

*   **Switching shells:** a shell is started by typing its name, such as `bash` or `ksh`, and `exit` goes back one shell.
*   **Finding your shell:** `echo $0` shows the current shell, `cat /etc/shells` lists the available shells, and the default shell of each user is stored in `/etc/passwd`, as seen in Lab 03.
*   These commands come from the lecture slide and were not run in this lab.

### 3. What a Shell Script Is
A shell script is a plain text file containing a list of commands that the shell runs from top to bottom, which automates a task you would otherwise type by hand.

| Element | Example | Meaning |
| :--- | :--- | :--- |
| **Shebang** | `#!/bin/bash` | The first line, which tells the operating system which interpreter to use |
| **Comments** | `# text` | Notes for humans, ignored by the shell |
| **Commands** | `echo`, `cp`, `grep` | The actual work the script performs |
| **Statements** | `if`, `while`, `for` | Logic and loops that control the flow |

### 4. Making & Running a Script
1.  Write the script in a text editor, such as `nano`.
2.  Give it execute permission with `chmod a+x [script]`.
3.  Run it from the current directory with `./[script]`, or from anywhere with its full path.

### 5. Variables, Input & Output
*   **Variables:** a value is defined once, such as `a=Ali`, and used with `$a`. When the value changes, it changes in the entire script. There are no spaces around the `=`.
*   **Output:** `echo` prints text, and `echo` on its own prints an empty line to add space.
*   **Input:** `read` stores what the user types in a variable.

### 6. Control Statements
```bash
if [ condition ]
then
commands
else
commands
fi
```
*   **`if`:** runs the commands after `then` when the condition is true, and the commands after `else` when it is false. `fi` closes the statement.
*   **Spacing:** there must be a space after `[` and before `]`.
*   **`-eq`:** tests whether two numbers are equal.
*   **`for`:** repeats the commands between `do` and `done` once for each value in a list.

---

## 🛠️ Verification & Command Execution Ledger

The following commands and script elements were deployed to build and run scripts:

### 📝 Creating & Running Scripts
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`nano [script]`** | Creates or edits the script file. | `nano output-screen` |
| **`cat [script]`** | Displays the script to check its contents. | `cat output-screen` |
| **`chmod a+x [script]`** | Gives execute permission to everyone. | `chmod a+x output-screen` |
| **`./[script]`** | Runs the script from the current directory. | `./output-screen` |
| **`/[full path]/[script]`** | Runs the script from anywhere using its full path. | `/myscripts/output-screen` |

### 🔤 Script Elements
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`#!/bin/bash`** | The shebang, which sets `bash` as the interpreter. | First line of every script |
| **`# [text]`** | A comment, ignored by the shell. | `# This is my first script` |
| **`echo [text]`** | Prints text. On its own it prints an empty line. | `echo Hello World` |
| **`[name]=[value]`** | Defines a variable. | `a=Ali` |
| **`$[name]`** | Uses the value of a variable. | `echo My first name is $a` |
| **`read [variable]`** | Reads what the user types into a variable. | `read a` |

### 🔀 Control Statements
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`if` / `then` / `else` / `fi`** | Runs different commands depending on a condition, and `fi` ends the statement. | `if [ $count -eq 100 ]` |
| **`-eq`** | Tests whether two numbers are equal. | `[ $count -eq 100 ]` |
| **`for` / `do` / `done`** | Repeats commands once for each value in a list. | `for i in 1 2 3 4 5` |

### 🐚 Shell Information
| Command & Flags | Technical Purpose & Features | Applied Execution Context |
| :--- | :--- | :--- |
| **`echo $0`** | Shows the current shell. | `echo $0` |
| **`cat /etc/shells`** | Lists the available shells. | `cat /etc/shells` |
| **`bash` / `exit`** | Starts a shell by name, and goes back one shell. | `bash`, `exit` |

---

## 🔧 Hands-on Case Study: Creating & Running Scripts

This objective documents writing two scripts, giving them execute permission, and running them.

```bash
cd /
mkdir myscripts
cd myscripts
nano output-screen
cat output-screen
chmod a+x output-screen
./output-screen
```
The script `output-screen` contains:
```bash
#!/bin/bash
# This is my first script
echo Hello World
```
*   **Verification:** `./output-screen` prints `Hello World`.

The second script, `run-commands`, runs several commands in a row:
```bash
nano run-commands
cat run-commands
chmod a+x run-commands
./run-commands
```
```bash
#!/bin/bash
whoami
echo
pwd
echo
hostname
echo
ls -ltr
```
*   **Verification:** the output shows the user `root`, the directory `/myscripts`, the host name `LInux-Server-Corvit`, and the listing of the two scripts. The `echo` lines print the empty lines between the results.
*   **`ls -ltr`:** `-l` gives the long listing, `-t` sorts by modification time, and `-r` reverses the order, so the oldest file is first.

![Rocky Linux Hello World Script](rocky-linux-script-hello-world.png)
*Figure 1: Terminal console creating the `/myscripts` directory, writing the `output-screen` script, giving it execute permission, and running it to print `Hello World`.*

![Rocky Linux Script Running Commands](rocky-linux-script-run-commands.png)
*Figure 2: Terminal console running the `run-commands` script, which prints the user, directory, host name, and a time-sorted file listing.*

---

## 📂 Hands-on Case Study 2: Variables

This objective documents defining variables once and using them in several places.

```bash
nano variable-command
cat variable-command
chmod a+x variable-command
./variable-command
```
```bash
#!/bin/bash
#example for defining variable
a=Ali
b=Murad
c=Linux
echo My first name is $a
echo my surname is $b
echo my subject is $c
```
*   **Verification:** the script prints `My first name is Ali`, `my surname is Murad`, and `my subject is Linux`.
*   **Benefit:** changing a value once at the top changes it everywhere it is used in the script.

![Rocky Linux Script Variables](rocky-linux-script-variables.png)
*Figure 3: Terminal console running the `variable-command` script, which defines three variables and prints them in sentences.*

---

## 🧪 Hands-on Case Study 3: User Input

This objective documents reading input with `read` and using it to rename a file.

```bash
nano input-script
cat input-script
chmod a+x input-script
./input-script
```
```bash
#!/bin/bash
#Read user input

echo What is your first name?
read a
echo
echo What is your last name?
read b
echo
echo Hello $a $b
```
*   **Verification:** the script asks for the first and last name, then prints a greeting such as `Hello ALi Murad`.

The `file-rename` script combines input, variables, and `mv`:
```bash
nano file-rename
cat file-rename
chmod a+x file-rename
touch aaa.txt
./file-rename
ls
```
```bash
#!/bin/bash

echo Enter the name of the file to be renamed
read oldfilename
echo Enter new filename
read newfilename
mv $oldfilename $newfilename
echo file has been renamed as $newfilename
```
*   **Verification:** after entering `aaa.txt` and `bbb.txt`, the script prints `file has been renamed as bbb.txt`, and `ls` lists `bbb.txt` next to the scripts, with `aaa.txt` gone.

![Rocky Linux Script User Input](rocky-linux-script-user-input.png)
*Figure 4: Terminal console running the `input-script` script, which reads a first and last name with `read` and prints a greeting.*

![Rocky Linux Script File Rename](rocky-linux-script-file-rename.png)
*Figure 5: Terminal console running the `file-rename` script, which asks for an old and a new file name and renames the file with `mv`.*

---

## 🛡️ Hands-on Case Study 4: Control Flow with if and for

This objective documents a script that makes a decision with `if`, and a script that repeats a command with `for`.

```bash
nano if-then
cat if-then
chmod a+x if-then
./if-then
```
```bash
#!/bin/bash
count=100
if [ $count -eq 100 ]
then
echo count is 100
else
echo count is not 100
fi
```
*   **Case 1:** with `count=100`, the condition is true and the script prints `count is 100`.
*   **Case 2:** after editing the script to `count=99` and running it again, the condition is false and it prints `count is not 100`.

The `for` loop repeats a command for each value in a list:
```bash
nano for-loop
cat for-loop
chmod a+x for-loop
./for-loop
```
```bash
#!/bin/bash
for i in 1 2 3 4 5
do
echo Hello $i times
done
```
*   **Verification:** the script prints `Hello 1 times` through `Hello 5 times`, one line for each value of `i`.

![Rocky Linux Script if-then](rocky-linux-script-if-then.png)
*Figure 6: Terminal console running the `if-then` script with `count=100` and then `count=99`, showing both branches of the `if` statement.*

![Rocky Linux Script for Loop](rocky-linux-script-for-loop.png)
*Figure 7: Terminal console running the `for-loop` script, which prints a greeting for each of the values 1 to 5.*
