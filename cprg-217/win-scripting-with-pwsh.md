## Scripting

### Windows Scripting with PowerShell

---

### Topics

- Understanding Execution Policies
- Variables, arrays, hashtables, flow control, loops, and functions
- Querying Windows system details with **CIM (`Get-CimInstance`)**
- Building structured summaries with **`[PSCustomObject]`**
- Importing and exporting structured data (**CSV, JSON, and XML**)

---

### Creating and Running `.ps1` Scripts

- A PowerShell script is a plain text file saved with the **`.ps1`** extension containing PowerShell commands.
- For security, PowerShell does **not** run scripts from the current directory unless you explicitly specify a path (`.\`):

```powershell
# Does NOT run (even if the script is in the current folder)
Get-SystemSnapshot.ps1

# Correct ways to run a local script
.\Get-SystemSnapshot.ps1
C:\Scripts\Get-SystemSnapshot.ps1
```

---

### PowerShell Execution Policies

- An **Execution Policy** is a safety guardrail that helps prevent accidentally running untrusted scripts *(it is not a strict security boundary)*.
- Common policy levels:
  - **`Restricted`** – Default on Windows clients; blocks all `.ps1` scripts.
  - **`RemoteSigned`** – Default on Windows Server; local scripts run, downloaded scripts must be signed.
  - **`AllSigned`** – Every script must be signed by a trusted publisher.
  - **`Unrestricted` / `Bypass`** – Runs all scripts (`Bypass` shows no warnings).

---

### Checking and Setting Execution Policy

- Execution policies are evaluated across **scopes** (`Process`, `CurrentUser`, `LocalMachine`):

```powershell
# Inspect active execution policies across all scopes
Get-ExecutionPolicy -List

# Allow scripts temporarily for the current terminal session only
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

# Allow local scripts persistently for your user account
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

---

### Execution Policy Scopes

<table>
  <thead>
    <tr>
      <th>Priority</th>
      <th>Scope</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody style="font-size: 0.75em;">
    <tr>
      <td>1 (Highest)</td>
      <td>MachinePolicy</td>
      <td>Set by Group Policy for the entire computer.</td>
    </tr>
    <tr>
      <td>2</td>
      <td>UserPolicy</td>
      <td>Set by Group Policy for the current user.</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Process</td>
      <td>Applies only to the current PowerShell process and its child processes.</td>
    </tr>
    <tr>
      <td>4</td>
      <td>CurrentUser</td>
      <td>Applies to the current user account.</td>
    </tr>
    <tr>
      <td>5 (Lowest)</td>
      <td>LocalMachine</td>
      <td>Applies to all users on the computer unless overridden.</td>
    </tr>
  </tbody>
</table>

- **Key rule**: The highest-precedence scope with a defined execution policy determines the effective policy. Scopes set to `Undefined` are skipped.

---

### Variables and Quoting in PowerShell

- Variables start with **`$`** and are dynamically typed:
  ```
  $server = "FS01"
  $freeGB = 42.5
  ```

- **Double quotes (`"..."`)** expand variables; **single quotes (`'...'`)** treat text literally.
- Use **`$(...)`** (subexpression) to expand an object's property inside double quotes:

```powershell
Write-Output "Server: $server"         # Server: FS01
Write-Output 'Server: $server'         # Server: $server
Write-Output "Host: $($os.Caption)"    # Expands property cleanly
```

---

### Arrays (Ordered Lists)

- An **array** stores an ordered collection of values, created with `@(...)` or commas:

```powershell
$servers = @("DC01", "SRV01", "SRV02")

$servers[0]       # DC01 (first item)
$servers[-1]      # SRV02 (last item)
$servers.Count    # 3

# Add an item to an array
$servers += "SRV03"
```

---

### Hashtables (Key-Value Pairs)

- A **hashtable** stores fast **key-value pairs** using `@{ ... }`:

```powershell
$computer = @{
    Name = "WS-101"
    Role = "Workstation"
    RAM  = 16
}

# Access and update values by key
$computer["Name"]       # WS-101
$computer.RAM           # 16
$computer["Status"] = "Active"
```

- Hashtables are the building block for **`[PSCustomObject]`** and parameter **splatting**.

---

### Comparison and Logical Operators

- PowerShell comparison operators begin with **`-`** and are **case-insensitive** by default (prefix `c` for case-sensitive, e.g., `-ceq`):
  - **Equality:** `-eq`, `-ne`
  - **Relational:** `-gt`, `-ge`, `-lt`, `-le`
  - **Pattern / Collection:** `-like` (wildcards `*`), `-contains`, `-in`
  - **Logical:** `-and`, `-or`, `-not` (`!`)

```powershell
$freeGB = 8
$freeGB -lt 10 -and $freeGB -gt 0    # True
```

---

### Flow Control: `if`, `elseif`, `else`

- Use `if` / `elseif` / `else` to branch based on conditions:

```powershell
$freeGB = 8.4

if ($freeGB -lt 5) {
    Write-Output "CRITICAL: Very low disk space!"
} elseif ($freeGB -lt 15) {
    Write-Output "WARNING: Disk space below 15 GB."
} else {
    Write-Output "OK: Sufficient free space."
}
```

---

### Flow Control: `switch`

- Use **`switch`** for cleaner multi-way branching instead of long `if`/`elseif` chains:

```powershell
$status = "Stopped"

switch ($status) {
    "Running" { Write-Output "Service is healthy." }
    "Stopped" { Write-Output "Service needs attention." }
    "Paused"  { Write-Output "Service is paused." }
    default   { Write-Output "Unknown status: $status" }
}
```

---

### Loops: `foreach` Statement

- Use **`foreach`** to run a block of code once for every item in a collection:

```powershell
$services = @("WinRM", "Spooler", "EventLog")

foreach ($name in $services) {
    $svc = Get-Service -Name $name
    Write-Output "$($svc.Name): $($svc.Status)"
}
```

---

### Loops: `for` and `while` / `do-while`

- **`for`** repeats a known number of times; **`while`** / **`do-while`** repeats while a condition remains true:

```powershell
# Count from 1 to 3
for ($i = 1; $i -le 3; $i++) {
    Write-Output "Attempt $i"
}

# Repeat until condition changes
$count = 3
while ($count -gt 0) {
    Write-Output "Countdown: $count"
    $count--
}
```

- Use **`break`** to exit a loop early and **`continue`** to skip to the next iteration.

---

### `foreach` vs. `ForEach-Object`

- **`foreach ($item in $list)`:** Loads the whole collection into memory first, fast and clean in scripts.
- **`ForEach-Object { ... }`:** Processes objects one at a time as they stream through the pipeline (`|`) using `$_`:

```powershell
$files = Get-ChildItem -Path "$HOME" -Recurse
foreach ($file in $files) {
    $file.Name
}

Get-ChildItem -Path "$HOME" -Recurse | ForEach-Object {
    $_.Name
}
```

---

![foreach-vs-pipe](./win-scripting-with-pwsh.assets/foreach-vs-pipe.webp)

AI Disclaimer: Generated by Google Gemini Nano Banana 2.1

---

### Script Parameters (`param` Block)

- Add a **`param(...)`** block at the **very top** of a `.ps1` script to accept inputs with types and sensible defaults:

```powershell
param(
    [string]$OutputDirectory = ".\reports",
    [int]$MinFreeGB = 10
)

Write-Output "Saving reports to: $OutputDirectory"
```

```powershell
# Run using default values or override parameters
.\Get-SystemSnapshot.ps1
.\Get-SystemSnapshot.ps1 -OutputDirectory ".\My Reports" -MinFreeGB 20
```

---

### Writing Reusable Functions

- A **function** packages reusable logic under a `Verb-Noun` name with its own `param(...)` block.
- Return **data/objects** directly (avoid `Write-Host` inside functions so callers can pipe or export the output!).

```powershell
function Get-Greeting {
    param(
        [string]$UserName = $env:USERNAME
    )
    "Welcome, $UserName!"
}

Get-Greeting -UserName "Tomi"    # Welcome, Tomi!
```

---

### Function Example: Converting Bytes to GB

- Reusable helper functions keep collection scripts clean and readable:

```powershell
function ConvertTo-Gigabytes {
    param(
        [double]$Bytes
    )
    [Math]::Round($Bytes / 1GB, 2)
}

ConvertTo-Gigabytes -Bytes 17179869184    # 16
ConvertTo-Gigabytes -Bytes 53687091200    # 50
```

---

### What Are WMI and CIM?

- **WMI (Windows Management Instrumentation)** exposes deep Windows OS, hardware, and storage details as queryable classes (e.g., `Win32_OperatingSystem`).
- **CIM (Common Information Model)** is the **modern** standard:
  - Always use **`Get-CimInstance`** instead of legacy `Get-WmiObject`.
  - Uses **WS-Man / WinRM** instead of legacy DCOM and works in **both PowerShell 5.1 and PowerShell 7+**.

---

### Discovering CIM Classes and Properties

- Explore available classes with **`Get-CimClass`** and inspect all properties of an instance with **`Format-List *`**:

```powershell
# Search for disk-related CIM classes
Get-CimClass -ClassName *LogicalDisk*

# Inspect all properties returned by Win32_OperatingSystem
Get-CimInstance -ClassName Win32_OperatingSystem | Format-List *
```

- CIM property names (like `Caption` or `TotalPhysicalMemory`) often differ from friendly report labels (`OSName`, `RAMGB`).

---

### Collecting OS and Hardware Info

- Query operating system and hardware details into variables:

```powershell
$os = Get-CimInstance -ClassName Win32_OperatingSystem
$cs = Get-CimInstance -ClassName Win32_ComputerSystem

$os.Caption                # Microsoft Windows 11 Enterprise
$os.Version                # 10.0.26100
$os.LastBootUpTime         # DateTime of last startup
$os.SystemDrive            # C:

$cs.Name                   # Computer hostname
$cs.Manufacturer           # e.g., VMware, Inc.
$cs.Model                  # e.g., VMware20,1
$cs.TotalPhysicalMemory    # Installed RAM in raw bytes
```

---

### Collecting Storage Info & Filtering Left

- Query `Win32_LogicalDisk` and **filter as early as possible ("Filter Left")** using `-Filter`:

```powershell
# Better: filter inside Get-CimInstance using the OS's reported SystemDrive
$os   = Get-CimInstance -ClassName Win32_OperatingSystem
$disk = Get-CimInstance -ClassName Win32_LogicalDisk -Filter "DeviceID='$($os.SystemDrive)'"

$disk.DeviceID     # C:
$disk.Size         # Total capacity in raw bytes
$disk.FreeSpace    # Free space in raw bytes
```

- Using `$os.SystemDrive` avoids hard-coding `"C:"`.

---

### Transforming Raw Values for Reports

- Raw byte counts are hard for humans to read—convert them using PowerShell's built-in storage constants (`1KB`, `1MB`, `1GB`, `1TB`) and **`[Math]::Round()`**:

```powershell
$ramGB      = [Math]::Round($cs.TotalPhysicalMemory / 1GB, 2)
$capacityGB = [Math]::Round($disk.Size / 1GB, 2)
$freeGB     = [Math]::Round($disk.FreeSpace / 1GB, 2)

# Filename-safe timestamp (no colons or slashes)
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"
```

---

### Combining Data with `[PSCustomObject]`

- Separate CIM queries return separate objects—combine only the fields you need into **one clean `[PSCustomObject]`**:
  - Preserves exact property order.
  - Uses consistent, readable column names.
  - Pipes cleanly into `Format-List`, `Export-Csv`, or `ConvertTo-Json`.

---

### Combining Data with `[PSCustomObject]`

![ps-custom-obj](./win-scripting-with-pwsh.assets/ps-custom-obj.webp)

---

### `[PSCustomObject]` Example

```powershell
$snapshot = [PSCustomObject]@{
    ComputerName   = $cs.Name
    CollectedAt    = Get-Date
    OSName         = $os.Caption
    OSVersion      = $os.Version
    LastBootTime   = $os.LastBootUpTime
    Manufacturer   = $cs.Manufacturer
    Model          = $cs.Model
    RAMGB          = [Math]::Round($cs.TotalPhysicalMemory / 1GB, 2)
    SystemDrive    = $disk.DeviceID
    DiskCapacityGB = [Math]::Round($disk.Size / 1GB, 2)
    DiskFreeGB     = [Math]::Round($disk.FreeSpace / 1GB, 2)
}
```

---

### Importing Plain Text with `Get-Content`

- Use **`Get-Content`** to read plain-text files into a script:
  - Default behavior returns an **array of strings** (one element per line).
  - Add **`-Raw`** to read the entire file as a **single string** (required before `ConvertFrom-Json` in Windows PowerShell 5.1).

```powershell
# Read a list of server names line-by-line
$servers = Get-Content -Path ".\servers.txt"
foreach ($srv in $servers) {
    Write-Output "Checking $srv..."
}
```

---

### Importing Structured Data: `Import-Csv`

- **`Import-Csv`** reads a CSV file and automatically turns each row into a PowerShell object using the header row as property names:

```powershell
$users = Import-Csv -Path ".\users.csv"

foreach ($user in $users) {
    Write-Output "$($user.FirstName) $($user.LastName) - $($user.Department)"
}
```

- Unlike plain text, you never need to manually split lines on commas!

---

### Exporting Structured Reports: `Export-Csv`

- Combine **`New-Item`**, **`Join-Path`**, and **`Export-Csv`** to save timestamped reports safely (even when folder paths contain spaces):

```powershell
New-Item -ItemType Directory -Path $OutputDirectory -Force | Out-Null

$fileName   = "$($snapshot.ComputerName)-$(Get-Date -Format 'yyyyMMdd-HHmmss').csv"
$reportPath = Join-Path -Path $OutputDirectory -ChildPath $fileName

$snapshot | Export-Csv -Path $reportPath -NoTypeInformation

# Always verify your exported CSV by importing it back!
Import-Csv -Path $reportPath
```

---

### Don't Format Before Exporting!

- `Format-Table` and `Format-List` destroy your data object and replace it with internal screen-formatting objects.

![dont-format-before-export](./win-scripting-with-pwsh.assets/dont-format-before-export.webp)

---

### Working with JSON in PowerShell

- PowerShell converts effortlessly between JSON text and PowerShell objects:
  - **`ConvertFrom-Json`** → Parses a JSON string into PowerShell objects (ideal for reading `config.json`).
  - **`ConvertTo-Json`** → Converts a PowerShell object into a JSON string (specify `-Depth` for nested objects).

```powershell
# Read a JSON configuration file into an object
$config = Get-Content -Path ".\config.json" -Raw | ConvertFrom-Json
$config.OutputDirectory
$config.MinFreeGB

# Export a [PSCustomObject] to a JSON file
$snapshot | ConvertTo-Json -Depth 3 | Set-Content -Path ".\snapshot.json"
```

---

### Rich Object Storage

- Flat CSV files store everything as **strings** (losing types like `DateTime` or nested arrays).
- When you need to save and reload rich PowerShell objects between scripts, use **CLIXML**:

```powershell
# Save objects with their data types preserved
$snapshot | Export-Clixml -Path ".\snapshot.xml"

# Reload objects later with types intact
$loaded = Import-Clixml -Path ".\snapshot.xml"
$loaded.LastBootTime.GetType().Name    # DateTime
```

---

### Key Takeaways

- Run local scripts with **`.\script.ps1`** and manage script execution safely with **`Set-ExecutionPolicy -Scope Process`**.
- Use **variables, arrays, hashtables, `if`/`switch`, loops, `param(...)`, and functions** to build clean, reusable scripts.
- Query Windows system details using **`Get-CimInstance`** (not legacy `Get-WmiObject`) and filter left with `-Filter`.

---

### Key Takeaways

- Combine multi-source properties into one **`[PSCustomObject]`**, and **never pipe `Format-*` into `Export-Csv`**.
- Choose the right format for the job: **`Import/Export-Csv`** for tables, **`ConvertFrom/To-Json`** for configs/APIs, and **`Import/Export-Clixml`** for typed PowerShell objects.

---

### Sources:

- https://learn.microsoft.com/en-us/training/paths/create-modify-script-use-windows-powershell/
- [Formatting, aliases, providers, comparison](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/05-formatting-aliases-providers-comparison)
- [Flow Control](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/06-flow-control)
- [Working with WMI](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/07-working-with-wmi)
- [Collection information about computers](https://learn.microsoft.com/en-us/powershell/scripting/samples/collecting-information-about-computers)
- [Everything about PSCustomObject](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-pscustomobject)