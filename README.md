# The Open Source Audit: Python

**Student Name:** Aryankumar Rohit
**Registration Number:** [24BAI10833]
**Chosen Software:** Python

## Project Overview
This repository contains five shell scripts developed for the Open Source Software Capstone Project. These scripts demonstrate practical Linux command-line skills, system auditing, and an understanding of open-source philosophies, specifically tailored around the Python programming language.

## Dependencies
To run these scripts successfully, the following FOSS tools and dependencies must be present on the Linux system:
* **Operating System:** A Debian/Ubuntu-based Linux distribution (due to the use of `dpkg` in Script 2).
* **Core Utilities:** Standard GNU coreutils (`bash`, `grep`, `awk`, `du`, `uname`, `whoami`, etc.).
* **Python:** `python3` should be installed (can be installed via `sudo apt install python3`).

---

## Script Descriptions

### Script 1: System Identity Report (`script1.sh`)
**Description:** Introduces the Linux system environment. It extracts and displays the current OS distribution, kernel version, logged-in user, system uptime, current date, and the primary open-source license governing the OS. 

### Script 2: FOSS Package Inspector (`script2.sh`)
**Description:** Acts as a package verification tool. It uses `dpkg` to check if a specific open-source software package (defaults to `python3`) is installed on the system. If found, it fetches the version and description, followed by a short philosophical statement about the software's impact using a `case` statement.

### Script 3: Disk and Permission Auditor (`script3.sh`)
**Description:** A system administration script that loops through critical Linux directories (like `/etc`, `/var/log`, `/usr/bin`) and Python's specific library directory (`/usr/lib/python3`). It reports whether the directory exists, its core permissions, owner/group details, and its total disk size.

### Script 4: Log File Analyzer (`script4.sh`)
**Description:** A diagnostic tool that parses a system log file line-by-line. By default, it reads `/var/log/syslog` and counts the occurrences of the keyword "error" (case-insensitive). It then outputs the total count and displays the last 5 matching lines for immediate context.

### Script 5: Open Source Manifesto Generator (`script5.sh`)
**Description:** An interactive script that prompts the user with three questions regarding their views on digital freedom and open-source tools. It uses standard input to capture their answers, concatenates them into a formatted paragraph, and saves the final personalized manifesto to a `.txt` file in the current directory.

---

## Step-by-Step Instructions to Run the Scripts

Follow these steps in your Linux terminal to execute the scripts:

**Step 1: Clone or Download the Repository**
Ensure all five `.sh` files are located in the same directory on your Linux machine. Open your terminal and navigate to that directory.

**Step 2: Grant Execution Permissions**
Before Linux will allow a script to run, you must give it execution rights. Run this command to make all scripts executable at once:
```bash
chmod +x *.sh