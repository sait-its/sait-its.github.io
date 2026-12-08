## Virtualization Fundamentals

### Introduction to Microsoft Azure

---

### Topics

- What is Microsoft Azure
- Azure Virtual Machines
- Azure Resource Manager
- Azure Roles

---

### History of Microsoft Azure

- **Microsoft Azure** is Microsoft’s cloud computing platform for building, managing, and delivering applications and services.
- It was originally introduced in 2008 as Project Red Dog and officially launched in 2010 as Windows Azure.
- In 2014, Windows Azure was renamed Microsoft Azure.

---

### Microsoft Azure

- Azure supports multiple programming languages, tools, frameworks, and both Microsoft and third-party technologies.
- It uses large-scale virtualization across Microsoft data centres worldwide.
- Azure offers more than 600 cloud services, covering computing, storage, networking, AI, databases, analytics, and more.
- Its compute services include virtual machines, App Services, Web Apps, and Azure Kubernetes Service.

---

### Microsoft Azure

- Azure provides storage services such as Blob Storage, Table Storage, Queue Storage, and File Storage.
- Azure includes identity services through Microsoft Entra ID, formerly known as Azure Active Directory.
- Azure supports data and analytics tools such as Azure SQL Database, Cosmos DB, Azure Synapse Analytics, and Azure Data Factory.
- Azure AI provides machine learning, cognitive services, and tools for building generative AI applications.
- Azure also supports specialized areas such as IoT, serverless computing, blockchain, content delivery, and quantum computing.

---

### Azure VM Overview

- **Azure Virtual Machines** are on-demand computing resources that let users create and run virtual servers in the cloud.
- Azure VMs support both Windows and Linux operating systems for different application and workload needs.
- Azure VMs help organizations avoid buying and maintaining physical server hardware.
- Azure VMs can be created, resized, stopped, or deleted as business needs change.

---

### When to Use Azure VMs

- **Development and test:** Azure virtual machines offer a quick and easy way to create a computer with specific configurations required to code and test an application.
- **Applications in the cloud:** Because demand for your application can fluctuate, it might make economic sense to run it on a virtual machine in Azure. You pay for extra virtual machines when you need them and shut them down when you don’t.
- **Extended datacentre:** Virtual machines in an Azure virtual network can easily be connected to your organization’s network.

---

### Azure VM Design Considerations

- Aspects of a virtual machine are important to think about before you start:
  - The names of your resources
  - The location where the resources are stored
  - The size of the virtual machine
  - The maximum number of virtual machines that can be created
  - The operating system that the virtual machine runs
  - The configuration of the virtual machine after it starts
  - The related resources that the virtual machine needs

---

### Parts of an Azure VM

- Virtual network
- A virtual Network Interface Card (NIC)
- A private IP address and sometimes a public IP address
- Network security group (NSG)
- OS Disk and possibly separate disks for data
- In some cases, a license for the OS

---

### Locations

- Azure resources can be created in multiple geographic regions around the world.
- When creating a virtual machine, the Azure region is usually referred to as the VM’s location.
- A VM’s location determines where its virtual hard disks are stored.
- Available Azure locations can be selected directly in the Azure portal when creating a VM.
- Available locations can also be listed using Azure PowerShell, REST API, or Azure CLI.

---

### Availability

- **Availability Zones** are physically separated zones within the same Azure region.
- Deploying two or more VM instances across two or more Availability Zones provides at least 99.99% VM connectivity.
- **Virtual Machine Scale Sets** help manage groups of load-balanced VMs that can scale automatically based on demand or schedule.

---

### Sizes, Pricing and Quotas

- VM size should be chosen based on the workload you want to run.
- VM size affects processing power, memory, storage capacity, and network bandwidth.
- Azure charges for VMs based on size, operating system, and minutes used.
- Storage is billed separately from the virtual machine.
- Azure supports scaling across multiple VMs, but deployments may be limited by subscription quotas or regional capacity.

---

### What is Azure Resource Manager?

- **Azure Resource Manager** is the deployment and management service for Azure.
- It provides a management layer that helps you to create, update, and delete resources in your Azure account.
- You use management features like access control, locks, and tags to secure and organize your resources after deployment.


---

### Azure Resource Manager

![azure-resource-mgr](./intro-to-azure.assets/azure-resource-mgr.webp)

---

### Azure Resource Manager Terminology

- **Resource:** A manageable Azure item, such as a VM, storage account, database, or virtual network.
- **Resource group:** A container for related Azure resources managed together.
- **Resource provider:** An Azure service that supplies resource types, such as `Microsoft.Compute` or `Microsoft.Storage`.
- **Declarative syntax:** A way to define what to create without listing each command step.
- For more Azure terminology definitions, see Azure fundamental concepts.

---

### Benefits of Using Resource Manager

- Manage your infrastructure through declarative templates rather than scripts.
- Deploy, manage, and monitor all the resources for your solution as a group, rather than handling these resources individually.
- Redeploy your solution throughout the development lifecycle and have confidence your resources are deployed in a consistent state.

---

### Benefits of Using Resource Manager

- Define the dependencies between resources so they're deployed in the correct order.
- Apply access control to all services because Azure role-based access control (Azure **RBAC**) is natively integrated into the management platform.
- Apply tags to resources to logically organize all the resources in your subscription.
- Clarify your organization's billing by viewing costs for a group of resources that share the same tag.

---

### What is a Resource Group?

- A **resource group** is a container that you use to manage related resources for an Azure solution.
- Using a resource group can help you to coordinate changes between resources that are related.
- For example, you can deploy an update to the resource group and have confidence that the resources are updated in a coordinated operation.
- Or, when you're finished with the solution, you can delete the resource group and know that all of the resources are deleted.

---

### Azure Roles

- Azure end-users (or standard users) use and consume deployed cloud services, while admin roles are privileged identities responsible for managing, configuring, and securing the Azure environment.
- Microsoft Azure separates permissions into **Azure Roles** for cloud resources and **Entra ID Roles** for identity and access management.

---

### Azure Roles

- **Azure Roles**, also called **Azure RBAC roles**, control access to infrastructure such as virtual machines, databases, storage, and networks.
- Azure RBAC roles can be assigned at different scopes, including management groups, subscriptions, resource groups, or individual resources.
- **Reader** access allows users to view resources and metrics without making changes.
- **Contributor** access allows users to create, manage, and delete resources but not assign permissions to others.
- **Owner** access provides full resource management rights, including the ability to grant or revoke user access.

---

### Resources

- [Azure architecture and services](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/)
- [Azure VM](https://learn.microsoft.com/en-us/azure/virtual-machines/)
- [Azure Resource Manager](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles)