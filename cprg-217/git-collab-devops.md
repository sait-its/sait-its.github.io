## Scripting

### Git Collaboration and DevOps

---

### Topics

- Team collaboration workflows: **branches, pull requests, and code review**
- Understanding the **Software Development Lifecycle (SDLC)**
- Core **DevOps** principles and **CI/CD** pipelines
- **Basic automation testing** and linting for IT scripts
- Hands-on GitHub in [Introduction to GitHub](https://learn.microsoft.com/en-us/training/modules/introduction-to-github/)

---

### From Solo Scripting to Team Collaboration

- When one person maintains a script, saving files locally feels simple.
- When **two or more IT staff** maintain the same scripts, ad-hoc sharing breaks down quickly:
  - Overwritten edits on shared network folders
  - Confusing copies like `backup_final_v3_NEW.sh`
  - No record of who changed what or why
- Modern teams combine **Git** with a shared collaboration platform (such as GitHub or GitLab) and a structured workflow.

---

### The Branching Flow

- A lightweight, widely used team workflow keeps `main` always stable and deployable:
  1. Create a **branch** from `main` for one task or fix.
  2. Make small, focused **commits** on that branch.
  3. Open a **Pull Request (PR)** to propose merging your changes.
  4. **Review and test** the changes automatically and with teammates.
  5. **Merge** into `main` and delete the finished branch.

---

### The Branching Flow

![git-branching](./git-collab-devops.assets/git-branching.png)

Credit: [Working with Branches](https://www.smartprogramming.in/tutorials/git-and-github/git-branch)

---

### Why Use Branches?

- **Protect `main`:** Production scripts on `main` stay working while new work is in progress.
- **Safe experimentation:** Try refactoring a script or adding a feature without breaking teammates' work.
- **Parallel development:** One person can fix a bug on `fix/csv-trim` while another adds a feature on `feature/json-config`.
- **Easy rollback:** If an idea does not pan out, simply discard the branch.

---

### Branch Naming & Commit Hygiene

- Use short, descriptive **branch names** that describe the work:
  - `feature/add-disk-check`
  - `fix/handle-empty-notes`
  - `docs/update-readme`
- Write meaningful **commit messages** explaining *what* changed and *why*:
  - Bad: `"fixed stuff"`, `"update"`, `"asdf"`
  - Good: `"Trim trailing whitespace from CSV first names before AD lookup"`
- Make **small, logical commits** rather than one giant commit at the end of a project.

---

### Everyday Git Branch Commands

```bash
# Check current branch and file status
git status
git branch

# Create and switch to a new feature branch
git switch -c feature/add-logging

# Stage and commit changes on the feature branch
git add report_runner.py
git commit -m "Add structured INFO and ERROR logging"

# Switch back to main and merge locally (when working solo)
git switch main
git merge feature/add-logging
```

---

### Keeping Repo Clean with `.gitignore`

- Version control should track **source code, templates, and documentation**, not generated junk or secrets.
- Add a **`.gitignore`** file to automatically ignore unwanted files:

```gitignore
# Generated reports and logs
reports/
logs/
*.log

# Python cache and virtual environments
__pycache__/
.venv/

# Local secrets (NEVER commit!)
.env
```

---

### Understanding Merge Conflicts

- Git automatically merges most changes when teammates edit different files or different lines.
- A **merge conflict** happens when two branches edit the **exact same lines** of a file.
- Git pauses the merge and marks both versions inside the file so a human chooses the correct result:

```text
<<<<<<< HEAD
MIN_FREE_GB = 10
=======
MIN_FREE_GB = 20
>>>>>>> feature/raise-disk-threshold
```

- Resolve the markers cleanly, test the script, then `git add` and `git commit` to finish the merge.

---

### Merge Conflicts

![git-merge-conflict](./git-collab-devops.assets/git-merge-conflict.webp)

---

### What is a Pull Request (PR)?

- A **Pull Request** (called a *Merge Request* in GitLab) is a formal proposal to merge commits from one branch into another (typically `main`).
- Instead of silently pushing changes straight to `main`, a Pull Request creates a dedicated checkpoint for:
  - Viewing line-by-line **diffs** (what was added or removed)
  - Discussing design decisions and suggesting edits
  - Running **automated checks** (linters and tests) before merging
  - Keeping a permanent audit history of why changes were approved

---

### Anatomy of a Good Pull Request

- **Focused scope:** Solves one clear task or bug (easier and faster to review than a 500-line mega-PR).
- **Clear title:** Summarizes the change in one line (e.g., `Add preflight path validation to gatekeeper`).
- **Helpful description:** Briefly explains:
  1. *What* changed and *why*
  2. *How* you tested it (e.g., `python test_rescue.py passed 5/5`)
  3. Any notes on edge cases or AI-assisted refactoring

---

### What is Code Review?

- **Code review** is the practice of having another developer or administrator inspect your Pull Request before it merges into `main`.
- Why IT teams rely on code review:
  - Catches bugs, missed edge cases, and unsafe commands (like missing quotes or accidental overwrites) early.
  - Spots security mistakes (hardcoded tokens, `chmod 777`, bare `except: pass`).
  - Shares knowledge across the team so no script is understood by only one person.

---

### Code Review Best Practices

- **Critique the code, never the person:** Focus on clarity, safety, and correctness ("Could we quote `$path` here in case of spaces?").
- **Review your own diff first:** Catch typos, leftover debug `print()` lines, and stray files before asking others to review.
- **Review AI-generated code extra carefully:** AI tools can look convincing while subtly swallowing errors, hardcoding paths, or ignoring exit codes.

---

### Quick Code Review Checklist for Scripts

- Before approving or merging any script, check:
  - **Secrets:** Any hardcoded passwords, API keys, or tokens?
  - **Error handling:** Are failures caught specifically (no bare `except: pass`) with honest exit codes
  - **Input safety:** Are paths quoted, validated, and protected against accidental overwrites
  - **Readability:** Are variable/function names clear, with concise comments where needed?
  - **Tests & docs:** Did automated tests pass, and is `README.md` still accurate?

---

### Software Development Lifecycle

- The **Software Development Lifecycle (SDLC)** is a structured sequence of stages used to plan, build, verify, release, and maintain reliable software and automation tools.
- Even small IT automation scripts benefit from following the SDLC instead of jumping straight into editing production servers!

---

### The 6 Phases of the SDLC

1. **Analysis:** Define the operational problem, scope, and success criteria.
2. **Design:** Choose languages, folder structure, configuration format, and function contracts.
3. **Development:** Write clean, modular, version-controlled code.
4. **Testing:** Verify happy paths, bad inputs, error handling, and exit codes.
5. **Deployment:** Roll out the verified script (e.g., to a server, `cron`, or Task Scheduler).
6. **Maintenance:** Review logs, fix bugs, and adapt as requirements change.

---

### The 6 Phases of the SDLC

![6-phases-sdlc](./git-collab-devops.assets/6-phases-sdlc.webp)

Credit: [A Deep Dive into SDLC](https://medium.productcoalition.com/a-comprehensive-guide-to-the-software-development-life-cycle-sdlc-15b7892e1d44)

---

### How SDLC Applies to Our Scripts

<table>
  <thead>
    <tr>
      <th>SDLC Stage</th>
      <th>Real Example</th>
    </tr>
  </thead>
  <tbody style="font-size: 0.8em;">
    <tr>
      <td>Analysis</td>
      <td>Define required system metrics and safe non-overwrite rules</td>
    </tr>
    <tr>
      <td>Design</td>
      <td>Decide on config.json fields, exit codes (0/1/2), and script contracts</td>
    </tr>
    <tr>
      <td>Development</td>
      <td>Write Get-SystemSnapshot.ps1 or report_runner.py in Git</td>
    </tr>
    <tr>
      <td>Testing</td>
      <td>Run test_rescue.py or a test matrix of valid and broken inputs</td>
    </tr>
    <tr>
      <td>Deployment</td>
      <td>Schedule daily-report.sh via cron with absolute paths</td>
    </tr>
    <tr>
      <td>Maintenance</td>
      <td>Inspect logs/cron.log, diagnose broken paths, update on a branch</td>
    </tr>
  </tbody>
</table>

---

### Waterfall vs. Agile

- **Waterfall:** Linear, sequential phases (finish all planning before any coding; test only at the very end). Slow feedback if requirements change.
- **Agile:** Short, iterative cycles (sprints) delivering small, tested improvements frequently with continuous feedback.
- Modern scripting and DevOps teams overwhelmingly favor **iterative, Agile-style delivery**: small changes, tested early, merged often.

---

### What is DevOps?

- **DevOps** (*Development + Operations*) is a culture, set of practices, and toolchain that breaks down the wall between people who **write code/scripts** and people who **operate servers**.
- Instead of handing untested scripts "over the wall" to operations, teams share responsibility for **building, testing, deploying, and monitoring** reliably.

---

### The DevOps Lifecycle

![devops-infinity-loop](./git-collab-devops.assets/devops-infinity-loop.webp)

Credit: [The DevOps Lifecycle and DevOps Pipeline](https://www.manageengine.com/products/service-desk/itsm/devops-lifecycle-and-pipeline.html)

---

### DevOps Principles for Automation

- **Automate repetitive work:** Manual deployments and manual checks do not scale.
- **Version control everything:** Store scripts, configuration templates, and documentation in Git.
- **Small, frequent changes:** Smaller edits are far easier to test, review, and roll back than massive quarterly rewrites.
- **Fast feedback loops:** Catch broken syntax or failing tests in seconds, not at 3:00 AM in production.
- **Safety & observability:** Build in validation, structured logs, and honest exit codes.

---

### What is CI/CD?

- **CI/CD** automates the repetitive steps between writing a script and delivering it safely to users or servers:
  - **CI (Continuous Integration):** Automatically checking and testing every code change as soon as it is pushed or opened in a Pull Request.
  - **CD (Continuous Delivery / Continuous Deployment):** Automatically packaging and preparing (or releasing) verified changes for production.

---

### Basic Automation Testing in CI/CD

- **CI/CD is only as trustworthy as its automated tests.**
- Without automated checks, a pipeline can tell you the file exists, but not whether it still works!
- Good automated checks verify:
  - **Syntax & static rules** (no broken Bash/Python syntax)
  - **Core logic** (calculations, parsing, validation rules)
  - **End-to-end CLI behavior** (accurate output files, redacted logs, expected exit codes)

---

### Testing Pyramid

1. **Unit Tests:** Verify each unit of code functions correctly in isolation.
2. **Integration Tests:** Verify the correct functioning between our systems and third-party systems.
3. **End-to-End Tests:** Verify the functioning and performance of a flow in the application from start to finish, simulating real-use scenarios.

---

### Testing Pyramid

![testing-pyramid](./git-collab-devops.assets/testing-pyramid.webp)

Credit: [Testing Pyramid a Simple Way to Ensure Code Quality](https://samurai-developer.com/testing-pyramid/)

---

### Linting & Syntax Checking Tools

- **Bash:**
  ```bash
  bash -n backup-tool.sh          # Built-in syntax check
  shellcheck backup-tool.sh       # Catches unquoted vars & common Bash pitfalls
  ```
- **Python:**
  ```bash
  python3 -m py_compile report_runner.py   # Built-in syntax check
  ruff check report_runner.py              # Fast modern linter
  ```
- **PowerShell:**
  ```powershell
  Invoke-ScriptAnalyzer -Path .\Get-SystemSnapshot.ps1
  ```

---

### Modern Scripting Workflow

1. **Plan & Design (SDLC):** Define requirements, config structure, and exit codes.
2. **Branch:** Create a dedicated feature branch from `main`.
3. **Code & Lint:** Write clean scripts and check with `bash -n`, `ShellCheck`, or `ruff`.
4. **Test & Commit:** Run automated tests, then make clear, small commits.
5. **Pull Request & CI:** Open a PR; automated tests run and teammates review the diff.
6. **Merge & Deliver:** Merge approved code into `main` ready for safe deployment.

---

### Key Takeaways

- **Branches** keep `main` stable while letting individuals and teams build and test changes safely.
- **Pull Requests and code reviews** catch bugs, security leaks, and AI mistakes before code reaches production.
- The **SDLC** and **DevOps** bring structure, automation, and shared reliability to everyday IT scripting.
- **CI (Continuous Integration)** automatically lints and tests every change; **CD** keeps verified changes ready for safe release.
- Combining **linters** (`bash -n`, ShellCheck, Ruff) with **automated tests** (`unittest`, CLI test scripts) turns scripts into trustworthy team tools.

---

### Sources:

- https://learn.microsoft.com/en-us/training/modules/introduction-to-github/
- [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [Continuous integration vs. delivery vs. deployment](https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment)
- https://www.shellcheck.net/
- [PSScriptAnalyzer module](https://learn.microsoft.com/en-us/powershell/utility-modules/psscriptanalyzer/overview)