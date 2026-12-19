# Multi-tenancy –

## 1. What is Multi-tenancy?

**Multi-tenancy** is a cloud computing architecture in which multiple customers (called _tenants_) share the same underlying physical infrastructure while maintaining logically isolated environments.

In simple words:

**Multiple companies use the same cloud infrastructure, but each company has its own isolated environment, data, and resources.**

Examples:

- AWS
- Microsoft Azure
- Google Cloud Platform (GCP)

## 2. How Does Multi-tenancy Work?

Imagine a cloud provider has one powerful physical server.

That server runs a hypervisor, which creates multiple virtual machines (VMs).

| Tenant    | Virtual Machine | Resources                       |
| --------- | --------------- | ------------------------------- |
| Company A | VM 1            | Company's applications and data |
| Company B | VM 2            | Company's applications and data |
| Company C | VM 3            | Company's applications and data |

All three companies share the same physical server, but their virtual environments are logically isolated.

**Important:** Multi-tenancy does not necessarily mean each tenant has a separate virtual machine. Cloud providers can also use containers and other isolation mechanisms.

## 3. Why Is Multi-tenancy Used?

| Advantage             | Explanation                                            |
| --------------------- | ------------------------------------------------------ |
| Cost efficiency       | Multiple customers share infrastructure costs.         |
| Resource optimization | Physical resources can be utilized efficiently.        |
| Scalability           | Resources can be allocated as customer demand changes. |
| Easy management       | The provider manages the shared infrastructure.        |
| Flexibility           | Customers can provision resources when needed.         |

## 4. Security Risks of Multi-tenancy

**Important for CompTIA Security+**

Because multiple customers share the same infrastructure, security isolation is extremely important.

### 1. Tenant Isolation Failure

A vulnerability in the virtualization or isolation layer could allow one tenant to access another tenant's resources.

Example:

- Company A stores confidential customer information in its cloud environment.
- Company B exploits a vulnerability in the isolation mechanism.
- Company B gains unauthorized access to Company A's data.

This could result in a data breach.

### 2. Hypervisor Vulnerabilities

A hypervisor manages multiple virtual machines running on the same physical server.

If an attacker exploits a hypervisor vulnerability, they may potentially escape their VM and access the underlying host or other VMs.

This is known as a **VM Escape**.

### 3. Side-channel Attacks

An attacker may analyze indirect information, such as timing or resource usage, to infer sensitive information about another tenant sharing the same hardware.

## 5. Important Terminology

| Term             | Meaning                                                                  |
| ---------------- | ------------------------------------------------------------------------ |
| Tenant           | A customer or organization using cloud resources.                        |
| Multi-tenancy    | Multiple customers sharing underlying infrastructure.                    |
| Hypervisor       | Software that creates and manages virtual machines.                      |
| VM Escape        | Escaping a virtual machine's isolation to interact with the host system. |
| Tenant Isolation | Separating one customer's resources and data from another's.             |
| Data Leakage     | Unauthorized exposure of information belonging to another tenant.        |

## 6. Real-world Example

Imagine you host a website on AWS.

- Company A hosts an e-commerce website.
- Company B hosts a banking application.
- Company C hosts a healthcare application.

All three companies use AWS infrastructure.

Even though they share the underlying infrastructure:

- Company A cannot access Company B's database.
- Company B cannot access Company C's files.
- Company C cannot access Company A's applications.

This separation is maintained through security controls and isolation mechanisms.

## 7. How to Protect Multi-tenant Environments

| Security Control         | Purpose                                                   |
| ------------------------ | --------------------------------------------------------- |
| Hypervisor security      | Protect the virtualization layer.                         |
| Access control           | Prevent unauthorized access to tenant resources.          |
| Network segmentation     | Separate tenant network traffic.                          |
| Encryption               | Protect sensitive data.                                   |
| Patch management         | Fix vulnerabilities in hypervisors and infrastructure.    |
| Monitoring               | Detect suspicious activities and unauthorized access.     |
| Tenant isolation testing | Verify that tenants cannot access each other's resources. |

## 8. Security+ Exam Practice

### Q1. Multiple companies share the same physical cloud infrastructure, but each company has logically isolated resources. What is this architecture called?

A. Virtualization  
B. Multi-tenancy  
C. Clustering  
D. Load balancing

**Answer: B. Multi-tenancy**

### Q2. An attacker escapes from a virtual machine and accesses the underlying host system. What is this attack called?

A. SQL injection  
B. VM Escape  
C. Phishing  
D. DDoS

**Answer: B. VM Escape**

### Q3. What is the primary security concern in a multi-tenant cloud environment?

A. High electricity consumption  
B. Tenant isolation failure  
C. Slow internet connection  
D. Hardware costs

**Answer: B. Tenant isolation failure**

## 9. Key Takeaways for Security+

1. Multi-tenancy means multiple customers share underlying cloud infrastructure.
2. Each tenant must have logically isolated resources and data.
3. Tenant isolation failure can result in a data breach.
4. VM Escape involves breaking out of a virtual machine's isolation.
5. Hypervisor vulnerabilities can threaten multiple tenants.
6. Side-channel attacks can reveal information through indirect observations.

**Remember for Security+:**

Multi-tenancy = Shared infrastructure + Logical isolation.

The biggest security concern is preventing one tenant from accessing another tenant's data.
