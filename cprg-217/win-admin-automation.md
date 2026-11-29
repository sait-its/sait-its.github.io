## Scripting

### Windows Administration Automation

---

### Topics

- Managing **local users and groups** (and bulk provisioning from CSV into Active Directory)
- Automating **services, processes, event logs, and error handling**
- Administering single and multiple servers with **PowerShell Remoting (WinRM)**

---

### Local Accounts vs. AD Accounts

- **Local Users & Groups (`Microsoft.PowerShell.LocalAccounts`):**
  - Stored locally on a single Windows workstation or standalone server.
  - Managed with `-LocalUser` and `-LocalGroup` cmdlets (requires Administrator prompt).
- **Active Directory Accounts (`ActiveDirectory` module):**
  - Centralized domain accounts managed on a Domain Controller (or via RSAT).
  - Managed with `-ADUser` and `-ADGroup` cmdlets.

---

### Managing Local Users

- Inspect and manage existing local user accounts with the `LocalAccounts` cmdlets:

```powershell
# List all local user accounts
Get-LocalUser

# Inspect one user's properties
Get-LocalUser -Name "Administrator" | Format-List Name, Enabled, LastLogon

# Disable, enable, or remove a local user
Disable-LocalUser -Name "tempuser"
Enable-LocalUser  -Name "tempuser"
Remove-LocalUser  -Name "tempuser"
```

---

### Creating Local Users with Secure Passwords

- PowerShell requires a **`SecureString`** password—never pass a plain string directly to `-Password`:

```powershell
# Convert a password into a SecureString (or use Read-Host -AsSecureString)
$password = ConvertTo-SecureString "P@ssw0rd2027!" -AsPlainText -Force

New-LocalUser `
    -Name "jdoe" `
    -Password $password `
    -FullName "Jane Doe" `
    -Description "Helpdesk technician" `
    -PasswordNeverExpires:$false
```

- Use `Set-LocalUser -Name "jdoe" -Description "Senior technician"` to update an account later.

---

### Managing Local Groups & Membership

- Group accounts logically to assign permissions cleanly instead of per-user:

```powershell
# View all local groups and members of a specific group
Get-LocalGroup
Get-LocalGroupMember -Group "Administrators"

# Create a new local group
New-LocalGroup -Name "IT-Support" -Description "Local support staff"

# Add and remove group members
Add-LocalGroupMember    -Group "IT-Support" -Member "jdoe"
Remove-LocalGroupMember -Group "IT-Support" -Member "jdoe"
```

---

### Bulk Provisioning with `Import-Csv`

- **`Import-Csv`** reads a CSV file and turns each row into a PowerShell object using the header row as property names (even when fields contain quoted commas!).
- Real-world HR spreadsheets are messy, always **clean input data** before creating accounts:

```powershell
$users = Import-Csv -Path ".\user_list.csv"

foreach ($u in $users) {
    $first = $u.first.Trim() # Remove accidental trailing spaces
    $last  = $u.last.Trim()
    $sam   = "$first.$last".ToLower()

    if (-not [string]::IsNullOrWhiteSpace($u.Notes)) {
        Write-Output "$sam has note: $($u.Notes)"
    }
}
```

---

### Parameter Splatting

- Creating users often requires 10+ parameters, **splatting** stores parameters in a hashtable and passes them cleanly with **`@`** (instead of `$`):

```powershell
$userParams = @{
    Name        = "jdoe"
    FullName    = "Jane Doe"
    Description = "Helpdesk technician"
    Password    = $password
}

# Pass the hashtable using @ (splatting)
New-LocalUser @userParams
```

- Makes scripts far easier to read, comment, and conditionally add optional keys (like `Description` or `Initials`).

---

### Active Directory Users

- On a Domain Controller, load the **`ActiveDirectory`** module and always check if an account already exists (**idempotency**) before creating it:

```powershell
Import-Module ActiveDirectory

$username = "lola.robinson"

