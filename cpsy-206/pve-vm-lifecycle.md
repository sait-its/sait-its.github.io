## Virtualization Fundamentals

### Proxmox VM Lifecycle Management

---

### Topics

- What is VM Lifecycle Management
- Provisioning & Creation
- Operations & Day-2 Management
- High Availability & Migration
- Decommissioning & Cleanup
- Infrastructure-as-Code (IaC) Integration

---

### What is VM Lifecycle Management

- **Virtual Machine (VM) Lifecycle Management** is the systematic process of tracking, automating, and governing a virtual machine from its initial request and provisioning, through its active operational life, up to its final decommissioning.
  - Provisioning and Deployment
  - Operations and Configuration (Day-2 Operations)
  - High Availability (HA) & Migration
  - Decommissioning and Cleanup
- It prevents resource waste and security vulnerabilities by ensuring VMs are treated as dynamic, temporary resources.

---

### Proxmox VM Lifecycle Management

- **Proxmox Virtual Environment (VE)** offers robust, API-driven Virtual Machine (VM) lifecycle management natively.
- You can oversee the entire lifecycle—from template deployment and day-2 operations to live migration and decommissioning—via the built-in GUI, the CLI (`qm` commands), or infrastructure-as-code (IaC) tools.

---

### Provisioning and Deployment

- **Provisioning** is the process of preparing a new VM with the correct operating system, compute resources, storage, network access, and security settings.
- Instead of repeatedly installing operating systems from scratch, administrators can use standardized base images and templates to create new VMs faster.
- Good provisioning decisions should consider the VM’s purpose, expected workload, storage requirements, network placement, and future growth.
- Consistent provisioning reduces configuration drift because new VMs begin from a known and controlled starting point.

---

### Building a Base VM

- A **base VM** is usually created as a clean reference system that includes the operating system, updates, drivers, guest tools, and baseline configuration.
- The base VM should be customized carefully because every future clone or template-derived VM may inherit its configuration.
- Administrators should remove temporary files, machine-specific settings, and unnecessary credentials before turning a base VM into a reusable source.
- A well-prepared base VM saves time later because it becomes the foundation for repeatable and predictable deployments.

---

### Templates in the VM Lifecycle

- A **template** is a reusable source image that allows administrators to deploy new VMs without rebuilding the same operating system repeatedly.
- Templates are useful for standardizing common workloads, such as Linux servers, Windows servers, lab machines, or application-specific images.
- Once a VM is converted into a template, it is treated as a deployment source rather than a normal running VM.
- Template-based provisioning supports faster onboarding of new services and reduces the chance of inconsistent manual installation steps.

---

### Cloud-Init for First-Boot Customization

- **Cloud-Init** allows a cloned VM to receive identity, user, network, SSH, and startup configuration during its first boot.
- This makes templates more flexible because each new VM can receive unique settings while still coming from the same base image.
- Cloud-Init is especially useful when creating many Linux VMs that need different hostnames, IP settings, user accounts, or access keys.
- In lifecycle management, Cloud-Init bridges the gap between standardized templates and individualized production-ready VMs.

---

### Copy and Clone Concepts

- **Cloning** creates a new VM from an existing VM or template, allowing administrators to reproduce a working configuration quickly.
- Proxmox supports creating a copy of a virtual machine or template, and clone settings can include items such as name, target storage, target node, and resource pool.
- Cloning is commonly used for labs, testing, repeatable server deployments, and rapid recovery scenarios.
- The clone strategy should match the purpose of the VM, because temporary lab machines and long-term production systems have different storage and independence requirements.

---

### Full Clones

- A **full clone** creates an independent copy of the source VM or template, including its virtual disks.
- Full clones are better suited for production or long-term workloads because they do not depend on the original template disk after creation.
- This approach usually consumes more storage space, but it provides stronger separation between the new VM and its source.
- Full clones are useful when the VM will have a long lifecycle, unique updates, or independent backup and recovery requirements.

---

### Linked Clones

- A **linked clone** depends on a shared base image from the template, which allows the new VM to be created quickly and with less storage usage.
- Proxmox documentation notes that normal VM clones are full copies, while template clones try to use linked clones by default when possible.
- Linked clones are useful for labs, testing environments, and short-lived workloads where speed and storage savings matter.
- Because linked clones depend on the base template, administrators should protect templates from accidental deletion or disruptive changes.

---

### Operations and Day-2 Management

