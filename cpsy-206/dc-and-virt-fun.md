## Virtualization Fundamentals

### Data Centres & Virtualization Fundamentals

---

### Topics

- What is Virtualization
- About Virtual Machines
- Hypervisors
- Why Virtualize
- Data Centres
- Cloud Computing
- Hybrid Model

---

### What Is Virtualization

- Virtualization is the process of creating a software-based representation of something physical, such as a server, desktop, network, or storage device.
- Virtualization is the single most effective way to reduce IT expenses while boosting efficiency and agility for all business sizes.

---

### What is Virtualization

![what-is-virt](./dc-and-virt-fun.assets/what-is-virt.webp)

---

### About Virtual Machines

- A **virtual machine (VM)** is a software representation of a physical computer and its components. The virtualization software converts the physical machine and its components into files.
- **Virtual Machine Components:**
  - Guest operating system (and applications)
  - Virtual resources, such as:
    - CPU and memory
    - Network adapters
    - Disks and controllers


---

### The Hypervisor

- A **hypervisor** (aka Virtual Machine Monitor) is the software layer that enables virtualization by allowing multiple VMs to share one physical host.
- **Resource management:** The hypervisor allocates physical resources (CPU, RAM, storage, network) to each VM and keeps them isolated to prevent interference.

---

### Type 1 vs Type 2 Hypervisors

- **Type 1 (Bare-metal) Hypervisors:** Run directly on physical hardware (no underlying OS); typically used in enterprise data centres and cloud providers for maximum performance & isolation.
- **Type 2 (Hosted) Hypervisors:** Run as software on top of a host operating system; common for desktop or developer use (e.g., on personal computers).
- **Key differences:** Performance & efficiency (Type 1 is faster, no host OS overhead) vs. ease of use (Type 2 is simpler to set up and use on existing OS).

---

### Why Virtualize?

- **Maximize hardware use:** Virtualization was developed to let one server do the job of many by hosting multiple workloads, boosting utilization & reducing costs.
- **Agility & scalability:** New virtual machines can be provisioned in minutes, enabling faster development & easy scaling without new physical hardware.
- **Improved resilience:** VMs can be migrated or cloned quickly; recovery from hardware failures is faster (minutes to restore a VM) vs. replacing entire servers.
- **Simplified management:** Centralized tools allow managing multiple VMs centrally, reducing admin workload and improving consistency across systems.

---

### Virtualization Use Cases

- **Server consolidation:** Combine many underused physical servers into fewer hosts with VMs, cutting hardware costs & power usage.
- **Dev/Test environments:** Quickly deploy isolated VMs for software development & testing, then remove or revert via snapshots without affecting production systems.
- **Disaster recovery:** Keep VM backups/snapshots; rapidly restore or migrate VMs to alternate hardware or cloud in case of failures, minimizing downtime.

---

### Virtualization Use Cases

- **Business agility:** Provision new applications or services faster by spinning up VMs on demand, supporting scalable growth and flexible workloads.
- **Legacy system support:** Maintain older OS or special applications in VMs, avoiding compatibility issues on modern hardware.

---

### Virtualization in IT Industry

- Most enterprises use virtualized servers to run critical applications in their data centres, improving uptime and manageability.
- Public cloud services rely on large-scale hypervisors to offer virtual servers (“cloud instances”) to customers globally on demand.
- Small businesses use virtualization for cost-effective infrastructure, e.g., hosting multiple business services on one physical server instead of many.
- Organizations and schools use virtual machines for training, labs, and development environments due to easy reset and isolation.

---

### Data Centres

- A **data centre** is a facility housing computer systems & related components (servers, storage, networking gear) in a controlled environment.
- Ensures reliable, secure operations: redundant power, cooling & physical security protect equipment and data.
- Data centres support scalable computing for organizations, from on-campus server rooms to large cloud provider facilities.
- If you want to see what they look like inside, look up ["data center tour" on YouTube](https://www.youtube.com/results?search_query=data+center+tour).

---

### Virtualization in Data Centres

- Modern data centres use virtualization to run multiple VMs on a single server, which maximizes resource use and improves flexibility.
- The hypervisor’s abstraction allows dynamic allocation of CPU, memory & storage among VMs based on demand.
- Virtualization is the core technology providing on-demand virtual servers at scale.

---

### Challenges of Traditional Data Centres

- **Underutilized servers:** Many physical servers run at low capacity when dedicated to single applications, wasting hardware resources.
- **High costs:** Maintaining many servers raises capital & operating expenses (hardware, energy, cooling, space).
- **Inflexibility:** Scaling up requires buying & installing new physical machines, slowing down deployment of new services.
- **Inefficiencies:** Physical infrastructure can be complex to manage, with downtime and manual maintenance impacting productivity.

---

### Cloud Computing

- Cloud computing addresses this waste by pooling computing resources and sharing them across many users and applications.
- Organizations can access servers, storage, and applications on demand without buying and maintaining their own physical infrastructure.
- This shift improves resource utilization, reduces costs, and makes it easier to scale services quickly when demand changes.

---

### Why On-Prem Data Centres Still Matter

- Sensitive data (e.g., personal, financial, healthcare, or regulated data) may need to stay on-premises to meet privacy laws, data residency requirements, or organizational security policies.
- On-prem DCs give organizations full control over where data is stored, who can access it, and how it is secured.
- On-prem systems can offer lower latency for applications that must integrate closely with local networks, devices, or users.

---

### Hybrid Model – On-Prem & Public Cloud

- A **hybrid cloud model** combines an organization’s own on-premises infrastructure with public cloud services.
- Sensitive or critical workloads can remain on-premises, while less sensitive or scalable workloads run in the public cloud.
- This approach gives organizations more flexibility, allowing them to balance security, control, cost, and performance.
- Hybrid cloud also supports gradual cloud adoption, so businesses can modernize systems without moving everything at once.

---

### Key Takeaways

- **Virtualization** creates software-based representations of physical resources (servers, storage, networks, desktops), reducing IT costs while improving efficiency and agility.
- A **virtual machine (VM)** packages a guest OS and virtualized hardware into files, managed and isolated by a **hypervisor**.
- **Type 1 (bare-metal) hypervisors** run directly on hardware for enterprise and cloud performance, while **Type 2 (hosted) hypervisors** run on a host OS for desktop and developer convenience.
- Virtualization enables server consolidation, rapid provisioning, isolated dev/test environments, faster disaster recovery, and legacy system support.

---

### Key Takeaways

- **DCs** provide reliable, secure facilities for IT infrastructure, and virtualization helps overcome traditional challenges like underutilized servers, high costs, and slow scaling.
- **Cloud computing** builds on virtualization to deliver pooled, on-demand resources that scale quickly and reduce hardware waste.
- **On-premises data centres** remain essential for sensitive or regulated data, full administrative control, and low-latency local workloads.
- A **hybrid model** combines on-premises infrastructure with public cloud services, allowing organizations to balance security, control, scalability, and cost.