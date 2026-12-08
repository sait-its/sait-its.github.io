## Virtualization Fundamentals

### Introduction to Cloud Computing

---

### Topics

- Cloud fundamentals
- Service Models & Shared Responsibilities
- Deployment Models
- On-Prem vs. Cloud

---

### What Is Cloud Computing?

- **Cloud computing** is a model for ubiquitous, on-demand network access to a shared pool of configurable computing resources (e.g., servers, storage, networking, software) that can be rapidly provisioned and released with minimal management effort.
- Cloud providers deliver IT resources over the Internet (“the cloud”) so that users can access technology services when needed, paying only for what they use. This offers faster innovation, flexible scaling, and cost efficiencies in operations.

---

### Cloud Infra: Physical & Virtual Layers

- **Physical data centres:** Cloud providers operate large-scale data centres filled with servers, storage systems, and network devices that supply computing power, storage capacity, and connectivity.
- **Virtualisation layer:** Hypervisor software abstracts hardware resources to create virtual machines and networks, allowing multiple isolated environments to share physical hardware efficiently.
- **Software-defined infrastructure:** Cloud data centres heavily use software-defined technologies (for compute, storage, and networking) to flexibly allocate and manage resources through code and automation.

---

### Cloud Infra: Orchestration & Services

- **Orchestration & automation:** Cloud providers use management software to automate provisioning, scaling, and configuration across virtualized infrastructure, enabling rapid deployment and dynamic scaling.
- **Service delivery:** The ultimate output is IT services on demand. Virtual servers, databases, storage, or applications delivered to customers via the internet from the provider’s robust, multi-tenant infrastructure.
- **Abstraction for users:** By combining hardware, virtualization, and orchestration, cloud providers abstract complexity and deliver managed infrastructure as a utility.

---

### Essential Characteristics for Cloud

- **On-demand self-service:** Users can provision computing resources automatically without provider interaction.
- **Broad network access:** Services are accessible over networks through standard devices and platforms.
- **Resource pooling:** Shared provider resources are dynamically assigned to multiple users based on demand.
- **Rapid elasticity:** Resources can quickly scale up or down, often appearing unlimited to users.
- **Measured service:** Resource usage is automatically monitored, controlled, and reported for transparency.

---

### Cloud Computing History

- **1960s origins:** Cloud computing concepts began with time-sharing and remote job entry, making mainframe computing resources more accessible and efficient.
- **1990s terminology:** The “cloud” metaphor appeared in 1994, and “cloud computing” became more widely recognized after Compaq’s 1996 business plan.
- **2000s development:** AWS S3 and EC2 released in 2006, helping shape modern cloud services.
- **2010s expansion:** Major platforms and projects emerged, including Microsoft Azure, OpenStack, IBM SmartCloud, Oracle Cloud, and AWS Outposts.

---

### Cloud Service Models

- **“X as a Service”:** Cloud offerings are delivered in layers: infrastructure, platform, and software – each model shifts certain management responsibilities from the customer to the provider.
- **IaaS (Infrastructure as a Service):** Customer rents basic IT resources (e.g., VMs, storage, networks). You manage OS and software; provider manages hardware & virtualization.
- **PaaS (Platform as a Service):** Customer uses a pre-configured platform (OS, runtime, database) to deploy applications. You manage apps & data; provider manages infrastructure & runtime.

---

### Cloud Service Models

