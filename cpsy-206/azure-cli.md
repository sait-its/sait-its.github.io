## Virtualization Fundamentals

### Azure CLI

---

### Topics

- What is the Azure CLI
- Running Azure CLI
- Command Structure
- Output Formats
- Global Arguments
- Scripting and Automation

---

### What is the Azure CLI?

- The **Azure Command-Line Interface (CLI)** is a cross-platform command-line tool to connect to Azure and execute administrative commands on Azure resources.
- It allows the execution of commands through a terminal using interactive command-line prompts or a script.
- For interactive use, you first launch a shell such as `cmd.exe` on Windows, or Bash on Linux or macOS, and then issue a command at the shell prompt. To automate repetitive tasks, you assemble the CLI commands into a shell script using the script syntax of your chosen shell, and then you execute the script.

---

### Why Use Azure CLI?

- Azure CLI simplifies resource management from the command line.
- It works well for repetitive tasks that should be automated.
- It integrates with Azure Resource Manager.
- It is useful for administrators, developers, DevOps teams, and cloud engineers.

---

### Running Azure CLI

- Azure CLI can be installed locally on Windows, macOS, or Linux.
- **Azure Cloud Shell** provides Azure CLI in the browser with no local installation.
- Cloud Shell supports both Bash and PowerShell.
- Azure CLI can also run inside a Docker container.

---

### Signing In

- Users sign in with Azure credentials before managing resources.
- Local installs commonly use browser-based sign-in.
- Device code sign-in is available when a browser cannot open automatically.
- Microsoft requires MFA for Azure CLI user sign-ins starting September 2025.

---

### Subscription Selection

- After sign-in, Azure CLI displays the available Azure subscriptions.
- One subscription is marked as the default active subscription.
- Users can switch the active subscription when working across environments.
- Selecting the correct subscription helps avoid creating resources in the wrong place.

---

### Command Structure

- Azure CLI commands follow a predictable pattern: reference group, command, parameters, and values.
- Command groups usually match Azure service areas, such as virtual machines, storage, networking, or resource groups.
- Parameters specify details such as names, regions, SKUs, images, or output format.
- This structure makes commands easier to read, learn, and reuse.

---

### Finding Help

- Azure CLI includes built-in help for command groups and individual commands.
- Users can search for commands by service area or keyword.
- Help output can show subgroups, parameters, authentication options, and examples.
- Microsoft Learn also provides command reference pages, samples, tutorials, and quickstarts.

---

### Output Formats

- Azure CLI uses **JSON** as the default output format.
- Other output formats include table, TSV, YAML, and colorized JSON.
- Output can be changed per command or configured as a default setting.
- Choosing the right output format makes results easier to read or process in scripts.

---

### Global Arguments

- Common arguments can be used with many Azure CLI commands.
- Help arguments display command guidance and examples.
- Output and query arguments control how command results are displayed or filtered.
- Debug, verbose, subscription, and error-only options help with troubleshooting and scripting.

---

### Interactive Mode

- Azure CLI includes an **interactive mode** for a more guided command-line experience.
- Interactive mode provides inline help and command suggestions.
- It can help new users discover commands and parameters more easily.
- A VS Code extension can provide similar autocomplete and hover-tip features.

---

### Scripting and Automation

- Azure CLI commands can be combined into scripts for repeatable deployments.
- Scripts can create, configure, update, or delete Azure resources consistently.
- Azure CLI examples are commonly written for Bash, but many one-line commands work across shells.
- Multiline scripts may need adjustment between Bash, PowerShell, and Windows Command Prompt.

---

### Best Practices

- Use Azure Cloud Shell when you want a quick browser-based CLI environment.
- Use local installation when you need CLI access from your own terminal or automation workstation.
- Always verify the active subscription before creating or deleting resources.
- Use help, output formatting, and queries to make Azure CLI easier to learn and safer to automate.

---

### Resources

- [What is the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/what-is-azure-cli)
- [Get started with Azure CLI](https://learn.microsoft.com/en-us/cli/azure/get-started-with-azure-cli)