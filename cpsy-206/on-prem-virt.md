## Virtualization Fundamentals

### On-Premises Virtualization

---

### Topics

- VMware vSphere
- Proxmox Virtual Environment
- Proxmox Features
- Proxmox Management

---

### On-Prem Solutions - VMware vSphere

- **VMware vSphere** is an industry-leading enterprise virtualization platform for on-premises “private cloud” data centres. Integrates the ESXi hypervisor and vCenter management server for a complete solution.
- **ESXi Hypervisor** is VMware’s Type-1 bare-metal hypervisor.
- **vCenter Server** is a centralized management platform for vSphere. vCenter controls multiple ESXi hosts and VMs as a unified cluster, enabling advanced features like load balancing, live migration (vMotion), and high availability (HA) across servers.

---

### On-Prem Solutions

- **Nutanix AHV** offers an enterprise-grade hyperconverged private cloud platform with strong management and support.
- **OpenStack** provides a full open-source private cloud with self-service provisioning, networking, storage, and multi-tenancy.
- **Apache CloudStack** is a simpler open-source IaaS platform that can be easier to operate than OpenStack.
- **OpenNebula** is a lightweight private cloud platform suitable for KVM virtualization, edge cloud, and hybrid cloud use cases.

---

### On-Prem Solutions

- **XCP-ng with Xen Orchestra** is a strong open-source virtualization stack for organizations wanting a VMware-like alternative.
- **Red Hat OpenShift Virtualization** allows organizations to run virtual machines and containers together on a Kubernetes-based platform.
- **Harvester** is a Kubernetes-native hyperconverged infrastructure solution designed for VMs, containers, and edge environments.
- **Microsoft Azure Stack HCI / Azure Local** is a private cloud option for organizations invested in Windows Server, Hyper-V, Active Directory, and Azure services.

---

### Proxmox Virtual Environment

- **Proxmox Virtual Environment** is a complete, open-source server management platform for enterprise virtualization. It tightly integrates the KVM hypervisor and Linux Containers (LXC), software-defined storage, and networking functionality on a single platform.
- Proxmox VE offers functionality comparable to proprietary platforms (like VMware vSphere) but with no licensing costs. It’s widely used in SMEs, labs, and educational settings for practical hands-on virtualization learning.
- Based on Debian GNU/Linux with a custom Linux kernel.

---

### Kernel-based Virtual Machine (KVM)

- **KVM** is the industry-leading Linux virtualization technology for full virtualization. It's a kernel module that's merged into the mainline Linux kernel, and it runs with near-native performance on all x86 hardware with virtualization support—either Intel VT-x or AMD-V.
- With KVM you can run both Windows and Linux in virtual machines (VMs), where each VM has private, virtualized hardware: a network card, disk, graphics adapter, etc. Running several applications in VMs on a single system enables you to save power and reduce costs, while at the same time giving you the flexibility to build an agile and scalable software-defined data center that meets your business demands.

---

### Container-based virtualization

- Container-based virtualization technology is a lightweight alternative to full machine virtualization, because it shares the host system's kernel.
- **Linux Containers (LXC)** is an operating-system-level virtualization environment for running multiple, isolated Linux systems on a single Linux control host. LXC works as a userspace interface for the Linux kernel containment features. Users can easily create and manage system or application containers with a powerful API and simple tools.

---

### Proxmox Management

- To manage all tasks of your virtual data center, you can use:
  - Web-based management interface
  - Command line interface (CLI)
  - Proxmox VE mobile
  - REST API

---

### Proxmox Management - GUI

- You can do all management tasks with the integrated graphical user interface (GUI); there is no need to install a separate management tool.
- In addition to management tasks, it also provides an overview of the task history and system logs of each node. This includes running backup tasks, live migration, software-defined storage, or HA triggered activities. The multi-master tool allows you to manage your whole cluster from any node of your cluster; you don't need a dedicated manager node.

---

### Proxmox Management - CLI

- For advanced users who are used to the comfort of the Unix shell or Windows PowerShell, Proxmox VE provides a command line interface to manage all the components of your virtual environment.
- This command line interface has intelligent tab completion and full documentation in the form of UNIX man pages.

---

### Proxmox Authentication

- **Role-based administration:** You can define granular access to all objects (like VMs, storage, nodes, etc.) by using the role-based permission management system. This allows you to define privileges and helps you to control access to objects.
- **Authentication realms:** Proxmox VE supports multiple authentication sources, for example Linux PAM, an integrated Proxmox VE authentication server, LDAP, Microsoft Active Directory, and OpenID Connect.

---

### Proxmox Backup and Restore

- Backups are a basic requirement for any sensible IT environment. The Proxmox VE platform provides a fully integrated solution, using the capabilities of each storage and each guest system type.
- Backups can be easily started with the GUI or with the `vzdump` backup tool (via command line). These backups are always full backups—containing the configuration of VMs and containers, and all data.
- Backup jobs can be scheduled so that they are executed automatically on specific days and times, for selectable nodes and guest systems.

---

### Proxmox Clustering and Networking

- **Clustering:** While many people start with a single node, Proxmox Virtual Environment can scale out to a large set of clustered nodes. The cluster stack is fully integrated and ships with the default installation.
- **Linux Networking Stack:** For simple setups, Proxmox VE provides flexible network configuration options for local nodes.
- The **Software-defined Networking (SDN)** feature allows Proxmox VE to manage advanced networking configurations and multitenancy setups across Proxmox VE clusters.

---

### Proxmox Storage Options

- The Proxmox VE storage model is very flexible. VM images can either be stored on one or several local storage devices or on shared storage like NFS and SAN.
- You can configure as many storages as you like, and can use all storage technologies available for Debian GNU/Linux. The benefit of storing VMs on shared storage is the ability to live-migrate running machines without any downtime.

---

### Installing Proxmox VE

- Proxmox VE is based on Debian GNU/Linux. The install disk images (ISO files) provided by Proxmox include a complete Debian system as well as all necessary Proxmox VE packages.
- You can use Graphical or Terminal UI (better compatibility with very old and very new hardware).

  ![proxmox-ve-installer](./on-premises-virtualization.assets/proxmox-ve-installer.png)

---

### Installing Proxmox VE

![image-20261207110734948](./on-prem-virt.assets/image-20261207110734948.png)

---

### Proxmox Graphical User Interface

- Proxmox VE is simple. Everything can be done through your web browser (Latest Firefox or Google Chrome is preferred).
- Connecting to the server opens the login window, where Proxmox VE supports multiple AuthN backends (realms).

![image-20261207110758382](./on-prem-virt.assets/image-20261207110758382.png)

---

### Proxmox GUI Overview

- The Proxmox VE user interface consists of four regions:
  - **Header:** On top. Shows status information and contains buttons for most important actions.
  - **Resource Tree:** At the left side. A navigation tree where you can select specific objects.
  - **Content Panel:** Center region. Selected objects display configuration options and status here.
  - **Log Panel:** At the bottom. Displays log entries for recent tasks. You can double-click on those log entries to get more details, or to abort a running task.

---

### Proxmox GUI Overview

![image-20261207110820937](./on-prem-virt.assets/image-20261207110820937.png)

---

### Resources

- https://www.proxmox.com/en/products/proxmox-virtual-environment/features
- https://pve.proxmox.com/pve-docs/index.html
