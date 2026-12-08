## Virtualization Fundamentals

### Azure Management and Governance

---

### Topics

- What is Azure Governance
- Azure Policy, RBAC, Resource Organization
- Cost Management
- Azure Monitoring Tools
- Azure Advisor
- Azure Service Health
- Security and Compliance

---

### Azure Management and Governance Overview

- Azure management and governance help organizations control cloud resources securely and consistently.
- **Governance** aligns cloud usage with business goals, security requirements, compliance needs, and cost expectations.
- **Management** focuses on monitoring, operations, cost tracking, and resource optimization.

---

### Why Governance Matters

- **Azure Governance** refers to the set of policies, processes, and tools that help companies effectively manage and control their Azure resources. It ensures that the cloud environment aligns with organizational goals and standards, thereby enhancing security, compliance, and cost efficiency.
- Governance prevents uncontrolled cloud growth and inconsistent resource deployment.
- It helps teams follow standards for naming, tagging, security, access, and cost control.
- Strong governance improves visibility, accountability, and operational efficiency.

---

### Core Governance Components

- **Azure Policy** helps enforce rules across cloud environments.
- **Role-Based Access Control** manages who can access resources and what they can do.
- **Management groups** help organize subscriptions at scale.
- **Tags** help classify and track resources for reporting and cost management.

---

### Azure Policy

- **Azure Policy** defines rules that resources must follow.
- Policies can enforce allowed regions, required tags, naming standards, or security settings.
- Policy helps reduce manual review by automatically checking compliance.
- It supports consistent governance across teams and subscriptions.

---

### Role-Based Access Control

- **Azure RBAC** controls access to Azure resources.
- Users should receive only the permissions needed for their responsibilities.
- RBAC can be assigned to users, groups, service principals, or managed identities.
- Least privilege reduces risk from mistakes or compromised accounts.

---

### Resource Organization

- **Management groups** organize multiple subscriptions under a shared governance structure.
- **Subscriptions** separate billing, environments, departments, or projects.
- **Resource groups** organize related Azure resources for easier management.
- A clear hierarchy makes policies, access, and reporting easier to manage.

---

### Tags and Resource Classification

- **Tags** add metadata to Azure resources.
- Common tags include owner, department, project, environment, cost center, and application.
- Tags help with cost tracking, reporting, automation, and accountability.
- A consistent tagging strategy improves cloud visibility.

---

### Microsoft Cost Management

- **Microsoft Cost Management** helps analyze, monitor, and manage Azure spending.
- Cost analysis can show spending by subscription, resource group, service, region, or time period.
- Budgets and alerts notify teams when spending reaches defined thresholds.

---

### Azure Cost Management

![azure-cost-mgmt](./azure-mgmt-gov.assets/azure-cost-mgmt.webp)

---

### Factors That Affect Azure Costs

- Resource type, usage, maintenance, geography, subscription type, and Marketplace purchases all affect Azure costs.
- VM pricing can vary based on size, cores, storage, network usage, operating system, and region.
- Unused resources can continue creating costs if they are not cleaned up after deployment.

---

### Factors That Affect Azure Costs

![azure-cost-factor](./azure-mgmt-gov.assets/azure-cost-factor.webp)

---

### Azure Pricing Calculator

- The **Azure Pricing Calculator** estimates costs before resources are deployed.
- It can compare compute, storage, networking, region, service tier, and redundancy options.
- Estimates help teams plan budgets before building cloud solutions.

---

### Tags for Cost Management

- Tags add metadata such as owner, department, project, environment, workload, or cost center.
- Tags help group costs for reporting, budgeting, forecasting, and accountability.
- Azure Policy can enforce required tags during resource creation.

---

### Tags for Cost Management

![resource-tag-use-cases](./azure-mgmt-gov.assets/resource-tag-use-cases.webp)

---

### Cost Optimization Options

- **Reservations** reduce cost for stable workloads with predictable long-term usage.
- **Azure savings plans** reduce compute costs when usage is steady but needs flexibility.
- **Spot VMs** reduce cost for interruptible workloads that can tolerate eviction.
- Cost choices should be reviewed regularly as workload patterns change.

---

### Azure Monitoring Tools

- Azure monitoring tools help track the health, performance, and availability of cloud resources.
- **Azure Monitor** collects metrics and logs from Azure resources and applications.
- **Log Analytics** helps query and analyze operational data.
- **Alerts** notify teams when important conditions or failures occur.

---

### Azure Advisor

- **Azure Advisor** provides recommendations to improve Azure environments.
- Recommendations can focus on cost, security, reliability, performance, and operational excellence.
- Advisor helps identify underused resources, configuration risks, and optimization opportunities.
- It supports continuous improvement rather than one-time review.

---

### Azure Service Health

- **Azure Service Health** provides information about Azure service issues that may affect your resources.
- It helps teams understand planned maintenance, outages, and service advisories.
- Service Health supports faster incident response by showing relevant Azure platform events.
- It complements resource monitoring by focusing on Azure service-level health.

---

### Security and Compliance

- Governance improves security by enforcing policies, access controls, and resource standards.
- Compliance is easier when rules are applied consistently across subscriptions and environments.
- Activity logs provide visibility into operational and security-related events.
- Continuous monitoring helps identify risks before they become major incidents.

---

### Common Governance Challenges

- Organizations may struggle without a clear governance strategy.
- Hybrid and multi-cloud environments can make policy enforcement more complex.
- Manual governance processes are time-consuming and error-prone.
- Governance becomes harder to scale without automation and management groups.

---

### Key Takeaways

- Azure governance provides structure for security, compliance, cost control, and resource consistency.
- Azure Cost Management helps estimate, monitor, and optimize cloud spending.
- Azure Monitor, Advisor, and Service Health help maintain visibility and operational awareness.
- Strong governance combines policies, RBAC, tags, monitoring, automation, and regular review.

---

### Resources

- [Describe Azure management and governance](https://learn.microsoft.com/en-us/training/paths/describe-azure-management-governance/)
- [The guide to Azure Governance](https://www.future-processing.com/blog/azure-governance-guide/)