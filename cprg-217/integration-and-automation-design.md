## Scripting

### Integration and Automation Design

---

### Topics

- Designing modular **script architecture** and orchestrator workflows
- Building **reusable functions** with clear input/output contracts
- Externalizing settings with **configuration files (`config.json`)**
- Writing clear project **documentation (`README.md`)**
- Using **AI coding agents** responsibly for refactoring, troubleshooting, and code review

---

### Why Disconnected Scripts Break Down

- Small one-off scripts work fine at first, but quickly become hard to maintain when piled together:
  - Administrators must remember which scripts to run and in what order.
  - Hardcoded values (`C:`, `10 GB`, `"Spooler"`, `.\report.csv`) are scattered across multiple files.
  - Scripts duplicate the exact same system queries (like querying `Win32_LogicalDisk` twice).
  - Scripts dump plain text with `Write-Host`, making it impossible for another script to consume their results.

---

### Core Principles of Script Architecture

- **Single Responsibility:** Each function or script should do **one clear job** (collect data, evaluate health rules, or write a report).
- **Separation of Concerns:** Keep **configuration** (`config.json`), **logic** (functions), and **execution order** (orchestrator) separate.
- **DRY (Don't Repeat Yourself):** Collect system data once and pass the resulting object to every downstream step that needs it.

---

### The Orchestrator Pattern

- Combine separate scripts into one maintainable workflow using a thin **orchestrator** (entry-point script):
  1. Load and validate **`config.json`**.
  2. Call Stage 1 (**Collect**) to gather system data as an object.
  3. Call Stage 2 (**Evaluate**) to check that data against config thresholds.
  4. Call Stage 3 (**Report**) to save the structured result and display a summary.

---

### Workflow Architecture

![workflow-arch](./integration-and-automation-design.assets/workflow-arch.webp)

---

### Organizing a Clean Automation Repo

- A clean, predictable folder structure helps both teammates and future you navigate a project immediately:

```text
cprg217-health-workflow/
├── config.json                # All configurable thresholds & paths
├── Get-SystemData.ps1         # Function: collect workstation metrics
├── Test-HealthRules.ps1       # Function: evaluate metrics vs. config
├── Write-HealthReport.ps1     # Function: export timestamped CSV
├── Start-HealthWorkflow.ps1   # Orchestrator: runs the full workflow
├── README.md                  # Usage, architecture, config, AI note
├── .gitignore                 # Ignores generated reports/
└── reports/                   # Local output folder (ignored by Git)
```

---

### Loading Helper Scripts: Dot-Sourcing

- Running a PowerShell script normally executes it inside a **temporary child scope**: any functions defined inside disappear the instant it finishes!
- **Dot-sourcing** (a leading dot `.` followed by a space) loads a script's functions into your **current scope** so the orchestrator can call them:

```powershell
# WRONG: Runs in a child scope; Get-SystemData is NOT available afterward!
"$PSScriptRoot\Get-SystemData.ps1"

# RIGHT: Leading dot + space loads the function into the current session
. "$PSScriptRoot\Get-SystemData.ps1"
```

---

### Why `$PSScriptRoot` Matters

- Always reference sibling scripts using PowerShell's automatic **`$PSScriptRoot`** variable (the folder where the running script lives):

```powershell
# Fragile: breaks if the user runs the script from C:\ or another directory
. ".\Get-SystemData.ps1"

# Reliable: always finds helper files beside Start-HealthWorkflow.ps1
. "$PSScriptRoot\Get-SystemData.ps1"
. "$PSScriptRoot\Test-HealthRules.ps1"
. "$PSScriptRoot\Write-HealthReport.ps1"
```

---

### What is a Function Contract?

- A **function contract** is a clear, predictable agreement between the caller and the function:
  - **Inputs (`param`):** Exact parameter names, types, and default values expected.
  - **Outputs (`return` / pipeline):** Exact object type and property names returned.
  - **Side Effects:** Clearly states whether the function is read-only or writes files to disk.
- When function contracts are clear, you can refactor the inside of one function without breaking any other part of the workflow!

---

### Why `Write-Host` Breaks Integration

- **`Write-Host`** draws text straight to the terminal screen and returns **`$null`** to the pipeline!

```powershell
# BROKEN FOR INTEGRATION: $result ends up completely empty ($null)!
function Get-DiskFreeBad {
    $disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"
    Write-Host "Free GB: $([Math]::Round($disk.FreeSpace / 1GB, 2))"
}
$result = Get-DiskFreeBad
$result -eq $null    # True! Downstream functions get nothing!
```

- **Rule:** Inside reusable functions, emit structured **`[PSCustomObject]`** values (never `Write-Host` for data).

---

### Standalone Script to Function

- **Before (hardcoded standalone script):**

  ```
  $disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"
  Write-Host "C: Free (GB): $([Math]::Round($disk.FreeSpace / 1GB, 2))"
  ```
- **After (reusable function with a clear contract):**

  ```
  function Get-DiskSummary {
      param(
          [string]$DriveLetter = "C:"
      )
      $disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='$DriveLetter'"
      [PSCustomObject]@{
          DriveLetter = $DriveLetter
          FreeSpaceGB = [Math]::Round($disk.FreeSpace / 1GB, 2)
      }
  }
  ```
---

### Designing Clean `param(...)` Blocks

- Give every function clear, typed parameters that follow PowerShell conventions:

```powershell
function Test-DiskThreshold {
    param(
        [Parameter(Mandatory)]
        [object]$SystemData,

        [Parameter(Mandatory)]
        [object]$Config
    )

    $status = if ($SystemData.FreeSpaceGB -ge $Config.MinFreeGB) { "PASS" } else { "WARN" }
    return $status
}
```

- Use standard **`Verb-Noun`** function names (`Get-SystemData`, `Test-HealthRules`, `Write-HealthReport`).

---

### Passing Structured Objects Between Stages

- With clean contracts, the orchestrator reads like plain English:

```powershell
# Stage 1: Collect workstation metrics -> returns [PSCustomObject]
$data = Get-SystemData -DriveLetter $config.DriveLetter

# Stage 2: Evaluate health rules -> returns enriched [PSCustomObject]
$result = Test-HealthRules -SystemData $data -Config $config

# Stage 3: Export structured report -> returns saved file path
$reportPath = Write-HealthReport -HealthResult $result -OutputDirectory $config.OutputDirectory
```

- Note: zero duplicated CIM queries and zero hardcoded thresholds.

---

### Keep Screen Formatting Out of Functions

- Remember the **Format Right** rule when designing multi-function workflows:
  - Keep `$result` as a pure **`[PSCustomObject]`** throughout Stages 1, 2, and 3.
  - Inside `Write-HealthReport`, pipe `$HealthResult` directly into `Export-Csv -NoTypeInformation`.
  - In the orchestrator (`Start-HealthWorkflow.ps1`), call `$result | Format-List` strictly for terminal display!

---

### Safe, Timestamped Report Output

- Never hardcode a single static filename like `.\health-report.csv` that overwrites previous runs:

```powershell
New-Item -ItemType Directory -Path $OutputDirectory -Force | Out-Null

$timestamp  = Get-Date -Format "yyyyMMdd-HHmmss"
$fileName   = "$($HealthResult.ComputerName)-health-$timestamp.csv"
$reportPath = Join-Path -Path $OutputDirectory -ChildPath $fileName

$HealthResult | Export-Csv -Path $reportPath -NoTypeInformation
return $reportPath
```

- Using `Join-Path` and timestamps preserves full audit history and handles folder names with spaces cleanly.

---

### Why Externalize Configuration?

- Hardcoding operational rules inside `.ps1` code creates unnecessary risk:
  - Changing a disk threshold from `10 GB` to `25 GB` forces you to edit script logic.
  - Different servers (laptops vs. file servers) would need separate copies of the same script.
- Externalizing settings into **`config.json`** lets administrators tune behavior safely with **zero code edits**.

---

### Designing a Clean `config.json`

- Use clear, descriptive key names and proper JSON types (strings, numbers, arrays):

```json
{
  "DriveLetter": "C:",
  "MinFreeGB": 10,
  "MinRamGB": 4,
  "RequiredServices": ["EventLog", "Spooler"],
  "OutputDirectory": ".\\reports"
}
```

- **JSON Syntax Reminder:**
  - Always use **double quotes** (`"..."`) for keys and strings.
  - Escape Windows backslashes (`\\`) inside JSON strings (`".\\reports"`).
  - No trailing commas and no comments in standard JSON.

---

### Loading and Validating `config.json`

- Always verify the config file exists and use **`-Raw`** with `Get-Content` before piping to `ConvertFrom-Json`:

```powershell
param(
    [string]$ConfigPath = ".\config.json"
)

if (-not (Test-Path -Path $ConfigPath)) {
    Write-Error "Configuration file not found: $ConfigPath"
    exit 1
}

try {
    $config = Get-Content -Path $ConfigPath -Raw | ConvertFrom-Json
} catch {
    Write-Error "Invalid JSON in ${ConfigPath}: $($_.Exception.Message)"
    exit 1
}
```

---

### Testing Config-Driven Design

- How do you prove your workflow is genuinely driven by `config.json`?
  1. Run `.\Start-HealthWorkflow.ps1` with default settings (`MinFreeGB: 10`) and confirm `DiskStatus` is `PASS`.
  2. Temporarily change **`"MinFreeGB": 99999`** in `config.json` **without editing any `.ps1` file**.
  3. Re-run `.\Start-HealthWorkflow.ps1` and verify `DiskStatus` and `OverallStatus` automatically switch to **`WARN`**, creating a second timestamped CSV!
  4. Verify the CSV reads back cleanly with `Import-Csv .\reports\<file>.csv | Format-List`.

---

### Config Hygiene and `.gitignore`

- Keep configuration files clean and safe in Git:
  - Commit `config.json` only when it contains **non-sensitive settings** (never put passwords or real API keys in `config.json`).
  - Add generated output folders to **`.gitignore`** so test CSVs do not clutter your repository:

```powershell
Set-Content -Path .gitignore -Value "reports/"
```

---

### Documentation Is Part of Automation

- Code tells the computer *what* to execute; **documentation** tells humans *how and why* to use it.
- An undocumented script is risky to run in production:
  - Teammates will not know what `config.json` keys are required.
  - Nobody will know what `PASS` vs. `WARN` means or where reports are saved.
  - Six months later, even *you* will forget how your own script works!

---

### Anatomy of a Strong `README.md`

- **Overview & Architecture:** What the workflow does and how the scripts/functions connect.

- **Requirements:** OS, PowerShell version, and execution policy notes.

- **Configuration (`config.json`):** Table or list explaining each setting.

- **How to Run:** Exact copy-pasteable commands (default run and custom `-ConfigPath`).

- **AI Assistance Note:** Transparent summary of any AI coding tools used and how results were verified.

---

### Writing Helpful Inline Comments

- Write comments that explain **intent and contracts**, not obvious syntax:

```powershell
# BAD: Repeats what the code already says
$freeGB = [Math]::Round($disk.FreeSpace / 1GB, 2) # Divide by 1GB and round to 2

# GOOD: Explains why or documents the contract
# Dot-source helper scripts relative to this file so the workflow works from any directory
. "$PSScriptRoot\Get-SystemData.ps1"
```

- Always update or delete outdated comments when refactoring starter scripts!

---

### Documenting Architecture

- A simple plain-text flow diagram inside `README.md` makes your design clear in 5 seconds:

```text
config.json
    │
    ▼
Start-HealthWorkflow.ps1
    ├── 1. Get-SystemData      -> collects OS, RAM, and drive free space
    ├── 2. Test-HealthRules    -> checks thresholds & required services (PASS / WARN)
    └── 3. Write-HealthReport  -> exports timestamped CSV to reports/
```

---

### Using AI Coding Agents Responsibly

- Modern **AI coding agents** (GitHub Copilot, ChatGPT, Claude) are genuinely helpful for automation design when used thoughtfully:
  - **Strong uses:** Refactoring messy scripts into functions, explaining unfamiliar PowerShell errors, generating clean `param(...)` blocks, and drafting `README.md` outlines.
  - **Your responsibility:** AI does not own your servers or your grade. **You** must run, test, review, and understand every line of code you commit.

---

### Writing Effective Refactoring Prompts

- Vague prompts produce fragile, bloated code; specific prompts referencing your **function contract** produce clean results:
  - **Weak prompt:** *"Combine these 3 PowerShell scripts for me."*
  - **Strong prompt:** *"Refactor `Get-SystemData.ps1` into a reusable PowerShell function named `Get-SystemData` taking `[string]$DriveLetter`. Return a `[PSCustomObject]` with `ComputerName`, `CollectedAt`, `OSName`, `RAMGB`, `DriveLetter`, and `FreeSpaceGB`. Do not use `Write-Host`."*
- Refactor **one function at a time** and test it before moving to the next!

---

### AI-Assisted Troubleshooting Workflow

- When a script throws an error, follow a disciplined four-step loop instead of blindly pasting random fixes:

  - **Reproduce & read the error:** Note the exact line number and message.

  - **Give AI exact context:** Share the error, the relevant function, and your PowerShell version (5.1 vs. 7).

  - **Test the suggested fix locally:** Verify it fixes the issue without breaking other tests.

  - **Understand why it worked:** Record what you learned so you can explain it later.

---

### Common Mistakes AI Agents Make

- **Leaving `Write-Host` inside functions** instead of returning clean objects.

- **Forgetting `-Raw`** on `Get-Content` before `ConvertFrom-Json` (breaks in Windows PowerShell 5.1!).

- **Piping `Format-Table` or `Format-List` into `Export-Csv`** (produces corrupted `ClassId...` CSV files).

- **Over-engineering** (inventing unnecessary modules, classes, or third-party dependencies you did not ask for).

- **Ignoring null checks** when checking a stopped or missing Windows service with `Get-Service`.

---

### Human-in-the-Loop Code Review

1. **Contract match:** Do all parameter names and `[PSCustomObject]` property names match your design?
2. **No hardcoded leftovers:** Did all thresholds, drive letters, and paths move cleanly into `config.json`?
3. **Both outcomes tested:** Did you verify both a normal `PASS` run and a forced `WARN` threshold test?
4. **CSV round-trip check:** Does `Import-Csv` show clean headers and accurate values?
5. **Explainability:** Can you walk someone through every line of your workflow?

---

### Documenting AI Assistance

- Transparent AI documentation is a professional habit in modern IT teams:

```markdown
## AI Assistance Note
I used GitHub Copilot to help refactor `Test-HealthRules.ps1` into a function
accepting `-SystemData` and `-Config`. During local testing, I noticed the
suggested code threw an error when a service in `RequiredServices` was not
installed, so I added `-ErrorAction SilentlyContinue` and verified both `PASS`
and `WARN` runs using `config.json` and `Import-Csv`.
```

---

### Key Takeaways

- Good **script architecture** separates **configuration** (`config.json`), **reusable functions**, and **orchestration** (`Start-HealthWorkflow.ps1`).
- Define explicit **function contracts** returning structured **`[PSCustomObject]`** values.
- Use **dot-sourcing** to load reusable PowerShell function files reliably from any directory.
- Write a clear **`README.md`** and use **`.gitignore`** to keep generated reports out of Git.
- **AI coding agents** speed up refactoring and troubleshooting, but **local testing and human code review** guarantee quality.

---

### Sources:

- [about_Functions](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions)
- [about_Scripts](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_scripts)
- [ConvertFrom-Json](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/convertfrom-json)
- [Everything you wanted to know about PSCustomObject](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-pscustomobject)
- [Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- https://git-scm.com/docs/gitignore