if (Get-ADUser -Filter "SamAccountName -eq '$username'") {
    Write-Warning "User '$username' already exists. Skipping."
} else {
    New-ADUser @userProps
}
```

- Using a string filter (`"SamAccountName -eq '$username'"`) avoids common script-block variable issues.

---

### Adding Users to AD Groups

- Use **`Add-ADGroupMember`** to add one or more users (by `SamAccountName`, `DistinguishedName`, `GUID`, or `SID`) into an Active Directory group:

```powershell
# Add a single user to a group
Add-ADGroupMember -Identity "Sales" -Members "felix.chan"

# Add multiple users at once
Add-ADGroupMember -Identity "Accounting" -Members "emily.bell", "clara.roberts"

# Verify group membership
Get-ADGroupMember -Identity "Sales" | Select-Object Name, SamAccountName
```

---

### Bulk CSV → AD Provisioning Pattern

- Combine `Import-Csv`, `.Trim()`, duplicate checks, splatting, `New-ADUser`, and `Add-ADGroupMember`:

```powershell
$password = ConvertTo-SecureString "P@ssw0rd2027!" -AsPlainText -Force

foreach ($row in (Import-Csv ".\user_list.csv")) {
    $first = $row.first.Trim()
    $last  = $row.last.Trim()
    $sam   = "$first.$last".ToLower()

    if (Get-ADUser -Filter "SamAccountName -eq '$sam'") {
        Write-Warning "Skipping existing user: $sam"
        continue
    }

    $props = @{
        SamAccountName = $sam; GivenName = $first; Surname = $last
        Name = "$first $last"; DisplayName = "$first $last"
        Title = $row.position; City = $row.City
        AccountPassword = $password; Enabled = $true
    }
    New-ADUser @props
}
```

---

### Managing Windows Services

- Inspect and control background Windows services with the `-Service` cmdlets:

```powershell
# Check specific services or filter all running services
Get-Service -Name WinRM, Spooler, W32Time
Get-Service | Where-Object { $_.Status -eq "Running" }

# Control service state (requires Administrator)
Start-Service   -Name Spooler
Stop-Service    -Name Spooler
Restart-Service -Name Spooler
```

---

### Configuring Service Startup Types

- Use **`Set-Service`** to change how a service starts at boot (`Automatic`, `Manual`, or `Disabled`):

```powershell
# Ensure WinRM starts automatically and display the updated object
Set-Service -Name WinRM -StartupType Automatic -PassThru

# Safely check a service that might not exist
$svc = Get-Service -Name "NonExistentSvc" -ErrorAction SilentlyContinue
if (-not $svc) {
    Write-Warning "Service is not installed on this server."
}
```

---

### Inspecting Windows Processes

- Use **`Get-Process`** to monitor running applications, PIDs, CPU time, and memory usage (`WorkingSet64`):

```powershell
# Find top 5 processes by CPU time
Get-Process |
    Sort-Object -Property CPU -Descending |
    Select-Object -First 5 Name, Id, CPU

# Inspect memory usage in MB for a specific process
Get-Process -Name pwsh |
    Select-Object Name, Id, @{ Name="MemMB"; Expression={[Math]::Round($_.WorkingSet64 / 1MB, 2)} }
```

---

### Stopping Processes Safely

- Use **`Stop-Process`** carefully—prefer `-Id` (unique PID) over `-Name` (which stops **all** matching instances).
- Always preview destructive commands with **`-WhatIf`** or require approval with **`-Confirm`**:

```powershell
# Preview what would be stopped without terminating anything
Stop-Process -Name notepad -WhatIf

# Stop a specific process by PID
Stop-Process -Id 4820 -Force
```

---

### Reading Windows Event Logs

- Always use **`Get-WinEvent`** (replaces legacy `Get-EventLog` and works in both PowerShell 5.1 and 7+):

```powershell
# List logs that actually contain recorded events
Get-WinEvent -ListLog * | Where-Object { $_.RecordCount -gt 0 } | Select-Object -First 10 LogName, RecordCount

