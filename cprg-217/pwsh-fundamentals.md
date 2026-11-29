## Scripting

### PowerShell Fundamentals

---

### Topics

- What PowerShell is and how versions & host applications work
- Understanding Verb-Noun cmdlet syntax, parameters, and aliases
- Finding commands with `Get-Command` and reading `Get-Help`
- Working with **objects, properties, methods, pipelines, and filtering**

---

### What is PowerShell?

- **PowerShell** is a command-line shell, scripting language, and automation framework built on **.NET**.
- Unlike legacy tools (`cmd.exe`), PowerShell is designed specifically for **system administration and IT automation**.
- Its biggest superpower: commands pass **structured objects**, not plain text, from one command to the next.
- Modern Windows Server administrative GUIs execute PowerShell cmdlets and WMI/CIM queries under the hood.

---

### Text-Based Shells vs. PowerShell Objects

- **Traditional shells (Bash / CMD):** Commands output plain text. You parse strings with `grep`, `cut`, and `awk`.
- **PowerShell:** Commands output live **.NET objects** with named **properties** and callable **methods**.
- You access fields directly by name (e.g., `$service.Status`) instead of counting text columns.

---

### Bash vs. PowerShell

![bash-vs-pwsh-obj](./pwsh-fundamentals.assets/bash-vs-pwsh-obj.webp)

---

### Windows PowerShell 5.1 vs. PowerShell 7

- **Windows PowerShell 5.1**
  - Built into Windows 10/11 and Windows Server (`powershell.exe`).
  - Runs on **.NET Framework** (Windows-only; feature-frozen).
- **PowerShell 7+**
  - Open-source, cross-platform (`pwsh.exe`) on Windows, Linux, and macOS.
  - Runs on modern **.NET**; actively developed and runs side-by-side with 5.1.

---

### Checking Your PowerShell Version

- Use the built-in automatic variable **`$PSVersionTable`** to check which edition and version you are running:
  ```
  $PSVersionTable
  Name                           Value
  ————                           —————
  PSVersion                      7.7.0
  PSEdition                      Core
  GitCommitId                    7.7.0
  OS                             Microsoft Windows 10.0.26100
  Platform                       Win32NT
  PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0…}
  PSRemotingProtocolVersion      2.4
  SerializationVersion           1.1.0.1
  WSManStackVersion              3.0
  ```

- `PSEdition` shows **`Desktop`** for Windows PowerShell 5.1 and **`Core`** for PowerShell 7+.

---

### PowerShell Host Applications

- **Windows Terminal / PowerShell Console:** Fast, modern interactive command-line host for running commands and scripts.
- **Windows PowerShell ISE:** Legacy script editor built into Windows (supports Windows PowerShell 5.1 only; no longer actively developed).
- **Visual Studio Code (VS Code):** Recommended modern editor for PowerShell 5.1 and 7 with the official **PowerShell extension** (IntelliSense, debugging, integrated terminal).

---

### PowerShell Host Applications

![pwsh-ise-win-term](./pwsh-fundamentals.assets/pwsh-ise-win-term.webp)

---

### PowerShell Modules

- PowerShell organizes related cmdlets into **modules** (for example, `Microsoft.PowerShell.Management`, `NetTCPIP`, or `ActiveDirectory`).
- PowerShell automatically loads installed modules the first time you run a command inside them.

```powershell
# List modules currently loaded in this session
Get-Module

# List all modules installed on this computer
Get-Module -ListAvailable
```

---

### Cmdlet Structure: `Verb-Noun`

- Built-in PowerShell commands are called **cmdlets** (pronounced *command-lets*).
- Every cmdlet follows a consistent **`Verb-Noun`** naming convention:
  - **Verb:** The action to perform (e.g., `Get`, `Set`, `New`, `Remove`).
  - **Noun:** The singular resource being acted on (e.g., `Service`, `Process`, `Item`, `ChildItem`).
- Commands are **case-insensitive** (`get-service` equals `Get-Service`), though PascalCase is best practice.

---

### Common Approved Verbs

- PowerShell standardizes verbs so you can often **guess** a command's name (`Get-Verb` lists all approved verbs)

