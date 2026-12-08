## Virtualization Fundamentals

### Proxmox Identity and Access Management

---

### Topics

- What is IAM
- How IAM Works
- Role-Based Access Control (RBAC)
- Proxmox Access Management
- Real-World Examples

---

### What is IAM

- **Identity and access management (IAM)** is the cybersecurity discipline that deals with provisioning and protecting digital identities and user access permissions in an IT system.
- IAM tools help ensure that the right people can access the right resources for the right reasons at the right time.
- It acts as a digital bouncer, verifying identities (authentication) and determining what users are permitted to see or do (authorization) across an organization's network.
- More on IAM next week. Stay tuned.

---

### Core Pillars of IAM

- **Identity Management (Governance):** Creating, tracking, and managing digital identities across their entire lifecycle (e.g., when an employee joins, changes roles, or leaves an organization).
- **Access Management:** Defining user roles and access privileges to ensure they only get into authorized systems.
- **Privileged Access Management (PAM):** Securing and monitoring highly sensitive administrative accounts that have elevated access to critical IT infrastructure.

---

### How IAM Works

- **Identification & Authentication:** The user presents credentials—such as a username, password, or biometric scan—to prove who they are.
- IAM often enforces Multi-Factor Authentication (MFA) for an added layer of security.
- **Authorization:** Once the user's identity is verified, the IAM system checks predefined policies and roles (like Role-Based Access Control (RBAC)) to grant or deny access to specific files, applications, or networks.

---

### Why IAM is Important

- **Enhances Security:** It minimizes the risk of data breaches by eliminating weak passwords and limiting lateral movement if an account is compromised.
- **Improves Compliance:** IAM platforms automate reporting and auditing, helping companies easily adhere to strict data privacy laws like GDPR and HIPAA.
- **Boosts Productivity:** Features like Single Sign-On (SSO) allow users to access multiple applications with one set of credentials, minimizing login fatigue.

---

### IAM Configuration and Operation Phase

![iam-phases](./pve-iam.assets/iam-phases.webp)

---

### Role-Based Access Control (RBAC)

- **Role-Based Access Control**, or **RBAC**, is a security approach that grants access based on a person’s job role or responsibility.
- Instead of giving permissions individually to every user, RBAC assigns users to roles that already contain the permissions they need.
- A role defines what actions a user can perform, such as viewing information, making changes, approving requests, or managing systems.
- RBAC helps organizations apply the principle of least privilege by giving users only the access required for their work.

---

### Role-Based Access Control (RBAC)

- Common roles might include administrator, manager, operator, auditor, developer, instructor, or standard user.
- RBAC improves security by reducing unnecessary access and limiting the damage caused by mistakes or compromised accounts.
- RBAC also simplifies administration because changing a user’s role can automatically change their access rights.
- In real environments, RBAC supports accountability, compliance, and clearer separation of responsibilities.

---

### Proxmox Access Management Overview

- Proxmox VE uses role-based access control (RBAC) to manage users, groups, API tokens, authentication realms, and permissions.
- Access can be controlled across cluster objects such as nodes, VMs, containers, storage, and pools.
- Users authenticate through a realm, while permissions define what they are allowed to do.
- Good access management improves security, accountability, and operational control.

---

### Proxmox Users

- A **Proxmox user** represents an identity that can log in to the web interface or use the API.
- User accounts are linked to an authentication realm, such as Linux PAM or the Proxmox VE Authentication Server.
- A user can be enabled, disabled, assigned an expiration date, and given profile details such as name or email.
- Users do not automatically receive permissions just because they exist.

---

### Authentication Realms

- **Authentication realms** define where Proxmox checks a user’s credentials.
- Proxmox supports multiple realms, including Linux PAM, Proxmox VE Authentication Server, LDAP, Active Directory, and OpenID Connect.
- A username includes its realm, such as a user from the PAM realm or a user from the Proxmox VE realm.
- Choosing the correct realm helps separate host administrators from Proxmox-only users.

---

### Linux PAM Users

