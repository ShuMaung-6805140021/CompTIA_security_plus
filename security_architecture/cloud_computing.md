# Cloud Computing in Security Architecture

## Definition

Cloud computing involves delivering computing services over the Internet instead of relying entirely on an organization's own physical infrastructure.

## How It Works

1. A cloud provider maintains servers, storage devices, and networking equipment in its data centers.
2. An organization accesses computing resources over the Internet.
3. The organization can use services such as virtual machines, databases, storage, and applications.
4. The organization pays according to its subscription or resource usage, depending on the pricing model.

**Example:** A company stores its files in Google Drive instead of maintaining its own file server.

## Types of Cloud Computing Services

### 1. IaaS (Infrastructure as a Service)

- Provides virtual machines, storage, and networking resources.
- Customers manage the operating system, applications, and much of the security configuration.
- Example: Amazon EC2.

### 2. PaaS (Platform as a Service)

- Provides a platform for developing and running applications.
- The provider manages the underlying infrastructure and operating system.
- Developers focus on their applications and data.
- Example: Google App Engine.

### 3. SaaS (Software as a Service)

- Provides ready-to-use software over the Internet.
- The provider manages the application and underlying infrastructure.
- Users access the software through a browser or application.
- Examples: Gmail and Microsoft 365.

## Cloud Deployment Models

### 1. Public Cloud

- Cloud resources are provided by a third-party provider and shared among multiple customers.
- Customers use logically separated resources.
- Example: Amazon Web Services (AWS).

### 2. Private Cloud

- Cloud infrastructure is dedicated to a single organization.
- It can be hosted on-premise or by a third-party provider.
- Provides greater control over the environment.

### 3. Hybrid Cloud

- Combines private infrastructure or a private cloud with a public cloud.
- Organizations can keep sensitive data in a private environment while using public cloud resources for other services.

### 4. Community Cloud

- Infrastructure is shared by organizations with common requirements, such as security, compliance, or mission needs.

## Security Responsibilities

- **Access control:** Use strong authentication and least-privilege permissions.
- **Data security:** Encrypt sensitive information.
- **Network security:** Configure firewalls and network access rules.
- **Monitoring:** Review logs and detect suspicious activity.
- **Shared responsibility:** Understand which security tasks belong to the cloud provider and which belong to the customer.

## Advantages

- Lower initial hardware investment.
- Resources can scale up or down as needed.
- Access services from different locations with an Internet connection.
- Cloud providers maintain the underlying physical infrastructure.
- Many providers offer built-in backup, monitoring, and security features.

## Disadvantages

- Dependence on Internet connectivity for many services.
- Potential privacy and compliance concerns.
- Misconfigured cloud resources can expose sensitive data.
- Ongoing subscription or usage costs.
- Dependence on the cloud provider's availability and services.

## On-Premise vs. Cloud Computing

| Feature                 | On-Premise                               | Cloud Computing                       |
| ----------------------- | ---------------------------------------- | ------------------------------------- |
| Infrastructure location | Organization's premises                  | Provider's data center, usually       |
| Hardware management     | Organization                             | Cloud provider                        |
| Initial investment      | Usually high                             | Often lower                           |
| Scalability             | May require purchasing hardware          | Resources can often scale quickly     |
| Security                | Organization manages its infrastructure  | Security responsibilities are shared  |
| Internet dependency     | Local services may work without Internet | Many services require Internet access |

## Security+ Exam Tips

- **Cloud computing:** Computing services delivered over a network, usually the Internet.
- **IaaS:** Provides infrastructure, such as virtual machines and storage.
- **PaaS:** Provides a platform for building and running applications.
- **SaaS:** Provides ready-to-use software.
- **Public cloud:** Services offered to multiple customers by a provider.
- **Private cloud:** Cloud environment dedicated to one organization.
- **Hybrid cloud:** Combines private and public cloud environments.
- **Shared responsibility model:** The provider and customer have different security responsibilities.

**Important:** Cloud computing does not mean the provider handles every security task. Customers must still protect their accounts, data, access permissions, and configurations.