<table>
  <thead>
    <tr>
      <th>Verb</th>
      <th>Meaning</th>
      <th>Example Cmdlet</th>
    </tr>
  </thead>
  <tbody style="font-size: 0.75em;">
    <tr>
      <td>Get</td>
      <td>Read / retrieve data</td>
      <td>Get-Service, Get-Process</td>
    </tr>
    <tr>
      <td>Set</td>
      <td>Modify existing settings</td>
      <td>Set-Location, Set-Content</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Create a new resource</td>
      <td>New-Item, New-ADUser</td>
    </tr>
    <tr>
      <td>Remove</td>
      <td>Delete a resource</td>
      <td>Remove-Item</td>
    </tr>    
    <tr>
      <td>Start / Stop</td>
      <td>Control state</td>
      <td>Start-Service, Stop-Process</td>
    </tr>
    <tr>
      <td>Test</td>
      <td>Verify / check condition</td>
      <td>Test-Path, Test-Connection</td>
    </tr>
  </tbody>
</table>


---

### Anatomy of a PowerShell Command

- A PowerShell command combines a **cmdlet**, optional **parameters** (starting with `-`), and **arguments (values)**:

```powershell
Get-ChildItem -Path C:\Windows -Filter *.log -Recurse
```

- `Get-ChildItem` → Cmdlet (`Get` = Verb, `ChildItem` = Noun)
- `-Path C:\Windows` → Named parameter + argument
- `-Filter *.log` → Named parameter + wildcard argument
- `-Recurse` → Switch parameter (no value needed)

---

### Types of Parameters

- **Required vs. Optional:** Required parameters must be provided (or PowerShell prompts for them); optional parameters have default behaviors.
- **Named Parameters:** Explicitly specify `-ParameterName Value` (order does not matter).
- **Positional Parameters:** Parameter name can be omitted if values are given in the expected order (e.g., `Get-Service WinRM`).
- **Switch Parameters:** Act as on/off flags with no value (e.g., `-Force`, `-Recurse`, `-Descending`).

---

### Parameter Examples

```powershell
# Named parameter
Get-Service -Name Spooler

# Positional parameter (-Name omitted)
Get-Service Spooler

# Multiple values (comma-separated list)
Get-Service -Name WinRM, Spooler, EventLog

# Switch parameter (-Force requires no value)
New-Item -ItemType Directory -Path C:\DemoLab -Force
```

---

### Reading Help Syntax Notation

- Help syntax uses brackets to tell you exactly what is optional, positional, or repeatable:

```text
Get-Service [[-Name] <string[]>] [-ComputerName <string[]>] [-RequiredServices]
```

- `[ ... ]` around the whole parameter → **Optional** parameter.
- `[-Name]` inside brackets → **Positional** (the `-Name` label may be omitted).
- `<string[]>` → Data type (`string`); `[]` means it accepts **multiple values**.
- Separate syntax blocks represent different **Parameter Sets** (mutually exclusive ways to call the same cmdlet).

---

### Tab Completion and Console Productivity

- **Tab Completion (`Tab` / `Shift+Tab`):** Autocompletes cmdlet names, `-Parameter` names, variable names, and file paths.
- **Command History:** Press `Up` / `Down` arrows to recall previous commands, or run `Get-History`.
- **Shortcuts:**
  - `Ctrl + C` → Cancel a running command.
  - `Clear-Host` (or `cls`) → Clear the terminal screen.
  - `Show-Command Get-Service` → Opens a GUI form to explore parameters (Windows Desktop).

---

### What Are Aliases?

- An **alias** is a short nickname that points to a full PowerShell cmdlet.
- Many aliases mimic Linux or CMD commands to help newcomers get started:

<table>
  <thead>
    <tr>
      <th>Alias</th>
      <th>Full Cmdlet</th>
      <th>Familiar From</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ls, dir, gci</td>
      <td>Get-ChildItem</td>
      <td>Linux / CMD</td>
    </tr>
    <tr>
      <td>cd, sl</td>
      <td>Set-Location</td>
      <td>Linux / CMD</td>
    </tr>
    <tr>
      <td>cat, type, gc</td>
      <td>Get-Content</td>
      <td>Linux / CMD</td>
    </tr>
    <tr>
      <td>ps, gps</td>
      <td>Get-Process</td>
      <td>Linux</td>
    </tr>
    <tr>
      <td>gm</td>
      <td>Get-Member</td>
      <td>PowerShell</td>
    </tr>
  </tbody>
