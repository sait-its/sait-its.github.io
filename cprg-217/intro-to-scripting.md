## Introduction to Scripting

---

### Topics

- What scripting is and why it is essential for **IT automation**
- The "Big Three" scripting languages: **Bash, PowerShell, and Python**
- Version control fundamentals with **Git**
- Quick review of **core Python constructs**

---

### What is a Scripting Language?

- A **scripting language** is a programming language typically executed by an **interpreter** at runtime rather than compiled into a standalone machine-code binary beforehand.
- Scripts are written to **automate repetitive tasks**, **control software and operating systems**, and **glue together** different system components.
- In IT operations, scripts turn multi-step manual procedures into repeatable, single-command workflows.

---

### Key Characteristics of Scripting Languages

- **Interpreted, not manually compiled:** Run source files directly for fast iteration.
- **High-level and expressive:** Accomplish complex tasks in fewer lines of code.
- **Automation-focused:** Built for file operations, system administration, and log/data processing.
- **System integration ("glue"):** Connects OS utilities, APIs, config files, and other programs together.
- **Rapid prototyping:** Quick to write, test, and adapt when operational needs change.

---

### Scripting vs. Compiled Languages

- **Compiled languages** (C, C++, Go, Rust) translate source code into native machine code before execution, offering maximum speed with an extra build step.
- **Scripting languages** (Bash, PowerShell, Python) run via an interpreter, enabling faster development and making them ideal for IT automation.
- **The line is blurring:** Modern languages like **Python** automatically compile source code to bytecode behind the scenes and power both quick scripts and full-scale applications.

---

### Why Scripting Matters for IT Automation

- **Eliminates repetitive manual work:** Stop clicking through the same GUI dialogs 50 times.
- **Consistency & fewer human errors:** A tested script runs the exact same steps every single time.
- **Speed & scalability:** Onboarding 20 users or auditing 50 servers takes seconds instead of hours.
- **Documentation & auditability:** A script *is* living documentation of how a task is performed, and logs prove what happened.
- **Unattended operations:** Scripts can run automatically overnight via `cron` or Task Scheduler.

---

### Real-World IT Automation Tasks

- **User & Account Provisioning:** Creating dozens of Active Directory accounts from an HR CSV file.
- **System Inventory & Monitoring:** Gathering CPU, RAM, disk, and service status across Linux and Windows servers.
- **Backup & Recovery:** Archiving critical project folders on a schedule and restoring cleanly after incidents.
- **Configuration Auditing:** Comparing live server settings against an approved baseline to catch **configuration drift**.
- **Log & File Processing:** Scanning folders for duplicates, sanitizing logs, and alerting on failures.

---

### The "Big Three" in IT Scripting

- Modern IT infrastructure is hybrid, and administrators routinely manage **both Linux and Windows** environments.
- No single language is best at everything, so IT professionals rely on three complementary tools:
  1. **Bash:** Native Linux/Unix shell automation
  2. **PowerShell:** Object-based Windows & enterprise administration
  3. **Python:** Cross-platform logic, data processing, and API/DevOps automation

---

### Bash Scripting (Linux & macOS)

- **Bash** (*Bourne Again SHell*) is the default command-line shell on Ubuntu and most Linux servers.
- **Why IT uses Bash:**
  - Built into virtually every Linux server, container, and cloud VM, with nothing extra to install.
  - Excels at chaining built-in Linux tools (`grep`, `cut`, `awk`, `tar`, `systemctl`) with **pipes (`|`)** and **redirection (`>`, `>>`)**.
  - Ideal for lightweight server tasks, file management, backups, and `cron` jobs.

---

### Your First Bash Script

- Create a `hello.sh` file in Linux. Notice the **shebang (`#!/usr/bin/env bash`)** telling Linux which interpreter should run the script.
  ```
  #!/usr/bin/env bash
  # hello.sh - Simple Linux system greeting
  
  echo "Hello from Bash!"
  echo "Host: $(hostname)"
  echo "Date: $(date)"
  ```

- Run in a Linux terminal:
  ```
  chmod +x hello.sh
  ./hello.sh
  ```

---

### PowerShell (Windows & Cross-Platform)

- **PowerShell** is Microsoft's command-line shell and scripting language built on **.NET**.
- **Why IT uses PowerShell:**
  - Passes **structured objects** (with named properties and methods) through the pipeline, avoiding brittle text parsing.
  - Consistent **`Verb-Noun`** syntax (`Get-Service`, `New-ADUser`, `Export-Csv`).
  - Deep integration with Windows, CIM/WMI, Active Directory, WinRM remoting, and Azure/M365.
  - **Windows PowerShell 5.1** is built into Windows; **PowerShell 7+** is cross-platform.

---

### Your First PowerShell Script

