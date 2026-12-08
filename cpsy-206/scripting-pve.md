## Virtualization Fundamentals

### Scripting Proxmox

---

### Topics

- Proxmox Scripting Overview
- Why Scripting Proxmox Tasks
- Using `qm` for VM Automation
- Using `pvesh` for API-Based Automation

---

### Proxmox Scripting Overview

- Proxmox scripting automates repeated VM tasks such as deployment, reporting, monitoring, and cleanup.
- Scripts help administrators standardize workflows and reduce manual errors.
- `qm` manages QEMU/KVM virtual machines, while `pvesh` provides shell access to the Proxmox VE API.
- Scripting is useful for labs, automation practice, and real administrator workflows.

---

### Why Script Proxmox Tasks?

- Scripts make VM lifecycle tasks repeatable and easier to demonstrate.
- Variables allow VM IDs, names, templates, and storage settings to be reused safely.
- Comments help explain each major step for troubleshooting and learning.
- Scripts can support deployment, configuration reporting, monitoring, and guest inspection.

---

### Using `qm` for VM Automation

- `qm` is the main tool for managing QEMU/KVM virtual machines in Proxmox.
- It can create, modify, configure, start, stop, clone, and migrate VMs.
- It is useful when automating VM deployment from templates.
- Proxmox documentation describes `qm` as the command-line tool for VM operations.

---

### Deploying a VM from a Template

- A deployment script can clone a VM from a prepared template.
- The script should apply a clear VM name and VMID that follow the lab naming convention.
- After cloning, the script can start the new VM automatically.
- The result should be verified in the Proxmox web interface.

---

### VM Configuration Reporting

- A reporting script can collect VM configuration details into a text file.
- The report should identify CPU, memory, storage devices, and virtual network settings.
- It should also include the VM’s current running status.
- Configuration reports help administrators document and verify deployed VMs.

---

### Using `pvesh` for API-Based Automation

- `pvesh` provides direct shell access to the Proxmox VE API.
- It can query and manage nodes, VMs, storage, and configuration settings.
- It is useful for exploring API paths and retrieving structured status information.
- Proxmox documentation notes that `pvesh` invokes API functions directly without using the REST/HTTPS server.

---

### Real-Time VM Status Monitoring

- VM status can be queried from the Proxmox host using API-based commands.
- Refreshing status output every few seconds provides near real-time resource visibility.
- This helps administrators observe CPU, memory, disk, network, and runtime state.
- Real-time monitoring supports troubleshooting and confirms that the VM is operating correctly.

---

### QEMU Guest Agent Purpose

- The **QEMU Guest Agent** improves communication between the Proxmox host and the guest operating system.
- It can provide IP addresses, operating system details, file system information, and guest status.
- It can also support cleaner shutdowns and better backup coordination.
- It plays a similar role to VMware Tools in VMware environments.

---

### Enabling In-Guest Monitoring

- The guest agent must be installed and running inside the VM.
- Proxmox must also have the QEMU Guest Agent option enabled for the VM.
- Once working, the VM’s IP addresses should appear on the Proxmox Summary page.
- If IP information is missing, both the guest service and Proxmox VM option should be checked.

---

### Collecting Guest Details from the Host

- After the guest agent is working, the Proxmox host can retrieve in-guest details.
- Useful details include the guest operating system and file system information.
- This allows administrators to inspect VM internals without logging directly into the VM.
- Guest-agent reporting improves visibility for automation, monitoring, and troubleshooting.

---

### Key Takeaways

- Proxmox scripting supports repeatable VM deployment, reporting, monitoring, and cleanup.
- `qm` is best suited for VM lifecycle actions, while `pvesh` is useful for API-style queries.
- QEMU Guest Agent adds deeper in-guest visibility from the Proxmox host.
- Good scripts use variables, comments, clear naming, verification steps, and safe cleanup.

---

### Resources

- [Managing Virtual Machines with qm](https://pve.proxmox.com/pve-docs/chapter-qm.html#_managing_virtual_machines_with_span_class_monospaced_qm_span)
- [**pvesh** - Shell interface for the Proxmox VE API](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#_strong_pvesh_strong_shell_interface_for_the_proxmox_ve_api)
- https://pve.proxmox.com/pve-docs/pvesh.1.html
- https://linuxcommandlibrary.com/man/pvesh