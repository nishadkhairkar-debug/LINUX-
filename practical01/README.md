# Practical 1: Pre-Lab – Explore the Linux Environment and Basic Commands

**Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)  
**Module:** Module I – Linux Ecosystem & Command Line Proficiency  
**Mapped CO(s):** CO1  
**Difficulty:** Basic  

---

## Aim
To become familiar with the Linux terminal, shell environment, filesystem navigation, and essential commands for creating and managing files and directories.

---

## Prerequisites & Tools Required
* **Prerequisites:** Basic computer operation and familiarity with files and folders; access to an Ubuntu Linux system or virtual machine.
* **Software / Tools:** Ubuntu Linux, Bash terminal, and a text editor such as Nano.

---

## Procedure
1. Open Terminal (`Ctrl+Alt+T`).
2. Display the current working directory using `pwd`.
3. List files and directories using `ls` and `ls -la`.
4. Navigate to the home directory and create a laboratory folder (`~/NSECIT401P/Practical01`).
5. Create a subdirectory and an empty text file (`introduction.txt`).
6. Write a short line into the file and display its contents.
7. Copy, rename, and remove only the practice files created in this exercise.
8. Display the current date, logged-in username, and system information.

---

## Commands Executed

```bash
pwd
whoami
date
uname -a
ls
ls -la
cd ~
mkdir -p ~/NSECIT401P/Practical01
cd ~/NSECIT401P/Practical01
touch introduction.txt
echo "Linux shell scripting laboratory" > introduction.txt
cat introduction.txt
cp introduction.txt introduction_backup.txt
mv introduction_backup.txt copy_of_introduction.txt
ls -l
rm copy_of_introduction.txt
cd ~
```

---

## Command-Wise Observation

| Sr. No. | Command | Description | Observation / Output |
| :---: | :--- | :--- | :--- |
| 1 | `pwd` | Prints the current working directory. | Displays the full path of the active directory (e.g., `/home/username`). |
| 2 | `whoami` | Displays the currently logged-in username. | Prints the active Linux user account name. |
| 3 | `date` | Displays the current system date and time. | Shows the current day, date, time, and timezone. |
| 4 | `uname -a` | Displays detailed system and kernel information. | Outputs kernel name, hostname, kernel release, and architecture. |
| 5 | `ls` / `ls -la` | Lists directory contents (`-la` includes hidden files and detailed info). | Displays visible and hidden (`.` prefixed) files with permissions and sizes. |
| 6 | `mkdir -p ~/NSECIT401P/Practical01` | Creates the practice directory and any missing parent directories. | Successfully creates the nested directory without errors. |
| 7 | `cd ~/NSECIT401P/Practical01` | Changes the current working directory to `Practical01`. | Terminal prompt updates to the `Practical01` folder. |
| 8 | `touch introduction.txt` | Creates an empty file named `introduction.txt`. | Empty file is created in the current directory. |
| 9 | `echo "Linux shell scripting laboratory" > introduction.txt` | Writes text into `introduction.txt` using output redirection. | Saves the specified line into the file. |
| 10 | `cat introduction.txt` | Displays the contents of `introduction.txt`. | Prints `Linux shell scripting laboratory`. |
| 11 | `cp introduction.txt introduction_backup.txt` | Copies `introduction.txt` to a new backup file. | Creates an identical copy named `introduction_backup.txt`. |
| 12 | `mv introduction_backup.txt copy_of_introduction.txt` | Renames `introduction_backup.txt` to `copy_of_introduction.txt`. | Original backup name is replaced by the new filename. |
| 13 | `ls -l` | Lists files in long format. | Shows both `introduction.txt` and `copy_of_introduction.txt` with metadata. |
| 14 | `rm copy_of_introduction.txt` | Deletes the practice copy file. | Removes `copy_of_introduction.txt` permanently. |
| 15 | `cd ~` | Navigates back to the user's home directory. | Prompt returns to `~`. |

---

## Output Screenshots

<img width="1505" height="967" alt="Screenshot 2026-12-22 231028" src="https://github.com/user-attachments/assets/72ef5d02-cd81-419b-9f8b-4abae16918b0" />


---

## Conclusion
Successfully navigated the Linux filesystem using the Bash terminal, inspected system and user details, and performed essential file and directory operations (`mkdir`, `touch`, `cp`, `mv`, `rm`) safely inside a dedicated practice directory.

---

## Post-Lab Questions

**1. Which command displays hidden files?**  
`ls -a` (or `ls -la` for a detailed list) displays hidden files and directories whose names begin with a dot (`.`).

**2. What is the difference between `cp` and `mv`?**  
`cp` creates a duplicate copy of a file or directory while keeping the original intact. `mv` moves a file or directory to a new location (or renames it) without leaving a copy at the original path.

**3. Why should students practise file deletion only inside a dedicated directory?**  
Linux command-line deletion (`rm`) is permanent and does not move files to a Recycle Bin. Practising inside a dedicated directory prevents accidental deletion of important personal files or critical system files.
