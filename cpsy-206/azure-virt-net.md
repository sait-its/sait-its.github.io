## Virtualization Fundamentals

### Azure Virtual Network

---

### Topics

- What is Azure Virtual Network
- Why Use Azure Virtual Network
- Azure Virtual Network Connectivity
- Integration with Azure Services
- Limits and Pricing

---

### What is Azure Virtual Network

- **Azure Virtual Network** provides the fundamental building block for your private network in Azure.
- This service enables Azure resources like virtual machines (VMs) to securely communicate with each other, the internet, and on-premises networks.
- Virtual networks deliver the scale, availability, and isolation benefits of Azure infrastructure while maintaining the familiar networking concepts you use in traditional datacenters.


---

### Azure Virtual Network

![azure-virt-net](./azure-virt-net.assets/azure-virt-net.webp)

---

### Why Use Azure Virtual Network?

- Connect Azure resources to the internet.
- Enable communication between Azure resources.
- Connect Azure resources with on-premises networks.
- Filter and route network traffic.
- Integrate privately with Azure services.

---

### Internet Connectivity

- Resources in a virtual network can communicate outbound to the internet by default.
- Public IP addresses can allow inbound access to selected resources.
- NAT Gateway and public load balancers can manage outbound connectivity.
- Inbound access should be carefully controlled for security.

---

### Communication Between Azure Resources

- Virtual networks allow VMs and other Azure services to communicate privately.
- Resources such as AKS, VM Scale Sets, and App Service Environments can be deployed into virtual networks.
- **Service endpoints** extend a virtual network’s private address space to supported Azure services.
- **Virtual network peering** connects separate virtual networks for private communication.

---

### Connecting to On-Premises Networks

- **Point-to-site VPN** connects an individual computer to an Azure virtual network.
- **Site-to-site VPN** connects an on-premises network to Azure through an encrypted tunnel.
- **ExpressRoute** provides a private connection between an organization’s network and Azure.
- Hybrid connectivity helps extend existing datacenter networks into the cloud.

---

### Filtering Network Traffic

- **Network security groups** filter inbound and outbound traffic.
- Security rules can use source, destination, port, and protocol.
- **Application security groups** help organize traffic rules by application role.
- **Network virtual appliances** can provide advanced functions such as firewalling or WAN optimization.

---

### Routing Network Traffic

- Azure automatically routes traffic between subnets, connected virtual networks, on-premises networks, and the internet.
- **Route tables** can override default Azure routes.
- Custom routes can direct traffic through firewalls or virtual appliances.
- **BGP routes** can be shared through VPN Gateway or ExpressRoute connections.

---

### Integration with Azure Services

- Azure services can be integrated with virtual networks for private access.
- Some services can be deployed directly into a virtual network.
- **Azure Private Link** provides private access to specific service instances.
- **Service endpoints** secure supported service resources to a virtual network.

---

### Virtual Networks and Availability Zones

- Virtual networks and subnets span all availability zones within a region.
- You do not need separate virtual networks for each availability zone.
- Zonal resources, such as zonal VMs, can use the same regional virtual network.
- This simplifies network design for highly available deployments.

---

### Limits and Pricing

- Azure networking has limits on the number of resources that can be deployed.
- Some networking limits can be increased when needed.
- Azure Virtual Network itself has no direct charge.
- Standard charges still apply for related resources such as VMs, public IPs, gateways, and other services.

---

### Resources

- [What is Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)