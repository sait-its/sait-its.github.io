## Virtualization Fundamentals

### Azure High Availability and Scalability

---

### Topics

- What is High Availability
- High Availability vs. Fault Tolerance
- Azure Regions
- Availability Zones
- Azure VM Availability Options
- Virtual Machine Scale Sets
- Load Balancing
- Storage Redundancy
- Disaster Recovery

---

### What is High Availability?

- **High availability** is a quality of computing infrastructure that allows it to continue functioning, even when some of its components fail. This is important for mission-critical systems that cannot tolerate interruption in service, and any downtime can cause damage or result in financial loss.
- Highly available systems guarantee a certain percentage of uptime—for example, a system that has 99.9% uptime will be down only 0.1% of the time—0.365 days or 8.76 hours per year. The number of “nines” is commonly used to indicate the degree of high availability. For example, “five nines” indicates a system that is up 99.999% of the time.

---

### What is High Availability?

- High availability keeps applications running when failures happen.
- Azure supports availability through regions, zones, scale sets, load balancing, storage redundancy, and disaster recovery.
- The goal is to reduce downtime, not necessarily eliminate it completely.
- High availability should be designed into the application, infrastructure, and data layer.

---

### Basic Elements of High Availability

- **Redundancy**—ensuring that any elements critical to system operations have an additional, redundant component that can take over in case of failure.
- **Monitoring**—collecting data from a running system and detecting when a component fails or stops responding.
- **Failover**—a mechanism that can switch automatically from the currently active component to a redundant component, if monitoring shows a failure of the active component.

---

### Components Enabling High Availability

- **Data backup and recovery:** a system that automatically backs up data to a secondary location, and recovers back to the source. This can be used to set up redundancy and failover.
- **Load balancing:** a load balancer manages traffic, routing it between more than one system that can serve that traffic. The load balancer can be aware that one of the target systems has failed, and redirect traffic to another available system, thus implementing monitoring and failover.

---

### Components Enabling High Availability

![image-20261207124356433](./azure-ha-scale.assets/image-20261207124356433.png)

---

### Components Enabling High Availability

- **Clustering:** a cluster contains several nodes that serve a similar purpose, and users typically access and view the entire cluster as one unit. Each node in the cluster can potentially failover to another node if failure occurs. By setting up replication within the cluster, you can create redundancy between cluster nodes.

  ![image-20261207124414678](./azure-ha-scale.assets/image-20261207124414678.png)

---

### High Availability vs. Fault Tolerance

- **High availability** allows a short interruption while services recover quickly.
- **Fault tolerance** aims for no service interruption but usually requires higher cost and specialized redundancy.
- High availability is often more practical for cloud workloads because it balances uptime, cost, and complexity.
- Many systems can tolerate brief downtime if recovery is fast and predictable.

---

### Azure Regions

- An **Azure region** is a set of datacenters connected by low-latency, high-capacity networking.
- Regions are located inside geographies, which can help meet data residency requirements.
- Region choice affects latency, service availability, compliance, and resiliency options.
- Azure provides more than 70 regions globally at the time of writing.

---

### Choosing a Region

- Choose regions close to users to reduce network latency.
- Select regions that support availability zones when fault isolation is important.
- Consider data residency requirements before placing workloads in a region.
- Multi-region designs can improve disaster recovery but may increase latency and complexity.

---

### Availability Zones

- **Availability zones** are physically separate datacenter groups inside an Azure region.
- Each zone has independent power, cooling, and networking.
- Zones protect workloads from datacenter-level or zone-level failures.
- Many Azure regions provide three availability zones.

---

### Zonal vs. Zone-Redundant Resources

- A **zonal resource** is deployed into one specific availability zone.
- A **zone-redundant resource** is distributed or replicated across multiple zones.
- Zone-redundant services can continue operating if one zone fails.
- Some services handle zone redundancy automatically, while others require configuration.

---

### Azure VM Availability Options

- Azure VMs can use **availability zones** to protect against datacenter failure.
- **Availability sets** group VMs so Azure can distribute them across fault and update domains.
- **Scale sets** create and manage multiple load-balanced VM instances.
- **Load balancers** help distribute traffic across healthy VM instances.

---

### Availability Sets

- **Availability sets** are logical groupings of VMs designed for redundancy.
- They help Azure understand that VMs belong to the same application tier.
- Microsoft recommends two or more VMs in an availability set for highly available applications.
- Availability sets are useful when zone-based deployment is not required or not available.

---

### Virtual Machine Scale Sets

- **Virtual Machine Scale Sets** manage groups of load-balanced VM instances.
- Scale sets can automatically increase or decrease VM instances based on demand or schedule.
- They help maintain consistent VM configuration across many instances.
- They improve availability by distributing VMs across availability zones or fault domains.

---

### Scaling for Performance and Availability

- **Scaling out** adds more VM instances to handle higher demand.
- **Scaling in** removes unnecessary instances when demand decreases.
- **Autoscale** helps control cost while maintaining acceptable performance.
- Scale sets are useful for web apps, APIs, batch processing, and other distributed workloads.

---

### Load Balancing

- **Load balancers** distribute user traffic across multiple VM instances.
- If one VM fails, traffic can be directed to another healthy instance.
- **Azure Load Balancer** supports Layer 4 traffic distribution.
- **Application Gateway** supports more advanced Layer 7 routing and TLS termination.

---

### Storage Redundancy

- **Azure Storage** stores multiple copies of data to protect against hardware, network, power, and regional failures.
- Storage redundancy options involve tradeoffs between cost, availability, and disaster recovery.
- Some redundancy options replicate data within one region, while others replicate to another region.
- Storage design is important because VM availability also depends on data availability.

---

### Disaster Recovery with Azure Site Recovery

- High availability handles local or zone-level failures, while disaster recovery prepares for larger outages.
- **Azure Site Recovery** can replicate workloads from a primary location to a secondary location.
- During an outage, workloads can fail over to the secondary location.
- After the primary location is restored, workloads can fail back.

---

### High Availability Design Checklist

- Define availability requirements before choosing architecture.
- Add redundancy for critical compute, network, and data components.
- Use monitoring to detect failures quickly.
- Use failover mechanisms so traffic or workloads can move to healthy resources.
- Test recovery processes before relying on them in production.

---

### Key Takeaways

- Azure high availability depends on using multiple layers of protection.
- Regions provide geographic placement, while availability zones provide local fault isolation.
- Scale sets and load balancers help applications stay available during VM failures or demand spikes.
- Disaster recovery planning is still required for major regional failures.
- The best design balances uptime, cost, complexity, latency, and business requirements.

---

### Resources

- https://www.netapp.com/blog/azure-high-availability-basic-concepts-and-a-checklist/
- https://learn.microsoft.com/en-us/azure/reliability/regions-overview
- https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview
- https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview
