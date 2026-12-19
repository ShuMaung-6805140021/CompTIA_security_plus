# **Shared Responsibility Model**

## **1. What is the Shared Responsibility Model?**

The **Shared Responsibility Model** is a cloud security framework that defines how security responsibilities are divided between the **Cloud Service Provider (CSP)** and the **customer**.

In simple words:

**The cloud provider is responsible for securing the cloud infrastructure, while the customer is responsible for securing what they put in and configure within the cloud.**

For example, if a company uses Amazon Web Services (AWS), AWS protects its physical data centers and cloud infrastructure, while the company must manage its data, user accounts, and access permissions.

## **2. Who is responsible for what?**

There are two main parties:

**1. Cloud Service Provider (CSP)**

The CSP is responsible for protecting the underlying cloud infrastructure.

Examples:

- Physical data centers.
- Physical servers and storage.
- Physical networking equipment.
- Physical security.
- Infrastructure maintenance.

**2. Customer**

The customer is responsible for protecting their own cloud resources and data.

Examples:

- User accounts and access permissions.
- Passwords and authentication.
- Data encryption and protection.
- Application security.
- Operating system configuration and patching (depending on the cloud service model).

## **3. Shared Responsibility Example**

Imagine a company stores employee information using AWS.

| Security Responsibility         | Responsible Party                   |
| ------------------------------- | ----------------------------------- |
| Physical data center security   | AWS                                 |
| Physical server maintenance     | AWS                                 |
| Physical network infrastructure | AWS                                 |
| Employee account management     | Customer                            |
| Password policies               | Customer                            |
| Data access permissions         | Customer                            |
| Data classification             | Customer                            |
| Application security            | Customer (depending on the service) |

The important point is that **using cloud services does not mean the cloud provider handles all security responsibilities.**

## **4. How Does Responsibility Change Between Cloud Service Models?**

The division of responsibility depends on the cloud service model.

| Responsibility            | IaaS     | PaaS     | SaaS     |
| ------------------------- | -------- | -------- | -------- |
| Physical security         | CSP      | CSP      | CSP      |
| Physical servers          | CSP      | CSP      | CSP      |
| Networking infrastructure | CSP      | CSP      | CSP      |
| Operating system          | Customer | CSP      | CSP      |
| Middleware and runtime    | Customer | CSP      | CSP      |
| Applications              | Customer | Customer | CSP      |
| Data                      | Customer | Customer | Customer |
| User access management    | Customer | Customer | Customer |

**Remember:**

- **IaaS:** Customer has more security responsibilities.
- **PaaS:** CSP manages more of the underlying infrastructure.
- **SaaS:** CSP manages most of the application infrastructure, but customers still protect their data and manage access.

## **5. Cybersecurity Example**

Imagine a company uses AWS to host a website.

The AWS provider is responsible for:

- Protecting physical servers.
- Securing data centers.
- Maintaining physical networking equipment.

The company is responsible for:

- Using strong passwords.
- Enabling MFA.
- Configuring firewall rules and security groups.
- Protecting customer information.
- Securing its website against SQL injection and other attacks.

If the company accidentally makes a database publicly accessible, AWS is not automatically responsible for that configuration mistake.

## **6. Why is the Shared Responsibility Model Important?**

- **Avoids security gaps:** Both parties understand their security obligations.
- **Improves security:** Each party knows what it must protect.
- **Reduces misconfiguration risks:** Customers understand that they must configure cloud resources securely.
- **Supports compliance:** Organizations can identify who is responsible for protecting sensitive information.

## **7. Remember for CompTIA Security+**

**Shared Responsibility Model = CSP + Customer share cloud security responsibilities.**

- **CSP:** Secures the cloud infrastructure.
- **Customer:** Secures their data, identities, applications, and configurations according to the service model.

**Important exam point:** Moving to the cloud does not transfer all security responsibilities to the cloud provider.
