# Practical 4: Manipulate and Extract Text Data Using `sed` and `awk`

**Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)  
**Module:** Module II – Text Processing & Data Manipulation Mastery  
**Mapped CO(s):** CO2, CO3  
**Difficulty:** Intermediate  

---

## Aim
To perform search, substitution, deletion, field processing, pattern scanning, and report generation using `sed` and `awk`.

---

## Prerequisites & Tools Required
* **Prerequisites:** Completion of Practical 3 and basic understanding of text files and comma-separated fields.
* **Software / Tools:** Ubuntu Linux (WSL/VM), Bash Shell, `sed`, `awk`, and a text editor.

---

## Sample Data

### 1. `server.log`
```bash
cat > server.log <<'EOF'
2026-12-01 INFO Login successful for user1
2026-12-01 ERROR Disk space low on serverA
2026-12-02 INFO Backup completed
2026-12-02 WARNING High memory usage
2026-12-03 ERROR Application failed to start
EOF
```

### 2. `marks.csv`
```bash
cat > marks.csv <<'EOF'
Roll,Name,Department,Marks
1,Asha,IT,82
2,Rohan,HR,68
3,Meera,IT,91
4,Arjun,Sales,74
5,Neha,IT,56
EOF
```

---

## Procedure
1. Create the sample log file (`server.log`) and CSV file (`marks.csv`).
2. Use `sed` to display selected lines (`ERROR`) and remove unwanted lines (`WARNING`) from the displayed output.
3. Use `sed` substitution to replace `INFO` with `INFORMATION` in the output.
4. Use `awk` to print selected fields using a comma (`,`) delimiter.
5. Use `awk` pattern matching to display only `IT` department records.
6. Calculate the average from the marks field and count `ERROR` entries using `awk`.
7. Generate a report file (`it_report.txt`) using output redirection and inspect its contents.
8. Compare the result with the original files to confirm that the source data was not unintentionally modified.

---

## Commands Executed

```bash
# Display only ERROR lines
sed -n '/ERROR/p' server.log

# Replace INFO with INFORMATION in displayed output
sed 's/INFO/INFORMATION/g' server.log

# Display all lines except WARNING lines
sed '/WARNING/d' server.log

# Print name and marks from CSV (skip header)
awk -F',' 'NR>1 {print $2, $4}' marks.csv

# Display IT department records
awk -F',' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv

# Calculate average marks
awk -F',' 'NR>1 {sum+=$4; count++} END { if (count > 0) print "Average marks:", sum/count }' marks.csv

# Count ERROR entries
awk '/ERROR/ {count++} END {print "Error count:", count}' server.log

# Save a simple report and view it
{
  echo "IT Department Marks Report"
  awk -F',' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv
} > it_report.txt

cat it_report.txt
```

---

## Command-Wise Observation

| Sr. No. | Command | Description | Observation / Output |
| :---: | :--- | :--- | :--- |
| 1 | `sed -n '/ERROR/p' server.log` | Suppresses default printing (`-n`) and prints only lines matching `ERROR`. | Displays the 2 `ERROR` lines from `server.log`. |
| 2 | `sed 's/INFO/INFORMATION/g' server.log` | Substitutes all occurrences (`g`) of `INFO` with `INFORMATION` in stdout. | Displays all 5 lines with `INFO` replaced by `INFORMATION`; original file remains unchanged. |
| 3 | `sed '/WARNING/d' server.log` | Deletes (`d`) lines containing `WARNING` from the displayed output. | Displays 4 lines, omitting the `WARNING High memory usage` line. |
| 4 | `awk -F',' 'NR>1 {print $2, $4}' marks.csv` | Sets `,` as field separator, skips header (`NR>1`), and prints Name (`$2`) and Marks (`$4`). | Displays all 5 student names alongside their marks. |
| 5 | `awk -F',' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv` | Filters records after the header where Department (`$3`) equals `"IT"`. | Displays only IT students: `Asha 82`, `Meera 91`, and `Neha 56`. |
| 6 | `awk -F',' 'NR>1 {sum+=$4; count++} END { if (count > 0) print "Average marks:", sum/count }' marks.csv` | Sums the 4th column, counts records, and prints the average in the `END` block. | Outputs `Average marks: 74.2`. |
| 7 | `awk '/ERROR/ {count++} END {print "Error count:", count}' server.log` | Increments a counter for every line matching `ERROR` and prints the total. | Outputs `Error count: 2`. |
| 8 | `{ echo "IT Department Marks Report"; awk -F',' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv; } > it_report.txt` | Groups a title and filtered `awk` output and redirects (`>`) them into `it_report.txt`. | Creates `it_report.txt` without printing to the terminal. |
| 9 | `cat it_report.txt` | Displays the contents of the generated report file. | Prints the report title followed by `Asha 82`, `Meera 91`, and `Neha 56`. |

---

## Output Screenshots
<img width="1477" height="953" alt="Screenshot 2026-12-25 232604" src="https://github.com/user-attachments/assets/43a2ec00-6ec0-43cc-af9e-e6ce67085aa0" />
<img width="1226" height="191" alt="Screenshot 2026-12-25 232623" src="https://github.com/user-attachments/assets/019c0459-52e2-4d7d-8633-a6e04d59c55b" />


## Conclusion
Successfully performed stream editing, pattern filtering, text substitution, field-based extraction, arithmetic summarization, and automated report generation using `sed` and `awk` without altering the original source files.

---

## Post-Lab Questions

**1. What is the difference between `sed` and `awk`?**  
`sed` (Stream Editor) is primarily designed for line-by-line text transformations such as search-and-replace, insertion, and deletion. `awk` is a full pattern-scanning and data-processing language built for structured, column/field-based data, supporting variables, conditionals, loops, and arithmetic calculations.

**2. What does `-F','` specify in `awk`?**  
The `-F','` option sets the input field separator (`FS`) to a comma (`,`), allowing `awk` to split each line of a CSV file into individual columns (`$1`, `$2`, `$3`, etc.) instead of using whitespace by default.

**3. What is the purpose of `NR` in `awk`?**  
`NR` (Number of Records) is a built-in variable that keeps track of the current line/record number being processed. Using `NR>1` is a common way to skip the first (header) row of a CSV file.

**4. How does `sed -n` differ from `sed` without `-n`?**  
By default, `sed` automatically prints every line of the input file after applying commands. Adding `-n` suppresses automatic printing so that only lines explicitly selected (such as with the `p` command) are displayed.

**5. Write an `awk` expression to display records where marks are greater than 75.**  
```bash
awk -F',' 'NR>1 && $4 > 75 {print $0}' marks.csv
```