- **Linux Pluggable Authentication Modules (PAM)** is a suite of libraries that allow a Linux system administrator to configure methods to authenticate users.
- Linux PAM users authenticate using accounts from the underlying Proxmox host operating system.
- This realm is useful for administrators who also need Linux-level access to the host.
- PAM users depend on system user accounts and system password management.
- Because PAM users can overlap with host access, they should be limited to trusted administrators.

---

### Proxmox VE Authentication Server Users

- The **Proxmox VE Authentication Server** is Proxmox’s built-in user database.
- It is useful when users only need access to Proxmox and do not need Linux shell accounts.
- These users are managed directly inside Proxmox VE.
- This realm is often better for standard operators, students, lab users, or service-specific accounts.

---

### Groups

- **Groups** collect multiple users.
- Assigning permissions to groups is easier to manage than assigning permissions to each user individually.
- Users can belong to one or more groups depending on their responsibilities.
- Groups support cleaner role separation, such as admins, operators, auditors, or students.

---

### API Tokens

- **API tokens** allow tools and scripts to access Proxmox without using a user’s password.
- Tokens are useful for automation, monitoring, backups, CI/CD pipelines, and Infrastructure-as-Code workflows.
- API tokens can be revoked independently without disabling the parent user account.
- Tokens should follow least privilege and only receive the permissions required for their task.

---

### Permission Management

- Proxmox permissions are based on users or groups, roles, and resource paths.
- Roles define allowed actions, while paths define where those actions apply.
- Permissions can be assigned at broad levels such as the datacenter or narrower levels such as a VM, node, storage item, or pool.
- This model supports least privilege by granting access only where it is needed.

---

### Common Roles

- **Auditor-style roles** are used for read-only access to view status, configuration, and logs.
- **VM user roles** can allow limited VM actions without granting full administrative control.
- **Administrator roles** provide broad management rights and should be reserved for trusted staff.
- **Custom roles** can be created when built-in roles are too broad or too limited.

---

### IAM Example — Lab Admin

- A lab administrator may use a PAM account because they also need trusted host-level access.
- The account can be assigned broad permissions across lab nodes, storage, and student VM pools.
- Multi-factor authentication should be enabled because this account has privileged access.
- This role should be limited to staff responsible for maintaining the Proxmox environment.

---

### IAM Example — Student

- A student can use a Proxmox VE Authentication Server account because they only need access to assigned VMs.
- The student can be placed in a group such as “Students” to simplify permission management.
- Permissions can be scoped to a specific VM pool instead of the whole datacenter.
- This prevents students from viewing or modifying resources that belong to other users.

---

### IAM Example — Monitoring Tool

- A monitoring system should use a dedicated Proxmox-only user instead of a personal administrator account.
- An API token can be created for the monitoring tool so no password is stored in the tool.
- The token should receive read-only permissions for the required nodes, VMs, or cluster status.
- If the tool is retired or compromised, the token can be revoked without affecting human users.

---

### IAM Example — Automation Workflow

- Automation tools can use an API token to provision and remove Proxmox resources.
- The automation identity should be scoped only to the pools, storage, and networks it manages.
- Ansible can then configure the operating system after the VM is created.
- This separates infrastructure provisioning from guest configuration while keeping access controlled.

---

### Best Practices

- Use groups for human users so permissions are easier to review and maintain.
- Use Proxmox VE Authentication Server accounts for users who do not need Linux host access.
- Use Linux PAM mainly for trusted administrators who require host-level authentication.
- Use API tokens for automation and rotate or revoke them when they are no longer needed.

---

### Key Takeaways

- RBAC grants users access based on their assigned roles, helping enforce least privilege and simplify permission management.
- Proxmox separates authentication from authorization, so login identity and permissions are managed separately.
- Proxmox VE authentication realms are modules that define where and how user credentials are verified.
- Groups simplify permission management and reduce repetitive user-by-user assignments.
- API tokens support secure automation when they are scoped carefully and managed like sensitive credentials.

---

### Resources

- [Proxmox User Management](https://pve.proxmox.com/pve-docs/chapter-pveum.html)
- https://en.wikipedia.org/wiki/Linux_PAM
- [What is identity and access management (IAM)](https://www.microsoft.com/en-ca/security/business/security-101/what-is-identity-access-management-iam)
- [Identity and access management](https://en.wikipedia.org/wiki/Identity_and_access_management)