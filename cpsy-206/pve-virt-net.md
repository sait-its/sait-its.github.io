## Virtualization Fundamentals

### Proxmox Virtual Networking

---

### Topics

- Proxmox Networking Stack
- Default Bridged Networking
- Interface Naming
- VLANs
- NIC Bonding
- Routed Networking
- NAT
- SDN

---

### Proxmox Networking Overview

- Proxmox VE networking is built on the standard Linux network stack, which means it uses familiar Linux concepts such as interfaces, bridges, bonds, VLANs, routing, and firewall rules.
- A Proxmox host needs networking for several purposes, including management access, VM and container traffic, storage traffic, backups, cluster communication, and migration.

---

### Proxmox Networking Overview

- The most common Proxmox network design uses **Linux bridges**, which allow virtual machines and containers to connect to the same physical network as the host.
- More advanced network designs can include VLANs for segmentation, bonding for redundancy, routed networking for hosted environments, NAT for private networks, and SDN for larger clusters.

---

### Linux Bridges

- A **Linux bridge** acts like a virtual switch inside the Proxmox host, allowing multiple virtual machines or containers to connect to the same network segment.
- Each VM connects to the bridge through a virtual network adapter, similar to plugging a physical server into a physical switch port.
- A bridge can also be connected to a physical network card, which allows guest systems to communicate with the external network.
- Proxmox commonly uses bridge names such as `vmbr0`, with `vmbr0` often serving as the default bridge for host and guest connectivity.

---

### Default Bridged Networking

- **Bridged networking** is commonly used when the Proxmox host is connected to a normal LAN where multiple devices can appear on the same network.
- In this model, virtual machines behave like independent machines on the physical network, with their own IP addresses, MAC addresses, and network services.
- This design is easy to understand because VMs can communicate with other LAN devices in the same way as physical computers or servers.
- Bridged networking works best when the upstream switch or network provider allows multiple MAC addresses behind the Proxmox host interface.

---

### Bridged Networking

![pve-bridged-net](./pve-virt-net.assets/pve-bridged-net.webp)

---

### Choosing a Network Model

- **Bridged networking** is usually the best choice for home labs, classrooms, internal datacenters, and private LANs where VMs should appear as normal network devices.
- **Routed networking** is useful when the Proxmox host must route traffic for guests, often because the network provider does not allow multiple guest MAC addresses.
- **NAT or masquerading** is useful when guest systems use private IP addresses and share the host’s external IP address for outbound connectivity.
- **VLANs and bonding** are often added to basic designs when the environment needs stronger separation, better organization, or higher network resilience.

---

### Applying Network Changes

- Proxmox network configuration can be managed through the web interface, but the underlying configuration is still based on Linux networking files.
- Network changes should be planned carefully because an incorrect management interface, bridge, gateway, or VLAN setting can disconnect administrators from the host.
- Proxmox can stage network changes before applying them, which helps reduce the risk of immediately breaking a working network configuration.
- In production environments, administrators should test changes during maintenance windows and keep out-of-band or console access available as a recovery option.

---

### Interface Naming

- Physical network interfaces in Proxmox often use predictable Linux names such as `eno1`, `ens18`, or `enp3s0`, depending on the hardware and driver.
- Linux bridges commonly use names such as `vmbr0` or `vmbr1`, and these bridges become the connection points for virtual machine network adapters.
- Bonded interfaces commonly use names such as `bond0`, and they combine multiple physical network ports into one logical connection.
- VLAN interfaces often include the VLAN number in the name, such as `eno1.50` or `bond0.30`, making the network purpose easier to identify.

---

### VLANs

- **VLANs** partition a physical network into multiple logical networks, isolating different traffic types across shared cables and switches.
- Each VLAN uses a tag number, and switches, Proxmox bridges, and guest network adapters must be configured consistently for VLAN traffic to work correctly.
- VLANs are useful for separating management traffic, storage traffic, backup traffic, student networks, production workloads, and test environments.
- **VLAN-aware bridges** allow a single bridge to carry multiple VLANs, which can simplify configuration when many isolated networks need to share the same physical uplink.

---

### VLAN Use Cases

- In a classroom or lab environment, VLANs can separate instructor systems, student systems, administrative systems, and isolated practice networks.
- In a production environment, VLANs can separate public-facing services from database servers, backup systems, and management interfaces.
- VLANs reduce unnecessary network exposure by ensuring that systems only share a Layer 2 network with devices that actually need to communicate.
- The physical switch ports connected to the Proxmox host must be configured to allow the required VLANs, otherwise guest traffic may not reach the correct network.

---

### Network Bonding

- **Network bonding** combines multiple physical network interfaces into one logical interface, which can improve redundancy and sometimes increase available bandwidth.
- In redundancy-focused designs, a bond can keep the host connected if one cable, switch port, or network adapter fails.
- Some bonding modes require support from the physical switch, especially link aggregation modes such as LACP.
- Bonding is often used for important traffic types such as management, storage, migration, or guest networks where network failure would cause service disruption.

---

### Network Bonding

![pve-net-bonding](./pve-virt-net.assets/pve-net-bonding.webp)

---

### Routed Networking

- **Routed networking** places the Proxmox host in the path between guest systems and the external network, so the host forwards traffic instead of simply bridging it.
- This design is common in hosted or provider environments where the upstream network only permits one MAC address on the physical interface.
- Guests can use routed IP addresses behind the Proxmox host, while the host handles the routing decisions needed to reach external networks.
- Routed networking requires careful planning of IP addressing, gateways, firewall rules, and return routes so traffic can flow correctly in both directions.

---

### NAT / Masquerading

- **NAT** allows guest systems with private IP addresses to access external networks by sharing the Proxmox host’s external IP address.
- Outbound traffic from the guest appears to come from the host, which is useful when only one public IP address is available.
- Incoming access to guest services usually requires port forwarding, because external systems cannot directly reach private guest IP addresses.
- NAT is helpful for labs, test environments, and small deployments, but it can add complexity when hosting services that need inbound public access.

---

### Software Defined Networking

- **Proxmox Software Defined Networking**, or **SDN**, provides a more centralized way to manage virtual networks across larger or clustered environments.
- SDN can separate guest networks using zones, virtual networks, and subnets, giving administrators more structured control over network design.
- SDN is useful when the environment needs multi-tenant separation, consistent cluster-wide networks, or more advanced overlay networking.
- For small single-node environments, traditional bridges and VLANs may be enough, while SDN becomes more valuable as network complexity grows.

---

### Best Practices

- Keep management access stable and simple, because losing access to the Proxmox host can make network troubleshooting much harder.
- Separate management, storage, backup, migration, and guest traffic when possible, using VLANs, bridges, or physical interfaces based on the environment.
- Use bonding when the environment needs network redundancy, especially for critical host access, storage networks, or clustered deployments.
- Document bridge names, VLAN IDs, IP ranges, gateways, switch ports, and firewall rules so future changes can be made safely and consistently.

---

### Key Takeaways

- Proxmox networking is based on standard Linux networking, so understanding bridges, bonds, VLANs, routing, and NAT is essential for good design.
- Linux bridges are the foundation of most Proxmox guest networking because they connect virtual machines and containers to physical or virtual networks.
- VLANs provide traffic separation, bonding provides redundancy, routing supports provider-style networks, and NAT supports private networks with shared external access.
- The best Proxmox network design depends on the environment, including whether it is a home lab, classroom, datacenter, hosted server, or production cluster.

---

### Resources

- [Proxmox Host System Administration](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#sysadmin_network_configuration)