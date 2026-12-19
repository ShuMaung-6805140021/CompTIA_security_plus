# Public Cloud –

## 1. What is a Public Cloud?

A **public cloud** is a cloud computing environment where computing resources, such as servers, storage, databases, networking, and applications, are provided by a third-party Cloud Service Provider (CSP) over the internet.

These resources are shared among multiple customers (organizations or individuals), but each customer's data and environment are logically isolated.

In simple words:

**A public cloud means renting computing resources from a cloud provider instead of buying and maintaining your own physical servers.**

### Examples of Public Cloud Providers

1. **Amazon Web Services (AWS)**
   - Provides EC2, S3, RDS, Lambda, and other cloud services.
   - Website: https://aws.amazon.com

2. **Microsoft Azure**
   - Provides virtual machines, storage, databases, and networking.
   - Website: https://azure.microsoft.com

3. **Google Cloud Platform (GCP)**
   - Provides Compute Engine, Cloud Storage, BigQuery, and more.
   - Website: https://cloud.google.com

---

## 2. How Does a Public Cloud Work?

Imagine you want to build a website.

### Without Cloud Computing

- You purchase physical servers.
- You purchase networking equipment.
- You configure the infrastructure.
- You maintain hardware and replace damaged components.
- You pay for electricity and physical space.

### With Public Cloud

- You create an account with AWS, Azure, or GCP.
- You rent a virtual machine.
- You install your web server.
- You deploy your website.
- You pay for the resources you consume, according to the pricing model.

**Important:** Shared infrastructure does not mean customers can access each other's data. Cloud providers use logical isolation, access controls, and virtualization to separate customer environments.

---

## 3. Important Characteristics of Public Cloud

For Security+, understand these five cloud characteristics defined by NIST.

| Characteristic         | Explanation                                              | Example                                                         |
| ---------------------- | -------------------------------------------------------- | --------------------------------------------------------------- |
| On-demand self-service | Customers provision resources themselves.                | Creating an AWS virtual machine without contacting support.     |
| Broad network access   | Services are accessible over networks.                   | Accessing cloud storage from a laptop or phone.                 |
| Resource pooling       | Provider shares infrastructure among multiple customers. | Multiple companies use the same physical server infrastructure. |
| Rapid elasticity       | Resources can scale up or down quickly.                  | Increasing server capacity during high traffic.                 |
| Measured service       | Resource usage is monitored and measured.                | Paying based on storage or compute usage.                       |

**Note:** These are cloud computing concepts, not characteristics exclusive to public clouds.

---

## 4. Multi-tenancy in Public Cloud

**Multi-tenancy** means multiple customers (tenants) share the same underlying cloud infrastructure.

### Example

Imagine AWS has one physical server.

- Company A runs its application in Virtual Machine A.
- Company B runs its application in Virtual Machine B.
- Company C runs its application in Virtual Machine C.

All three companies share the underlying physical infrastructure, but their virtual environments are logically isolated.

### Security Concern

If a vulnerability in the hypervisor or virtualization layer allows one tenant to access another tenant's resources, this could result in a data breach.

This is why isolation between tenants is important.

---

## 5. Advantages of Public Cloud

| Advantage         | Explanation                                                                         |
| ----------------- | ----------------------------------------------------------------------------------- |
| Cost efficiency   | No need to purchase expensive physical infrastructure.                              |
| Scalability       | Increase or decrease computing resources.                                           |
| High availability | Providers offer geographically distributed infrastructure and availability options. |
| Accessibility     | Access services through the internet.                                               |
| Maintenance       | Provider manages underlying physical hardware.                                      |
| Flexibility       | Quickly deploy new services and applications.                                       |

---

## 6. Security Risks of Public Cloud

This is particularly important for CompTIA Security+.

| Security Risk                 | Explanation                                                            |
| ----------------------------- | ---------------------------------------------------------------------- |
| Data breach                   | Unauthorized individuals gain access to sensitive cloud data.          |
| Misconfiguration              | Incorrect security settings expose cloud resources.                    |
| Account hijacking             | Attackers steal cloud credentials and take control of accounts.        |
| Insecure APIs                 | Attackers exploit poorly secured cloud interfaces.                     |
| Insider threats               | Employees or administrators misuse their privileges.                   |
| Data loss                     | Data becomes unavailable or is permanently lost.                       |
| Multi-tenancy vulnerabilities | A weakness in isolation mechanisms could expose another tenant's data. |
| DDoS attacks                  | Attackers overwhelm cloud-hosted services with traffic.                |

### Example: Cloud Misconfiguration

Imagine a company stores customer information in an AWS S3 bucket.

An administrator accidentally configures the bucket to allow public access.

As a result:

- Anyone on the internet might access the stored files.
- Customer information could be exposed.
- The company could suffer reputational and financial damage.

**Security Lesson:** Cloud resources must be configured with appropriate access controls.

---

## 7. Shared Responsibility Model

**Very Important for Security+**

In public cloud environments, security responsibilities are divided between:

1. Cloud Service Provider (CSP).
2. Cloud Customer.

### Cloud Service Provider vs. Cloud Customer

| Cloud Service Provider (CSP)  | Cloud Customer                                         |
| ----------------------------- | ------------------------------------------------------ |
| Physical data center security | User account security                                  |
| Physical servers              | Data protection                                        |
| Physical networking           | Access control and permissions                         |
| Hardware maintenance          | Application configuration                              |
| Underlying infrastructure     | Operating system security (depending on service model) |

### Remember

- CSP = Security **of** the cloud.
- Customer = Security **in** the cloud.

The exact division depends on whether you use IaaS, PaaS, or SaaS.

**Example:**

With AWS EC2 (IaaS), AWS manages the physical infrastructure, but you are responsible for securing your operating system, applications, and data.

---

## 8. Public Cloud vs. Private Cloud vs. Hybrid Cloud vs. Community Cloud

You should understand the four cloud deployment models.

### 1. Public Cloud

Infrastructure is offered to multiple customers by a third-party provider.

Examples:

- AWS
- Microsoft Azure
- Google Cloud

### 2. Private Cloud

Cloud infrastructure is dedicated to one organization.

Example:

- A bank operates its own private cloud.

### 3. Hybrid Cloud

Combines two or more distinct cloud infrastructures, such as private and public clouds.

Example:

- A bank stores sensitive data in a private cloud but hosts its public website in AWS.

### 4. Community Cloud

Infrastructure shared by organizations with common requirements.

Example:

- Several government agencies share a cloud environment.

### Comparison Table

| Deployment Model | Description                                                      | Example              |
| ---------------- | ---------------------------------------------------------------- | -------------------- |
| Public Cloud     | Infrastructure offered to multiple customers.                    | AWS                  |
| Private Cloud    | Infrastructure dedicated to one organization.                    | Bank's private cloud |
| Hybrid Cloud     | Combination of distinct cloud infrastructures.                   | Private cloud + AWS  |
| Community Cloud  | Infrastructure shared by organizations with common requirements. | Government agencies  |

---

## 9. Security+ Exam Practice

### Question 1

A company wants to avoid purchasing physical servers and instead rent computing resources from AWS. Which deployment model is this?

A. Private cloud  
B. Public cloud  
C. Community cloud  
D. On-premises

**Answer: B. Public cloud**

Explanation: AWS provides shared cloud infrastructure to multiple customers. This is public cloud.

### Question 2

Multiple organizations use the same physical cloud infrastructure, but their environments are logically isolated. What is this called?

A. High availability  
B. Multi-tenancy  
C. Redundancy  
D. Containerization

**Answer: B. Multi-tenancy**

Explanation: Multi-tenancy means multiple customers share underlying infrastructure while remaining logically isolated.

### Question 3

An administrator accidentally makes an S3 bucket publicly accessible. What is the most likely security issue?

A. DDoS attack  
B. Misconfiguration  
C. Hardware failure  
D. Insider threat

**Answer: B. Misconfiguration**

Explanation: Incorrect security settings can expose sensitive information. This is a cloud misconfiguration.

### Question 4

Which party is generally responsible for securing customer data and configuring access permissions in public cloud?

A. Cloud Service Provider only  
B. Internet Service Provider  
C. Cloud Customer  
D. Hardware manufacturer

**Answer: C. Cloud Customer**

Explanation: The customer is responsible for protecting their data and configuring appropriate access controls.

### Question 5

A company uses a private cloud for sensitive workloads and AWS for its public-facing website. What model is this?

A. Public cloud  
B. Community cloud  
C. Hybrid cloud  
D. Private cloud

**Answer: C. Hybrid cloud**

Explanation: Combining private and public cloud environments is a hybrid cloud deployment.

---

## 10. Key Takeaways for Security+

Pay particular attention to:

1. **Multi-tenancy:** Multiple customers share the same underlying infrastructure while maintaining logical isolation.
2. **Cloud misconfiguration:** Incorrect security settings can expose sensitive cloud resources.
3. **Shared Responsibility Model:** Understand the security responsibilities of CSPs and customers.
4. **Cloud Deployment Models:** Understand the differences between public, private, hybrid, and community clouds.
5. **Five Cloud Characteristics:** On-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service.

### Reference

NIST – The Definition of Cloud Computing (SP 800-145)

https://www.nist.gov/publications/nist-definition-cloud-computing
