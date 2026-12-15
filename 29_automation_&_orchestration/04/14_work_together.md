# IaC + Orchestration

**Infrastructure as Code (IaC) and Orchestration work together to automate the entire IT infrastructure lifecycle**, from creating servers to deploying and managing applications.

The main idea is:

**IaC defines and creates the infrastructure, while orchestration coordinates the configuration, deployment, and management of resources and applications.**

The four technologies discussed are:

1. Terraform → Create virtual machines.
2. Ansible → Configure machines.
3. Kubernetes → Deploy containers.
4. Argo CD → Manage application releases.

# 1. Understanding the Four Technologies

## A. Terraform – Create Virtual Machines

**Terraform** is an Infrastructure as Code (IaC) tool.

Terraform automatically creates infrastructure using configuration files written in HCL (HashiCorp Configuration Language).

### Example

Imagine a company needs:

- 3 virtual machines.
- 1 virtual network.
- 2 subnets.
- 1 firewall.

Instead of manually creating these resources, the administrator defines them in Terraform configuration files.

Terraform communicates with the cloud provider and provisions the infrastructure.

**Main Responsibility: Create infrastructure.**

## B. Ansible – Configure Machines

**Ansible** is a configuration management and automation tool.

After Terraform creates the virtual machines, they still need to be configured.

### Examples of Configuration Tasks

- Install Ubuntu packages.
- Install Nginx web server.
- Configure SSH.
- Configure firewall settings.
- Create user accounts.
- Install application dependencies.

Ansible automates these configuration tasks.

### Example

Terraform creates three Ubuntu virtual machines.

Ansible connects to those machines and automatically:

1. Updates the operating system.
2. Installs Nginx.
3. Configures firewall rules.
4. Installs required software.

Now the machines are ready to run applications.

**Main Responsibility: Configure infrastructure that already exists.**

## C. Kubernetes – Deploy Containers

**Kubernetes** is a container orchestration platform.

After configuring the infrastructure, the organization needs to deploy its applications.

Kubernetes manages containerized applications across multiple machines.

### Example

An e-commerce website might have:

- Frontend container.
- Backend container.
- Payment service container.
- Authentication service container.

### What Can Kubernetes Do?

- Deploy containers.
- Scale application replicas.
- Restart failed containers.
- Distribute workloads.
- Manage application availability.

**Main Responsibility: Deploy and manage containers.**

## D. Argo CD – Manage Application Releases

**Argo CD** is a GitOps continuous delivery tool for Kubernetes.

After Kubernetes is available, developers need a way to manage application releases.

Argo CD automates application deployment using Git repositories as the source of truth.

### Example

Imagine a developer updates an e-commerce application.

1. The developer updates the application configuration in Git.
2. Argo CD detects the changes.
3. Argo CD compares the desired configuration with the actual Kubernetes environment.
4. Argo CD synchronizes the Kubernetes environment with the desired configuration.

**Main Responsibility: Manage and synchronize application releases.**

# 2. How Do All Four Technologies Work Together?

Imagine an organization wants to deploy an e-commerce website.

Here is how the four technologies work together:

### 1. Terraform – Infrastructure Provisioning

Creates virtual machines, networks, subnets, and other infrastructure.

### 2. Ansible – Configuration Management

Installs software, configures operating systems, and prepares machines.

### 3. Kubernetes – Container Orchestration

Deploys and manages the application's containers.

### 4. Argo CD – Application Delivery

Synchronizes application releases from Git into Kubernetes.

### Final Result

The e-commerce application is running in the infrastructure.

# 3. Real-World Example: Deploying an E-commerce Website

Imagine you work as a DevOps engineer at an e-commerce company.

Your company wants to deploy a new application.

| Stage | Technology | What Happens?                                  |
| ----- | ---------- | ---------------------------------------------- |
| 1     | Terraform  | Creates virtual machines and networks.         |
| 2     | Ansible    | Installs software and configures the machines. |
| 3     | Kubernetes | Deploys and manages application containers.    |
| 4     | Argo CD    | Synchronizes application releases from Git.    |

### Practical Scenario

**Step 1: Infrastructure Creation**

Terraform creates three virtual machines in AWS.

**Step 2: Machine Configuration**

Ansible installs the required software and configures the machines.

**Step 3: Application Deployment**

Kubernetes deploys the e-commerce application's containers.

**Step 4: Application Release Management**

Developers update application configurations in Git, and Argo CD synchronizes those changes with Kubernetes.

The result is an automated infrastructure and application deployment workflow.

# 4. IaC vs. Orchestration vs. Configuration Management

These concepts are related but have different responsibilities.

| Concept                      | Main Responsibility                               | Example    |
| ---------------------------- | ------------------------------------------------- | ---------- |
| Infrastructure as Code (IaC) | Defines and provisions infrastructure using code. | Terraform  |
| Configuration Management     | Configures existing machines and software.        | Ansible    |
| Container Orchestration      | Coordinates container deployment and management.  | Kubernetes |
| Continuous Delivery / GitOps | Manages application releases and synchronization. | Argo CD    |

**Important Distinction:**

IaC and orchestration are not competing technologies. They complement each other.

Also, Terraform itself handles resource dependencies and execution ordering, while Kubernetes and Ansible perform different kinds of orchestration and automation.

# 5. Why Is This Important in Cybersecurity?

These technologies are useful for security because organizations can automate consistent security configurations.

### Examples

- **Terraform:** Creates networks with defined security settings.
- **Ansible:** Applies secure configurations to servers.
- **Kubernetes:** Manages containerized applications and security policies.
- **Argo CD:** Helps ensure deployed application configurations match approved Git configurations.

However, automation does not automatically guarantee security. Misconfigured infrastructure or insecure deployment configurations can still introduce vulnerabilities.

# 6. CompTIA Security+ Exam Perspective

Understand these technologies and their purposes:

| Technology | Remember                                       |
| ---------- | ---------------------------------------------- |
| Terraform  | Infrastructure provisioning using IaC.         |
| Ansible    | Configuration management and automation.       |
| Kubernetes | Container orchestration.                       |
| Argo CD    | GitOps and continuous delivery for Kubernetes. |

### Easy Way to Remember

- **Terraform** = Create machines.
- **Ansible** = Configure machines.
- **Kubernetes** = Deploy and manage containers.
- **Argo CD** = Manage application releases.

# 8. Key Takeaway

Remember the complete workflow:

**Terraform → Ansible → Kubernetes → Argo CD**

1. **Terraform** creates the infrastructure.
2. **Ansible** configures the machines.
3. **Kubernetes** deploys and manages containers.
4. **Argo CD** manages application releases.

**The Most Important Concept:**

IaC and orchestration work together to automate the entire lifecycle of IT infrastructure and applications, from provisioning resources to configuring systems and deploying software.
