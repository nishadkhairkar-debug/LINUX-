# Practical 2: Manage Files, Permissions, Processes and Basic User Information

**Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)  
**Module:** Module I – Linux Ecosystem & Command Line Proficiency  
**Mapped CO(s):** CO1, CO2  
**Difficulty:** Basic-Intermediate  

---

## Aim
To perform file and directory administration, inspect and modify file permissions, monitor processes, and examine user information in Linux.

---

## Prerequisites & Tools Required
* **Prerequisites:** Completion of Practical 1 and familiarity with `pwd`, `ls`, `mkdir`, `touch`, and the terminal.
* **Software / Tools:** Ubuntu Linux; optionally a faculty-provided Ubuntu virtual machine or permitted Docker environment.

---

## Procedure
1. Create a practice directory (`~/NSECIT401P/Practical02`) and a sample file (`sample.txt`).
2. Inspect file permissions using `ls -l`.
3. Change permissions using both symbolic (`chmod u+x`) and numeric (`chmod 640`) forms.
4. Display current user and group information using `whoami`, `id`, and `groups`.
5. View running processes using `ps`, `ps -ef | head`, and `top`.
6. Start a harmless background process (`sleep 300 &`) and capture its process ID (`PID=$!`).
7. Verify the process is running and terminate only the practice process using `kill`.

---

## Commands Executed

```bash
mkdir -p ~/NSECIT401P/Practical02
cd ~/NSECIT401P/Practical02
echo "Permission practice file" > sample.txt
ls -l sample.txt
chmod u+x sample.txt
ls -l sample.txt
chmod 640 sample.txt
ls -l sample.txt
whoami
id
groups
ps
ps -ef | head
top
sleep 300 &
PID=$!
echo "Started practice process with PID: $PID"
ps -p "$PID"
kill "$PID"
ps -p "$PID"
```

---

## Command-Wise Observation

| Sr. No. | Command | Description | Observation / Output |
| :---: | :--- | :--- | :--- |
| 1 | `mkdir -p ~/NSECIT401P/Practical02 && cd ~/NSECIT401P/Practical02` | Creates and enters the `Practical02` working directory. | Working directory changes to `Practical02`. |
| 2 | `echo "Permission practice file" > sample.txt` | Creates `sample.txt` with a line of text. | File `sample.txt` is created with default permissions (typically `-rw-r--r--`). |
| 3 | `chmod u+x sample.txt` | Adds execute (`x`) permission for the file owner (`u`). | `ls -l sample.txt` shows owner permissions updated to `rwx` (e.g., `-rwxr--r--`). |
| 4 | `chmod 640 sample.txt` | Sets numeric permissions: owner `rw-` (6), group `r--` (4), others `---` (0). | `ls -l sample.txt` displays `-rw-r-----`. |
| 5 | `whoami`, `id`, `groups` | Displays username, numeric UID/GID, and group memberships. | Outputs the active user account, UID, GID, and assigned groups. |
| 6 | `ps` / `ps -ef \| head` | Lists processes in the current shell / top lines of all system processes. | Displays PID, PPID, user, and command details for running processes. |
| 7 | `top` | Opens an interactive real-time process and resource monitor. | Displays live CPU, memory usage, and active processes (exited with `q`). |
| 8 | `sleep 300 &` and `PID=$!` | Starts a 300-second sleep process in the background and saves its PID. | Background job starts and `$PID` stores its process ID. |
| 9 | `ps -p "$PID"` | Checks the status of the specific background PID. | Confirms the `sleep` process is actively running. |
| 10 | `kill "$PID"` and `ps -p "$PID"` | Terminates the practice process and verifies termination. | Second `ps -p "$PID"` shows no running process for that PID. |

---

## Output Screenshots

<img width="1917" height="1017" alt="Screenshot 2026-12-18 152811" src="https://github.com/user-attachments/assets/74267e2c-5a66-471b-ba71-21c68925b8b1" />
<img width="1917" height="841" alt="Screenshot 2026-12-18 152825" src="https://github.com/user-attachments/assets/7394b6e2-d7f0-403f-9218-a4bc61f06569" />
<img width="1917" height="386" alt="Screenshot 2026-12-18 152832" src="https://github.com/user-attachments/assets/6b2830f5-7e42-48be-8453-5f22a0302843" />


## Conclusion
Successfully inspected and modified Linux file permissions using symbolic and numeric `chmod` modes, retrieved user and group details, monitored system processes, and safely started and terminated a background process by its PID.

---

## Post-Lab Questions

**1. Explain the meaning of read, write, and execute permissions.**  
* **Read (`r`, 4):** Allows viewing file contents or listing directory contents.
* **Write (`w`, 2):** Allows modifying/deleting a file or creating/removing files inside a directory.
* **Execute (`x`, 1):** Allows running a file as a program/script or entering (`cd`) a directory.

**2. What is the difference between `chmod 755` and `chmod 644`?**  
`chmod 755` (`rwxr-xr-x`) gives the owner full read, write, and execute permissions, while group and others get read and execute permissions (commonly used for scripts and directories). `chmod 644` (`rw-r--r--`) gives the owner read and write permissions, and group and others read-only permissions (commonly used for regular text/data files).

**3. What information is displayed by `ps -ef`?**  
`ps -ef` displays a full-format listing of all running processes on the system, including `UID` (owner), `PID` (process ID), `PPID` (parent process ID), `C` (CPU utilization), `STIME` (start time), `TTY` (terminal), `TIME` (cumulative CPU time), and `CMD` (command name/arguments).

**4. Why should `kill` be used carefully?**  
Terminating the wrong PID—especially a critical system process or active service—can cause unsaved data loss, application crashes, or system instability.

**5. What is a container, and how does it differ from a virtual machine?**  
A container packages an application and its dependencies into an isolated user-space environment that shares the host operating system's kernel, making it lightweight and fast to start. A virtual machine (VM) emulates full hardware and runs a complete guest operating system with its own kernel, consuming more memory and CPU overhead.