# Read the 10 most recent System log entries
Get-WinEvent -LogName System -MaxEvents 10 |
    Format-Table TimeCreated, Id, LevelDisplayName, Message -Wrap
```

---

### Filtering Event Logs (`-FilterHashtable`)

- Event logs can contain tens of thousands of entries—always **Filter Left** using **`-FilterHashtable`**:

```powershell
# Get System errors (Level 2) from the last 24 hours
$filter = @{
    LogName   = "System"
    Level     = 2
    StartTime = (Get-Date).AddHours(-24)
}

Get-WinEvent -FilterHashtable $filter -MaxEvents 10
```

- Event Levels: **`1`** = Critical, **`2`** = Error, **`3`** = Warning, **`4`** = Information.

---

### Error Handling

- PowerShell has two kinds of errors:
  - **Non-terminating errors** *(most cmdlet errors)*: Display red text and keep running **they do NOT trigger `catch`!**
  - **Terminating errors:** Halt execution and jump into a `catch` block.
- Add **`-ErrorAction Stop`** to turn any cmdlet's non-terminating error into a catchable terminating error!

---

### Error Action

![err-actiont](./win-admin-automation.assets/err-actiont.webp)

---

### Structured Error Handling

- Wrap risky commands in `try` with `-ErrorAction Stop`, handle failures cleanly in `catch`, and place cleanup code in `finally`:

```powershell
try {
    $svc = Get-Service -Name "FakeService" -ErrorAction Stop
    Write-Output "$($svc.Name) is $($svc.Status)"
}
catch {
    Write-Warning "Failed to query service: $($_.Exception.Message)"
}
finally {
    Write-Output "Service check finished."
}
```

---

### What is PowerShell Remoting?

- **PowerShell Remoting** lets you run commands and scripts on remote Windows computers directly from your terminal—no Remote Desktop (RDP) required.
- Built on **WinRM** (Windows Remote Management / WS-Management protocol):
  - Uses a single firewall-friendly port: **HTTP `5985`** (encrypted at message level) or **HTTPS `5986`**.
  - Commands execute **on the remote computer**; only serialized results travel back over the network.

---

### PowerShell Remoting

![pwsh-remoting-diagram](./win-admin-automation.assets/pwsh-remoting-diagram.webp)

Credit: [Remoting Basics](https://devops-collective-inc.gitbook.io/secrets-of-powershell-remoting/remoting-basics)

---

### Enabling PowerShell Remoting

- On a Windows Server VM (Administrator PowerShell):
  1. Ensure the network profile is **`Private`** or **`Domain`** (WinRM firewall rules reject `Public` networks).
  2. Run **`Enable-PSRemoting -Force`** to start WinRM, create the listener, and open firewall port `5985`.

```powershell
# Switch network category to Private (if needed)
Get-NetConnectionProfile | Set-NetConnectionProfile -NetworkCategory Private

# Enable WinRM listener and firewall exception
Enable-PSRemoting -Force
Get-Service WinRM
```

---

### Configuring a Workgroup Client

- On your **host Windows computer** (Administrator PowerShell), verify port `5985`, trust the VM's IP, and test WinRM:

```powershell
# 1. Verify TCP port 5985 is reachable
Test-NetConnection -ComputerName REMOTE_IP_ADDR -Port 5985

# 2. Start local WinRM client & trust the VM IP
Start-Service WinRM
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "REMOTE_IP_ADDR" -Force

# 3. Verify WinRM responds
Test-WSMan -ComputerName REMOTE_IP_ADDR

