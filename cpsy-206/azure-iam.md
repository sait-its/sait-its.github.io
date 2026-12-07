## Virtualization Fundamentals

### Azure Identity and Access Management

---

### Topics

- IAM Core Functionality
- Identity
- Authentication (AuthN) and Authorization (AuthZ)
- Identity Provider (IdP)
- Azure RBAC

---

### IAM Core Functionality

- **Identity management:** The process of creating, storing, and managing identity information. Identity providers (IdP) are software solutions that are used to track and manage user identities, as well as the permissions and access levels associated with those identities.
- **Identity federation:** Allow users who already have passwords elsewhere (for example, in your enterprise network or with an internet or social identity provider) to access your system.
- **Provisioning and deprovisioning of users:** Create and manage user accounts, including specifying which users can access which resources and assigning permissions and access levels.

---

### IAM Core Functionality

- **Authentication of users:** Confirm that a user, machine, or software component is who or what they claim to be.
- **Authorization of users:** Ensures a user is granted the exact level and type of access to a tool they're entitled to.
- **Access control:** The process of determining who or what has access to which resources. This process includes defining user roles and permissions, as well as setting up authentication and authorization mechanisms. Access controls regulate access to systems and data.
- **Reports and monitoring:** Generate reports about platform actions (such as sign-in time, systems accessed, and type of authentication) to ensure compliance and assess security risks.

---

### Identity

- A **digital identity** is a collection of unique identifiers or attributes that represent a person, software component, machine, asset, or resource in a system. An identifier can be:
  - An email address
  - Sign-in credentials (username/password)
  - A bank account number
  - A government issued ID
  - A MAC address or IP address
- Identities are used to authenticate and authorize access to resources, enable communication, facilitate transactions, and serve other purposes.

---

### Identity Types

- **Human identities** represent people, including employees (internal and frontline workers) and external users (customers, consultants, vendors, and partners).
- **Workload identities** represent software workloads such as an application, service, script, or container.
- **Device identities** represent devices, including desktop computers, mobile phones, IoT sensors, and IoT-managed devices. They're distinct from human identities.

---

### Authentication

- **Authentication** challenges a person, software component, or hardware device for credentials to verify their identity or prove they're who or what they claim to be.
- Authentication typically requires credentials such as a username and password, fingerprints, certificates, or one-time passcodes. Authentication is sometimes shortened to *AuthN*.
- **Multifactor authentication (MFA)** is a security measure that requires users to provide more than one piece of evidence to verify their identity.
- **Single sign-on (SSO)** lets users authenticate their identity once and then silently authenticate later when accessing various resources that rely on the same identity.

---

### Authorization

- **Authorization** validates that the user, machine, or software component is granted access to certain resources. Authorization is sometimes shortened to *AuthZ*.
- Authentication proves the identity of a user, machine, or software component.
- Authorization grants or denies the user, machine, or software component access to certain resources.

---

### AuthN vs. AuthZ

![image-20261207114203688](./azure-iam.assets/image-20261207114203688.png)

---

### IAM Example

- Suppose you want to spend the night in a hotel. You can think of authentication and authorization as the security system for the hotel building. Users are people who want to stay at the hotel, resources are the rooms or areas that people want to use. Hotel staff is another type of user.

---

### IAM Example

- You first go to reception to start the "authentication process." You show an identification card and credit card and the receptionist matches your ID against the online reservation. After the receptionist verifies who you are, the receptionist grants you permission to access the room you're assigned to. You're given a keycard and can go now to your room.

![image-20261207114303678](./azure-iam.assets/image-20261207114303678.png)

---

### IAM Example

- The doors to the hotel rooms and other areas have keycard sensors. Swiping the keycard in front of a sensor is the "authorization process." The keycard only lets you open the doors to rooms you're permitted to access, such as your hotel room and the hotel exercise room. If you swipe your keycard to enter any other hotel guest room, your access is denied.

---

### IAM Example

- Individual permissions, such as accessing the exercise room and a specific guest room, are collected into roles, which can be granted to individual users. When you're staying at the hotel, you're granted the Hotel Patron role. Hotel room service staff would be granted the Hotel Room Service role. This role permits access to all hotel guest rooms (but only between 11am and 4pm), the laundry room, and the supply closets on each floor.

![image-20261207114332840](./azure-iam.assets/image-20261207114332840.png)

---

### Identity Provider (IdP)

- With modern authentication, all services, including authentication services, are supplied by a central **identity provider**. The identity provider centrally stores and manages information used to authenticate the user with the server.
- A central identity provider lets organizations establish authentication and authorization policies, monitor user behavior, identify suspicious activities, and reduce malicious attacks.
- Microsoft Entra is an example of a cloud-based identity provider. Other examples include X, Google, Amazon, LinkedIn, and GitHub.

---

### Microsoft Entra ID

- **Microsoft Entra ID** is a cloud-based identity and access management service that provides authentication, policy enforcement, and protection for users, devices, apps, and resources. Every new Microsoft Entra directory includes an initial domain name, like *contoso.onmicrosoft.com*. You can also add your organization's custom domain names.
- If you're a Microsoft 365, Azure, or Dynamics CRM Online subscriber, you're already using Microsoft Entra ID — every tenant is automatically a Microsoft Entra tenant. You can start managing access to your integrated cloud apps right away.

---

### Azure RBAC

- **Azure role-based access control (Azure RBAC)** helps you manage who has access to Azure resources, what they can do with those resources, and what areas they have access to.
- Azure RBAC is an authorization system built on Azure Resource Manager that provides fine-grained access management to Azure resources.

---

### Azure RBAC

- Access is granted through a **role assignment**, which combines a security principal, role definition, and scope:
  - A **security principal** can be a user, group, service principal, or managed identity.
  - A **role definition** is a collection of permissions, such as read, write, or delete.
  - A **scope** defines where the permissions apply, such as a management group, subscription, resource group, or individual resource.

---

### Azure RBAC

- Azure includes **built-in roles**, such as Owner, Contributor, Reader, and specialized roles for specific services.
- **Custom roles** can be created when built-in roles do not meet an organization’s needs.
- Azure RBAC supports least privilege by granting users only the access required for their responsibilities.

---

### Azure RBAC

- Role assignments can be made through the Azure portal, Azure CLI, Azure PowerShell, Azure SDKs, or REST APIs.
- Azure RBAC is **additive**, meaning a user’s effective permissions are the combined result of all applicable role assignments.
- Azure RBAC data is global to ensure that customers can timely access resources regardless from where they're accessing.

---

### Key Takeaways

- Azure RBAC controls access to Azure resources by defining who can do what and where.
- Access is granted through role assignments that combine a user or identity, a role, and a scope.
- Azure RBAC supports least privilege by giving users only the permissions they need.
- Azure RBAC helps improve security, simplify access management, and support compliance.

---

### Key Takeaways

- Built-in roles such as Owner, Contributor, and Reader cover common access needs.
- Custom roles can be created when built-in roles are too broad or too limited.
- Scopes can apply at different levels, including management group, subscription, resource group, or individual resource.
- Permissions are additive, meaning users receive the combined access from all assigned roles.

---

### Resources

- https://learn.microsoft.com/en-us/entra/fundamentals/identity-fundamental-concepts
- https://learn.microsoft.com/en-us/azure/role-based-access-control/overview
- https://learn.microsoft.com/en-us/entra/fundamentals/what-is-entra