- **Day-2 management** begins after the VM is created and includes routine tasks such as monitoring, patching, resizing, restarting, and troubleshooting.
- Administrators may adjust CPU, memory, storage, and network settings as workload requirements change over time.
- Some resource changes can be made while the VM is running, while others may require downtime depending on the guest operating system and configuration.
- Effective Day-2 management keeps VMs aligned with business needs instead of letting them become oversized, outdated, or poorly documented.

---

### Power and Runtime Management

- **Power management** includes starting, gracefully shutting down, rebooting, or force-stopping VMs depending on the situation.
- A graceful shutdown is preferred because it gives the guest operating system time to close applications and protect data.
- A forced stop should be treated as a last resort because it is similar to removing power from a physical machine.
- Runtime management should be supported by monitoring so administrators can identify performance issues before they become service outages.

---

### Snapshots and Change Control

- **Snapshots** capture a VM’s state at a point in time, making them useful before patches, software changes, or risky configuration updates.
- Snapshots support faster rollback during maintenance, especially when a change causes unexpected instability.
- Snapshots are best used as short-term protection, not as a replacement for proper backups.
- A strong lifecycle process includes rules for when snapshots are created, how long they are kept, and when they should be removed.

---

### Backup and Recovery

- **Backups** protect VMs from data loss, corruption, failed upgrades, accidental deletion, and larger infrastructure problems.
- Backup planning should include schedule, retention period, storage location, recovery priority, and testing procedures.
- Restoring a VM should be practiced before an emergency so administrators know how long recovery will take.
- Snapshots help with quick rollback, but backups are the long-term recovery mechanism in the VM lifecycle.

---

### High Availability and Failure Recovery

- **High availability** focuses on keeping important VMs running when a physical Proxmox node fails.
- In a clustered environment, HA can restart protected VMs on surviving nodes when the original host becomes unavailable.
- HA planning requires careful attention to cluster design, storage access, network reliability, and workload priority.
- Not every VM needs HA, so administrators should reserve HA policies for services where downtime has a meaningful business impact.

---

### Migration and Replication

- **Migration** allows administrators to move VMs between Proxmox nodes for maintenance, balancing, or hardware replacement.
- Shared storage can simplify live migration because multiple cluster nodes can access the same VM disk images.
- **Replication** can help synchronize VM data across local storage, supporting recovery options when shared storage is not used.
- Migration and replication should be tested regularly because successful movement depends on storage, networking, CPU compatibility, and cluster health.

---

### Decommissioning and Cleanup

- **Decommissioning** is the controlled retirement of a VM when it is no longer needed, replaced, or moved to another platform.
- Before deletion, administrators should confirm ownership, business approval, backup status, DNS records, DHCP leases, monitoring entries, and documentation.
- Cleanup should include removing unused disks, snapshots, temporary clones, old backups, and access rules that no longer serve a purpose.
- A clean decommissioning process reduces security risk, reclaims storage and compute resources, and keeps the Proxmox environment easier to manage.

---

### Infrastructure-as-Code Integration

- **Infrastructure-as-Code** replaces manual VM lifecycle tasks with repeatable automation, which is especially useful in large Proxmox environments.
- API-driven workflows allow servers to be deployed, configured, updated, and retired through code rather than repeated manual actions.

---

### Infrastructure-as-Code Integration

- IaC improves consistency because the desired VM state is documented in version-controlled files instead of relying on memory or manual steps.
- This approach supports faster recovery, easier scaling, and cleaner decommissioning because environments can be recreated or removed predictably.

---

### Key Takeaways

- Proxmox VM lifecycle management covers the full process from provisioning and daily operations to migration, high availability, and decommissioning.
- Templates make VM deployment faster and more consistent by providing a reusable base image for new virtual machines.
- Cloud-Init helps customize cloned VMs at first boot by applying settings such as hostnames, users, network configuration, and SSH keys.
- Full clones are best for independent, long-term workloads, while linked clones are useful for fast, storage-efficient lab or test environments.

---

### Key Takeaways

- Day-2 management includes monitoring, patching, resizing, power management, snapshots, backups, and troubleshooting.
- High availability and migration improve service continuity by allowing VMs to recover from failures or move between Proxmox nodes.
- Decommissioning should be planned carefully to remove unused VMs, disks, snapshots, DNS records, access rules, and documentation gaps.
- Infrastructure-as-Code tools make VM lifecycles more repeatable, auditable, and easier to automate.

---

### Resources

- https://pve.proxmox.com/pve-docs/
- https://bpg.sh/docs/guides/vm-lifecycle/
- [VM Lifecycle Management](https://kestra.io/resources/infrastructure/vm-lifecycle-management)