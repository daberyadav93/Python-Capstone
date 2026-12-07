# CSE103 Lab & Coursework Compilation — Computer Fundamentals & Career Pathways

**Student:** Daber Yadav (`daberyadav93`)  
**Course:** Computer Fundamentals & Career Pathways (CSE103)  
**Institution:** K.R. Mangalam University, Gurugram

---

## Overview

This combined README compiles lab records, terminal sessions, reference notes, and profile/portfolio snapshots across Units 1–4 of the CSE103 course, covering Windows storage and file properties, algorithmic flowcharts, compilation versus interpretation, Linux shell commands and scripting, Git/GitHub workflows, REST API inspection with `curl` and `jq`, and developer portfolio setup[cite: 1, 5, 11, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38].

---

## Included Lab Files & Topics

* **Unit 1.4 (`2601060152_1.4 (1).pdf`) — Windows Storage & File Properties**
  * Folder and file property inspection (`Media`, `Documents`, `Images`, `Notes.txt`), size vs. size on disk, creation/modification/access timestamps, read-only/hidden attributes, and Windows Storage settings (`Disk (C:)`)[cite: 1, 2, 3, 4]
* **Unit 1.5 (`2601060152_1.5 (1).pdf`) — Algorithms, Flowcharts & Dry Runs**
  * Flowcharts and dry-run trace tables for finding the largest of three numbers (`A`, `B`, `C`), checking primality (`N`), and computing factorials (`N!`)[cite: 5, 6, 7, 8, 9, 10]
* **Unit 1.6 (`2601060152_1.6 (1).pdf`) — Compilation vs. Interpretation**
  * Comparative study covering compilation stages (preprocessor, compiler, assembler, linker), CPython bytecode and virtual machine execution, JIT optimization, error detection, portability, and trade-offs[cite: 11, 12]
* **Units 2.1–2.6 (`2601060152_2.1.pdf` – `2601060152_2.6.pdf`) — Linux Shell, Text Processing & Bash Scripting**
  * Navigation (`cd`, `ls`, `mkdir`, `touch`, `cp`, `rm`), file inspection and text filtering (`cat`, `head`, `tail`, `wc`, `grep`, `sort`, `uniq`, `cut`, `sed`, `awk`), process/system monitoring (`ps aux`, `top`, `kill`), file permissions (`chmod`, `chown`), and Bash scripts (`script1_hello.sh` through `script6_sysreport.sh`, `buggy_script.sh` / `fixed_script.sh`, and `defensive_script.sh`)[cite: 13, 14, 15, 16, 17, 18, 19]
* **Units 3.1 & 3.3–3.6 (`2601060152_3.1.pdf`, `2601060152_3.3.pdf` – `2601060152_3.6.pdf`) — Git, GitHub & API Interaction**
  * Git configuration (`user.name`, `user.email`, `init.defaultBranch`), repository initialisation (`cse103-lab-LAB3` / `my_first_repo`), `.gitignore`, `README.md`, `MARKDOWN_GUIDE.md`, and `CHANGELOG.md` authoring, branch creation (`feature-branch`), merge conflict resolution in `main.py`, `git stash` / `git restore`, and `curl` + `jq` queries against JSONPlaceholder and GitHub APIs[cite: 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36]
* **Units 4.1–4.2 (`2601060152_4.1.pdf`, `2601060152_4.2.pdf`) — Developer Profiles & Portfolio Setup**
  * LinkedIn and GitHub profile snapshots alongside WSL terminal commands for managing `Developer-portfolio` and `my_resume_v1.pdf`[cite: 37, 38]

---

## Repository & Project Artifacts Referenced

* `cse103-lab-LAB3` / `my_first_repo`: `README.md`, `MARKDOWN_GUIDE.md`, `CHANGELOG.md`, `.gitignore`, `main.py`, `users.json`[cite: 20, 21, 22, 23, 24, 25, 26, 27, 28, 31, 32, 33, 34, 35, 36]
* `cse103_lab/LAB2`: `students.txt`, `perm_test.sh`, `script1_hello.sh`–`script6_sysreport.sh`, `buggy_script.sh`, `fixed_script.sh`, `defensive_script.sh`[cite: 13, 14, 15, 16, 17, 18, 19]
* Portfolio & Resume: `Developer-portfolio` repository and `my_resume_v1.pdf`[cite: 37, 38]

---

## Key Takeaways & Notes from the Logs

* **Paths & Working Directories:** Several LAB2 and Unit 4 commands were run from `/` or `/mnt/c/...` while expecting directories or files under `/home/Daber/...` (`~/cse103_lab/LAB2`, `~/Downloads/my_resume_v1.pdf`, `~/Developer-portfolio`), resulting in `No such file or directory` or `Permission denied` errors[cite: 13, 14, 15, 16, 17, 18, 19, 38].
* **Git Authentication & Filenames:** GitHub HTTPS pushes require a personal access token rather than a password, and `CHANGELOG.md` was initially committed with a typo (`CHANGELOG.nd`) before later updates[cite: 22, 23].
* **API & CLI Tools:** `curl` and `jq` were installed via `apt` on Ubuntu/WSL to fetch JSON endpoints, inspect HTTP status codes (such as `401` and `404`), and filter or count fields[cite: 27, 28, 29, 30, 33, 34, 35, 36].