</table>

---

### Working with Aliases

- **Best Practice:** Aliases are great for **interactive typing** at the terminal, but **always use full cmdlet and parameter names in `.ps1` scripts** so your code stays readable and maintainable.

```
# Look up what an alias points to
Get-Alias -Name ls
# Output: Alias  ls -> Get-ChildItem

# Find all aliases for a specific cmdlet
Get-Alias -Definition Get-ChildItem
```

---

### Finding Commands with `Get-Command`

- You do not need to memorize hundreds of cmdlets—use **`Get-Command`** to discover them.
- Search flexibly with wildcards (`*`) or filter directly by `-Verb`, `-Noun`, or `-Module`:
  - `Get-Command *keyword*`
  - `Get-Command -Verb <Verb>`
  - `Get-Command -Noun <Noun>`
  - `Get-Command -Module <ModuleName>`

---

### `Get-Command` Examples

```powershell
# Find any command with "Service" in its name
Get-Command -Noun *Service*

# Find all commands that start with "Test-"
Get-Command -Verb Test

# List commands related to CSV files
Get-Command *Csv*

# List all commands inside a specific module
Get-Command -Module Microsoft.PowerShell.Utility
```

---

### Getting Documentation with `Get-Help`

- **`Get-Help`** displays built-in documentation for any cmdlet, including syntax, parameter descriptions, and working examples.
- Run **`Update-Help`** to download the latest local help files from Microsoft.
- Most useful switches:
  - `-Examples` → Jump straight to practical usage examples.
  - `-Full` → Show complete parameter details and pipeline behavior.
  - `-Online` → Open the latest Microsoft Learn page in your web browser.

---

### `Get-Help` Examples

```powershell
# Basic overview and syntax
Get-Help Get-Service

# View real-world usage examples (most helpful!)
Get-Help Get-Service -Examples

# Inspect one specific parameter
Get-Help Get-ChildItem -Parameter Recurse

# Open official web documentation in your browser
Get-Help Export-Csv -Online
```

---

### Conceptual Help: `About_*` Files

- PowerShell also includes **`About_*`** help topics explaining core language concepts—not just individual cmdlets.

```powershell
# List all available conceptual help topics
Get-Help about_*

# Read about pipelines, comparison operators, or execution policies
Get-Help about_Pipelines
Get-Help about_Comparison_Operators
Get-Help about_Execution_Policies
```

---

### Everything in PowerShell is an Object

- Every item PowerShell returns (a file, a service, a process, a date) is a **.NET object**.
- Each object has two main kinds of members:
  - **Properties:** Data / attributes describing the object (e.g., `Name`, `Status`, `Length`, `CPU`).
  - **Methods:** Actions the object can perform (e.g., `Start()`, `Stop()`, `ToUpper()`, `AddDays()`).

---

### Properties vs. Methods

![prop-vs-method](./pwsh-fundamentals.assets/prop-vs-method.webp)

---

### Inspecting Objects with `Get-Member`

- Pipe any command into **`Get-Member`** to discover its exact **`TypeName`** plus every available property and method:

```powershell
Get-Service | Get-Member
```

```text
   TypeName: System.ServiceProcess.ServiceController

Name           MemberType Definition
————           —————————— ——————————
Start          Method     void Start()
Stop           Method     void Stop()
DisplayName    Property   string DisplayName {get;set;}
Name           Property   string Name {get;set;}
Status         Property   System.ServiceProcess.ServiceControllerStatus {get;}
```

- Filter to just properties with `Get-Service | Get-Member -MemberType Property`.

---

### Accessing Properties and Calling Methods

- Use **dot notation** (`.`) to read an object's property or call a method:

```powershell
# Read properties of a service object
$svc = Get-Service -Name WinRM
$svc.Name          # WinRM
$svc.Status        # Running

# Call string and DateTime methods
"powershell".ToUpper()          # POWERSHELL
(Get-Date).AddDays(7)           # Date 7 days from now
```

---