# 4. Always clear TrustedHosts when finished testing!
Clear-Item WSMan:\localhost\Client\TrustedHosts -Force
```

---

### Storing Credentials

- Never hardcode passwords in remoting scripts—prompt once with **`Get-Credential`** and reuse `$cred`:

```powershell
# Prompts securely for Username (e.g., Administrator) and Password
$cred = Get-Credential
```

- In a Workgroup, enter **`Administrator`** (or `<VM-Name>\Administrator`) with the **remote VM's** Administrator password—not your host laptop's login.

---

### One-to-One Remoting

- Opens an **interactive** remote PowerShell session on a single computer (similar to `ssh` on Linux):
  - Your prompt changes to **`[<VM-IP>]: PS C:\...>`** to remind you commands are running remotely.
  - Only run interactive commands here—use `Invoke-Command` for automation scripts.
  - Always close the session cleanly with **`Exit-PSSession`**.

---

### One-to-One Remoting Example

```powershell
# Connect interactively to the Windows Server VM
Enter-PSSession -ComputerName REMOTE_IP_ADDR -Credential $cred

# Prompt changes to [REMOTE_IP_ADDR]: PS C:\Users\Administrator\Documents>
hostname
Get-Service -Name WinRM, Spooler
New-Item -ItemType Directory -Path C:\RemoteTest -Force
Set-Content -Path C:\RemoteTest\hello.txt -Value "Managed remotely on $(Get-Date)"

# Disconnect and return to your host computer
Exit-PSSession
hostname
```

---

### One-to-Many Remoting

- **`Invoke-Command`** runs a **`-ScriptBlock { ... }`** across one or many computers **in parallel** (up to 32 at a time by default) and returns results with a **`PSComputerName`** property:

```powershell
# Run an inline script block on one or multiple remote computers
Invoke-Command -ComputerName REMOTE_IP_ADDR -Credential $cred -ScriptBlock {
    hostname
    Get-Date
    Get-Service -Name WinRM
}
```

- Great for unattended automation, quick audits, and cleanup tasks without entering interactive sessions.

---

### Running Local Scripts Remotely

- Execute a `.ps1` script stored **only on your host computer** against a remote server, no manual file copying required.

```powershell
# Bypass local Restricted execution policy for this session if needed
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force

# Send local Check-RemoteServer.ps1 to execute on the remote VM
Invoke-Command -ComputerName REMOTE_IP_ADDR -Credential $cred -FilePath .\Check-RemoteServer.ps1
```

- Note: PowerShell checks your **host computer's** execution policy before loading `-FilePath`.

---

### Passing Local Variables

- Remote computers cannot directly read variables defined on your local host.
- Prefix local variable names with **`$using:`** inside `-ScriptBlock { ... }`:

```powershell
$targetService = "WinRM"

# WRONG: $targetService is empty ($null) on the remote server
Invoke-Command -ComputerName REMOTE_IP_ADDR -Credential $cred -ScriptBlock {
    Get-Service -Name $targetService
}

# RIGHT: $using: passes the local value across the remoting boundary
Invoke-Command -ComputerName REMOTE_IP_ADDR -Credential $cred -ScriptBlock {
    Get-Service -Name $using:targetService
}
```

---

### Key Takeaways

- Manage **local accounts** with `-LocalUser` / `-LocalGroupMember` and **AD accounts** with `Import-Csv`, splatting (`@props`), `New-ADUser`, and `Add-ADGroupMember`.
- Use **`-Service`**, **`-Process`** (with `-WhatIf`), **`Get-WinEvent -FilterHashtable`**, and **`try/catch` + `-ErrorAction Stop`** for safe Windows administration.
- **PowerShell Remoting (WinRM)** manages servers over port `5985`. Workgroup IP connections require **`TrustedHosts`** and **`-Credential`**.

---

### Sources:

- [Manage single and multiple computers by using Windows PowerShell remoting](https://learn.microsoft.com/en-us/training/modules/manage-single-multiple-computers-use-windows-powershell-remoting/)
- [Import-Csv](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/import-csv)
- [Add-ADGroupMember](https://learn.microsoft.com/en-us/powershell/module/activedirectory/add-adgroupmember)
- [Microsoft.PowerShell.LocalAccounts Module](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/)
- [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent)
- [about_Try_Catch_Finally](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_try_catch_finally)