- **SaaS (Software as a Service):** Customer uses the provider’s finished application. Provider manages everything (data centres to app); you simply use the software.
- **AIaaS (Artificial intelligence as a Service)**: Customer access and utilize AI capabilities without the need to invest in and maintain the underlying infrastructure. Read: [What is AIaaS?](https://azure.microsoft.com/en-ca/resources/cloud-computing-dictionary/what-is-aiaas)

---

### Shared Responsibility Model

![shared-resp-model](./intro-to-cloud.assets/shared-resp-model.webp)

---

### Infrastructure as a Service (IaaS)

- **Raw infrastructure on demand:** Cloud provider offers fundamental IT resources as services – e.g., virtual servers for computing power, storage volumes (block, file, or object storage), networks, and related features (firewalls, load balancers).
- **Greatest control:** Customers have full control over the software environment on the provided VMs – they install and manage the operating system, runtime, applications, and data as needed.
- **Responsibility split:** Provider manages all underlying physical hardware, virtualization, storage, and networking; the customer manages everything above the hypervisor (OS and up).

---

### Platform as a Service (PaaS)

- **Ready-to-use platform:** Cloud provider supplies a complete application platform (e.g., OS, programming runtime, database, web server) so developers can build and run applications without worrying about underlying infrastructure.
- **Focus on code:** Customers deploy their code and data onto the PaaS. The provider handles system administration tasks (server provisioning, OS patching, scaling, etc.), freeing users to focus on developing their application.
- **Responsibility split:** Provider manages the infrastructure, OS, and run-time environment; customers are responsible for their application’s data, configuration, and code.

---

### Software as a Service (SaaS)

- **Full application service:** The provider delivers a complete software application over the internet (often via a web interface or app) that users can directly use without installation.
- **Zero infrastructure management:** Customers do not manage any aspect of the underlying platform or infrastructure – everything from hardware to application maintenance is handled by the provider.
- Google Docs and Microsoft Office 365

---

### Cloud Deployment Models

- **Private Cloud:** Cloud infrastructure dedicated to a single organization (not shared with others).
- **Public Cloud:** Services and infrastructure offered to any organization or general public by a cloud provider, on a shared multi-tenant platform.
- **Community Cloud:** Infrastructure shared by several organizations with common needs (e.g., specific security or compliance requirements).
- **Hybrid Cloud:** A combination of two or more cloud types (private, public, and/or community) bound together to share data or applications, allowing movement between them.

---

### Cloud Deployment Models

![cloud-deploy-models](./intro-to-cloud.assets/cloud-deploy-models.webp)

---

### Private Cloud

- **Exclusive use:** Cloud infrastructure operated solely for one organization (business, government, etc.), providing dedicated resources for that organization's needs.
- **Location & control:** May be hosted on-premises (in the company’s own data centre) or externally, and can be managed by the company’s IT team or by an external provider.
- **Not shared:** All hardware, storage, and networks are dedicated – no other organizations share these resources.
- **Use case:** Chosen when a business requires maximum control, customization, and security for sensitive data or critical applications, at the expense of higher costs and limited elasticity.

---

### Public Cloud

- **Open to all:** Cloud services offered by a third-party provider to the general public or multiple enterprises on a shared infrastructure.
- **Off-premises provider hosting:** Infrastructure is located at the provider’s data centres, not at the customer site. The provider owns, manages, and maintains all hardware and core software.

---

### Public Cloud

- **Pay-per-use model:** Often available for free or on a usage-based pricing (pay for what you consume). Highly scalable and does not require upfront capital investment in infrastructure.
- **Multi-tenancy:** Resources may be shared among multiple customers, with isolation ensuring security. Customers have limited control over underlying hardware but benefit from ease of use and elasticity.

---

### Community Cloud

- **Shared infrastructure:** Cloud environment jointly used by several organizations with common objectives or regulatory requirements (e.g., government agencies, healthcare data).
- **Collaborative management:** A community cloud can be hosted on-premise by one of the participants or externally by a third-party, and management may be shared or outsourced.

---

### Community Cloud

- **Cost & benefit sharing:** Expenses and resources are shared across the community. Economies of scale are present, but savings are less than a fully public cloud since user base is limited.
- **Example:** Multiple organizations in the same sector (e.g., municipal departments or hospitals) pooling resources for a joint cloud to meet their common security and compliance needs.

---

### Hybrid Cloud

- **Unified cloud environment:** Combination of two or more cloud types (private, public, community) that remain distinct entities but work together for data and application portability.
- **Orchestration between clouds:** Workloads can be moved between on-prem and public clouds as needed – e.g., keep sensitive data and internal applications on a private cloud, while using public cloud for less sensitive, scalable services.
- **Best of both worlds:** Allows organizations to leverage benefits of multiple models – e.g., security & control of private cloud plus scalability & cost-efficiency of public cloud – based on workload requirements.

---

### On-Premises vs Public Cloud

- **Cost structure:** On-premises infrastructure requires upfront capital investment (buying servers, data centre setup) and ongoing maintenance costs, whereas public cloud shifts costs to pay-as-you-go operational expenses, potentially lowering barrier to entry but incurring ongoing usage fees.
- **Ownership & control:** In an on-premises model, the organization owns and controls all hardware and software, with full responsibility for maintenance and customization. In public cloud, the provider owns and manages the infrastructure, reducing customer’s maintenance burden but also limiting direct control over systems.

---

### On-Premises vs Public Cloud

- **Scalability & capacity:** Scaling on-premises requires buying and installing hardware, causing slower expansion and potential over-provisioning. Public clouds offer rapid elasticity to adjust capacity on demand, handling peak loads quickly while reducing costs when demand drops.
- **Security & compliance:** On-premises setups keep data in-house, offering direct security control and easier privacy compliance. While public cloud providers offer strong security and compliance certifications, they require trusting a third party with sensitive data and verifying regulatory alignment.

---

### Choosing the Right Approach

- **CapEx vs OpEx:** Consider financial strategy – capital outlay for on-premises hardware vs. usage-based costs in cloud. Some organizations prefer predictable long-term investment, others value cloud’s operational flexibility.
- **Regulatory requirements:** Evaluate whether data or workloads must remain on-premises for privacy, compliance, or latency reasons. If strict data residency/security needs exist, a private or hybrid cloud may be more appropriate.

---

### Choosing the Right Approach

- **IT expertise & resources:** Organizations with strong IT teams may manage on-prem infrastructure effectively, whereas others may adopt cloud to offload management to the provider and focus on core business activities.
- **Workload characteristics:** Steady workloads running 24/7 might be more cost-efficient on owned hardware, while highly variable or unpredictable demand is often best served by cloud’s on-demand scalability.

---

### Cloud Computing Vendors

- Amazon Web Services (AWS), Microsoft Azure, and Google Cloud are the three largest cloud providers by market share. Known as **hyperscalers**, they dominate the global market through extensive infrastructure, broad service offerings, and scalability.
- **Alternative cloud providers:** Offer specialized services with benefits such as lower costs, clearer pricing, data sovereignty, regulatory alignment, and industry-specific solutions.
- **Role in multi-cloud:** Often complement hyperscalers in multi-cloud strategies rather than replacing them, helping optimize performance, compliance, and cost.

---

### Challenges and Limitations

- **Security and privacy risks:** Cloud users rely on third-party providers to protect sensitive data from breaches, leaks, and unauthorized access.
- **Compliance concerns:** Organizations may face challenges meeting regulations such as GDPR or HIPAA when storing data in the cloud.
- **Reduced visibility and control:** Users may have limited insight into how cloud resources are managed, configured, or optimized by providers.
- **Migration complexity:** Moving data, applications, or workloads to the cloud can be costly, time-consuming, and risky if poorly planned.

---

### Challenges and Limitations

- **Implementation challenges:** Cloud applications can be affected by distributed computing issues that complicate development and deployment.
- **Cost overruns:** Cloud spending often exceeds budgets due to poor forecasting, weak monitoring, or ineffective optimization.
- **SLA limitations:** Provider service agreements may exclude certain outages and often require customers to monitor compliance and file claims.
- **Vendor lock-in and legal risks:** Users may become dependent on specific cloud services while also facing data ownership, sovereignty, and extraterritorial access concerns.

---

### Key Takeaways

- **Cloud = “utility” computing:** Provides computing resources as a utility (like electricity) – available on-demand, scalable, and paid per use.
- **Infrastructure + service models:** Cloud relies on large data centers with virtualized and software-defined infrastructure. Service models (IaaS, PaaS, SaaS) let customers choose their level of control vs. convenience, each with different management splits and cost structures.

---

### Key Takeaways

- **Deployment options:** Private, public, community, and hybrid clouds offer different balances of control, cost, and resource sharing – organizations choose based on their specific needs (security, regulatory, scalability, budget).
- **Big picture:** Cloud computing builds on virtualisation fundamentals to enable more flexible, scalable IT solutions, a key pillar of modern infrastructure strategies.

---

### Resources

- https://en.wikipedia.org/wiki/Cloud_computing