- Create a `hello.ps1` in Windows. Notice PowerShell requires **`.\`** to run a script in the current folder as a safety precaution.
  ```
  # hello.ps1 - Simple Windows system greeting
  
  Write-Output "Hello from PowerShell!"
  Write-Output "Computer: $env:COMPUTERNAME"
  Write-Output "Date:     $(Get-Date)"
  ```

- Run in a PowerShell terminal:
  ```
  .\hello.ps1
  ```

---

### Python (Cross-Platform Automation)

- **Python** is a high-level, readable, general-purpose language created by Guido van Rossum (1991).
- **Why IT uses Python:**
  - **Cross-platform:** Runs cleanly on Linux, Windows, and macOS with minimal changes.
  - **"Batteries included" Standard Library:** Built-in modules for files (`pathlib`), CSV/JSON, hashing (`hashlib`), logging, and CLI tools (`argparse`).
  - **Massive Ecosystem (PyPI):** Powers DevOps (Ansible), web APIs (FastAPI, Requests), and AI/ML (PyTorch, Pandas).

---

### Your First Python Script

- Create a `hello.py` in Windows, Linux or macOS.
  ```
  # hello.py - Simple cross-platform system greeting
  import platform
  from datetime import datetime
  
  print("Hello from Python!")
  print(f"OS:   {platform.system()} {platform.release()}")
  print(f"Date: {datetime.now():%Y-%m-%d %H:%M:%S}")
  ```

- Run in a terminal:
  ```
  # Windows
  python hello.py
  # Linux / macOS
  python3 hello.py
  ```

Read: [How to Run Your Python Scripts and Code](https://realpython.com/run-python-scripts/)

---

### Choosing the Right Tool

<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>Bash</th>
      <th>PowerShell</th>
      <th>Python</th>
    </tr>
  </thead>
  <tbody style="font-size: 0.75em;">
    <tr>
      <td>Primary OS</td>
      <td>Linux / macOS</td>
      <td>Windows (+ cross-platform PS 7)</td>
      <td>Cross-platform</td>
    </tr>
    <tr>
      <td>Data Model</td>
      <td>Plain text streams</td>
      <td>Live .NET objects</td>
      <td>Rich data structures</td>
    </tr>
    <tr>
      <td>Best For</td>
      <td>Quick Linux ops, pipes, tar, cron</td>
      <td>Windows/AD admin, CIM, WinRM, M365</td>
      <td>Complex logic, JSON/APIs, cross-platform tools</td>
    </tr>
    <tr>
      <td>Trade-off</td>
      <td>Tricky for complex data/JSON</td>
      <td>Verbose outside Windows</td>
      <td>Needs Python installed</td>
    </tr>
  </tbody>
</table>

- Real workflows often combine them (for example, **Bash collects Linux state → Python analyzes**).

---

### Which Python Version Should I Use?

- **Recommended: Python 3.13 or 3.14**
  - Stable, secure, widely supported by automation libraries, with clearer error messages.
- **Avoid:**
  - **Python 2.x:** End-of-Life since January 2020 (no security updates).
  - **Alpha / pre-release builds (e.g., 3.16 alpha):** May break third-party packages.

```bash
python3 --version
```

[Status of Python versions](https://devguide.python.org/versions/)

---

### Setting Up Your Scripting Environment

- Get organized to prevents headaches all semester:
  - **Virtual Machines:** Ubuntu Linux VM + Windows VM.
  - **Editor & Terminal:** VS Code + Windows Terminal / Linux SSH terminal.
  - **Python 3 & Virtual Environments:** Keep project dependencies isolated.
  - **Git & GitHub Account:** Version control tools.
- Useful guides:
  - [How to Install Python on Your System](https://realpython.com/installing-python/)
  - [Python Virtual Environments: A Primer](https://realpython.com/python-virtual-environments-a-primer/)
  - [uv: Modern Python Package & Project Manager](https://docs.astral.sh/uv/)

---

### Why Version Control (Git) Matters

- **Scripts evolve constantly.** Without version control, you end up with `backup_v2_final_REAL_final.sh`.
- **Git** tracks every change to your scripts so you can:
  - See **what changed, when, and why** (`git log`, `git diff`).
  - **Roll back** safely when an edit breaks production automation.
  - **Experiment on branches** without breaking your working `main` script.
  - **Collaborate** cleanly with teammates via **GitHub**.

---

### Need a Python Refresher?

- If you feel rusty on Python basics, review **Harvard's CS50P (Lectures 0-4)**:
  - Lecture 0: Functions, Variables
  - Lecture 1: Conditionals
  - Lecture 2: Loops
  - Lecture 3: Exceptions
  - Lecture 4: Libraries
- Free online: [CS50's Introduction to Programming with Python](https://cs50.harvard.edu/python/)

---

### Mindset for Successful IT Scripting

- **Curiosity & problem-solving:** Break big IT tasks into small, testable steps.
- **Read error messages patiently:** Errors tell you *what* failed and *where*.
- **Safety first:** Test read-only or in a VM snapshot before modifying real servers or files.
- **Clear communication & documentation:** Write readable scripts your future self and teammates can understand.
- **Accountability (including with AI):** AI tools can explain syntax and help troubleshoot, but *you* must test and understand every line you run.

---

### Key Takeaways

- **Scripting powers IT automation** by making repetitive operational tasks fast, consistent, scalable, and auditable.
- Learn to pick the right tool: **Bash** for Linux shells & pipelines, **PowerShell** for Windows & structured objects, and **Python** for cross-platform logic & data processing.
- **Git & GitHub** protect your scripts with version history, rollbacks, and safe collaboration.
- Solid **core Python fundamentals** (variables, conditionals, loops, lists, dictionaries).

---

### Sources:

- https://www.coursera.org/ca/articles/scripting-language
- [Scripting Languages vs Programming Languages](https://algodaily.com/lessons/scripting-vs-programming/differences-between-scripting-languages-and-programming-languages)
- [Compile Python Bytecode](https://www.b-list.org/weblog/2023/dec/06/compile-python-bytecode/)
- https://learn.microsoft.com/en-us/training/modules/intro-to-git/
- https://www.gnu.org/software/bash/manual/
- https://learn.microsoft.com/en-us/powershell/scripting/overview
- https://cs50.harvard.edu/python/
