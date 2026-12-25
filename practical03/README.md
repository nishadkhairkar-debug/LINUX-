# Practical 3: Process Text Files Using `grep`, `cut`, `sort`, `uniq`, `wc`, Pipes and Redirection

**Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)  
**Module:** Module II – Text Processing & Data Manipulation Mastery  
**Mapped CO(s):** CO2  
**Difficulty:** Basic  

---

## Aim
To filter, extract, sort, count, and analyse text data using Linux text-processing utilities, pipes, and input/output redirection.

---

## Prerequisites & Tools Required
* **Prerequisites:** Basic file handling and familiarity with the Linux terminal.
* **Software / Tools:** Ubuntu Linux, Bash, and a text editor.

---

## Sample Data (`employees.txt`)

```bash
cat > employees.txt <<'EOF'
E101, Asha, IT, 45000
E102, Rohan, HR, 38000
E103, Meera, IT, 52000
E104, Arjun, Sales, 41000
E105, Neha, IT, 48000
E106, Kabir, HR, 39000
E107, Meera, IT, 52000
EOF
```

---

## Procedure
1. Navigate to `~/NSECIT401P`, create the `Practical03` directory, and create the sample `employees.txt` file.
2. Use `grep` to display records containing the `IT` department.
3. Use `cut` to extract selected comma-separated fields.
4. Use `sort` to arrange records alphabetically by employee name.
5. Use `uniq` (after `sort`) to list unique departments and count their frequencies.
6. Use `wc` to count lines, words, and bytes/characters in `employees.txt`.
7. Combine `grep` and `cut` using a pipe (`|`) and save the result to `it_employees.txt` using output redirection (`>`).
8. Inspect `it_employees.txt` and compare it with the individual command outputs.

---

## Commands Executed

```bash
cd ~/NSECIT401P
mkdir -p Practical03
cd Practical03

cat > employees.txt <<'EOF'
E101, Asha, IT, 45000
E102, Rohan, HR, 38000
E103, Meera, IT, 52000
E104, Arjun, Sales, 41000
E105, Neha, IT, 48000
E106, Kabir, HR, 39000
E107, Meera, IT, 52000
EOF

grep ', IT,' employees.txt
cut -d',' -f2 employees.txt
cut -d',' -f2,3 employees.txt
sort -t',' -k2 employees.txt
cut -d',' -f3 employees.txt | sort | uniq
cut -d',' -f3 employees.txt | sort | uniq -c
wc -l employees.txt
wc -w employees.txt
wc -c employees.txt
grep ', IT,' employees.txt | cut -d',' -f2 > it_employees.txt
cat it_employees.txt
```

---

## Command-Wise Observation

| Sr. No. | Command | Description | Observation / Output |
| :---: | :--- | :--- | :--- |
| 1 | `grep ', IT,' employees.txt` | Filters lines matching the pattern `, IT,`. | Displays the 4 records belonging to the IT department (Asha, Meera, Neha, Meera). |
| 2 | `cut -d',' -f2 employees.txt` | Uses `,` as delimiter (`-d`) and extracts the 2nd field (`-f2`). | Prints only the employee names from all 7 records. |
| 3 | `cut -d',' -f2,3 employees.txt` | Extracts the 2nd and 3rd comma-separated fields. | Prints each employee's name along with their department. |
| 4 | `sort -t',' -k2 employees.txt` | Sorts records using `,` as separator (`-t`) based on the 2nd column (`-k2`). | Displays all 7 records sorted alphabetically by employee name (Arjun to Rohan). |
| 5 | `cut -d',' -f3 employees.txt \| sort \| uniq` | Extracts departments, sorts them, and removes adjacent duplicates. | Displays the 3 unique departments: `HR`, `IT`, and `Sales`. |
| 6 | `cut -d',' -f3 employees.txt \| sort \| uniq -c` | Counts the frequency of each unique department. | Outputs `2 HR`, `4 IT`, and `1 Sales`. |
| 7 | `wc -l employees.txt` | Counts the total number of lines. | Outputs `7 employees.txt`. |
| 8 | `wc -w employees.txt` | Counts the total number of words. | Outputs `28 employees.txt`. |
| 9 | `wc -c employees.txt` | Counts the total number of bytes/characters. | Displays the exact byte size of `employees.txt`. |
| 10 | `grep ', IT,' employees.txt \| cut -d',' -f2 > it_employees.txt` | Pipes IT records into `cut` to extract names and redirects output to a file. | Creates `it_employees.txt` silently without terminal output. |
| 11 | `cat it_employees.txt` | Displays the contents of `it_employees.txt`. | Prints `Asha`, `Meera`, `Neha`, and `Meera`. |

---

## Output Screenshots

<img width="1917" height="967" alt="Screenshot 2026-12-23 115800" src="https://github.com/user-attachments/assets/641a2838-4508-4c4b-9394-64d3efba69c5" />
<img width="1917" height="465" alt="Screenshot 2026-12-23 115816" src="https://github.com/user-attachments/assets/7712bbfd-796c-4e70-81d1-9cc1821714a1" />


## Conclusion
Successfully filtered, extracted, sorted, deduplicated, and counted structured text data using `grep`, `cut`, `sort`, `uniq`, and `wc`, and combined them into automated workflows using pipes (`|`) and output redirection (`>`).

---

## Post-Lab Questions

**1. What is the purpose of a pipe (`|`)?**  
A pipe (`|`) connects the standard output (`stdout`) of one command directly to the standard input (`stdin`) of the next command, allowing multiple utilities to be chained together without creating intermediate files.

**2. Differentiate between `>` and `>>` redirection.**  
`>` redirects output to a file and **overwrites** its existing contents (or creates a new file if it does not exist). `>>` redirects output and **appends** it to the end of the file without erasing existing data.

**3. Why is `sort` commonly used before `uniq`?**  
`uniq` only detects and removes **adjacent** duplicate lines. Sorting the data first groups identical lines next to each other so `uniq` can accurately filter or count all duplicates across the entire input.

**4. What is the purpose of the `-d` option in `cut`?**  
The `-d` option specifies a custom field delimiter (such as `,` for CSV files) instead of `cut`'s default tab character.

**5. How can `grep` be used for case-insensitive searching?**  
Use the `-i` option with `grep` (for example, `grep -i 'it' employees.txt`) to match patterns regardless of uppercase or lowercase letters.