### The PowerShell Pipeline (`|`)

- The **pipe operator (`|`)** sends objects produced by one cmdlet directly into the next cmdlet for further processing.
- Because objects remain intact across the pipeline, downstream cmdlets can filter, sort, select, or export by **property name**.

![ps-obj-pipe](./pwsh-fundamentals.assets/ps-obj-pipe.png)

---

### Selecting Properties with `Select-Object`

- Use **`Select-Object`** to choose specific properties (columns) or limit how many objects are returned:

```powershell
# Display only Name and Status columns
Get-Service | Select-Object -Property Name, Status

# Return only the first 5 files in a folder
Get-ChildItem C:\Windows | Select-Object -First 5 Name, Length
```

---

### Sorting Objects with `Sort-Object`

- Use **`Sort-Object`** to order objects by one or more properties (ascending by default; add `-Descending` to reverse):

```powershell
# List the 5 processes using the most CPU time
Get-Process |
    Sort-Object -Property CPU -Descending |
    Select-Object -First 5 Name, Id, CPU
```

---

### Filtering Objects with `Where-Object`

- Use **`Where-Object`** to keep only objects that match a condition.
- Inside a script block `{ ... }`, **`$_`** (or `$PSItem`) represents the **current object** moving through the pipeline.
- PowerShell comparison operators start with a hyphen (`-`):
  - `-eq` (equal), `-ne` (not equal)
  - `-gt` (greater than), `-lt` (less than), `-ge`, `-le`
  - `-like` (wildcard match with `*`), `-notlike`

- *(Caution: Do **not** use `==`, `>`, or `<`—in PowerShell, `>` redirects output to a file!)*

---

### `Where-Object` Examples

```powershell
# Script-block syntax (works for any condition)
Get-Service | Where-Object { $_.Status -eq "Running" }

# Simplified syntax (for single-property checks)
Get-Service | Where-Object Status -eq "Stopped"

# Combine conditions with -and / -or
Get-Process | Where-Object { $_.CPU -gt 5 -and $_.Name -like "c*" }
```

---

### Formatting Output

- PowerShell chooses a default view, or you can control screen formatting explicitly:
  - **`Format-Table -AutoSize`** → Compact column table.
  - **`Format-List *`** → Vertical view showing **every** property (great for discovery!).

```powershell
Get-Service -Name WinRM | Format-List *
```

- **Golden Rule ("Format Right"):** Always place `Format-*` cmdlets at the **very end** of a pipeline for human display only—never pipe `Format-Table` into `Where-Object`, `Sort-Object`, or `Export-Csv`.

---

### Putting It All Together

- Combine discovery, filtering, sorting, selecting, and formatting in one readable pipeline:

```powershell
Get-Service |
  Where-Object { $_.Status -eq "Running" -and $_.Name -like "W*" } |
  Sort-Object -Property Name |
  Select-Object -First 5 Name, DisplayName, Status |
  Format-Table -AutoSize
```

```text
Name        DisplayName                                   Status
————        ———————————                                   ——————
W32Time     Windows Time                                  Running
Wcmsvc      Windows Connection Manager                    Running
WinDefend   Microsoft Defender Antivirus Service          Running
Winmgmt     Windows Management Instrumentation            Running
WinRM       Windows Remote Management (WS-Management)     Running
```

---

### Key Takeaways

- **PowerShell passes live objects**, not raw text—inspect them with **`Get-Member`**.
- Cmdlets follow a predictable **`Verb-Noun`** structure with named, positional, and switch parameters.
- Use **`Get-Command`**, **`Get-Help -Examples`**, and **`about_*`** files instead of memorizing syntax.
- Use **aliases** interactively, but write **full cmdlet and parameter names** in scripts.
- Chain **`Where-Object`**, **`Sort-Object`**, and **`Select-Object`** with the pipeline (`|`), and always keep **`Format-*`** at the very end.

---

### Sources:

- https://learn.microsoft.com/en-us/training/paths/get-started-windows-powershell/
- https://learn.microsoft.com/en-us/powershell/scripting/overview
- [Get-Help](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help)
- [Get-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-command)
- [about_Pipelines](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines)
- [about_Comparison_Operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_comparison_operators)