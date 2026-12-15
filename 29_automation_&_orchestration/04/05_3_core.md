# Three Core Categories of IT Infrastructure Resources

The three core categories of IT infrastructure resources that organizations need to build and operate modern IT environments are:

1. **Servers**
2. **Networks**
3. **Storage**

These resources work together to support applications, websites, databases, and cloud services.

# 1. Servers

A **server** is a computer or computing environment that provides services, resources, or applications to other computers (clients).

There are two types of server resources discussed here:

## A. Virtual Machines (VMs)

A **Virtual Machine (VM)** is a software-based computer that runs its own operating system and applications using resources from a physical machine.

### Example

Imagine a company has one powerful physical server.

Using virtualization, it can create multiple virtual machines on that physical server:

- VM 1 → Windows Server
- VM 2 → Ubuntu Linux
- VM 3 → Database Server
- VM 4 → Web Server

Each VM operates like an independent computer.

### Why Use VMs?

- Run multiple operating systems on one physical server.
- Reduce hardware costs.
- Isolate different workloads.
- Easily create, delete, and manage virtual servers.

## B. Container Hosts

A **container host** is a machine (physical or virtual) that runs and manages containers.

A **container** packages an application together with its dependencies so that it can run consistently across different environments.

### Example

Imagine a company runs three applications:

- Container 1 → Web application
- Container 2 → API application
- Container 3 → Background processing application

All three containers can run on the same container host.

### Technologies to Recognize

- Docker
- Kubernetes (container orchestration)

### Virtual Machine vs Container

| Virtual Machine               | Container                  |
| ----------------------------- | -------------------------- |
| Includes its own guest OS.    | Shares the host OS kernel. |
| Generally heavier.            | Generally lightweight.     |
| Uses a hypervisor.            | Uses a container runtime.  |
| Examples: VMware, VirtualBox. | Example: Docker.           |

# 2. Networks

A **network** connects computers, servers, applications, and other devices so they can communicate and exchange data.

There are four network resources discussed here.

## A. Virtual Networks

A **virtual network** is a software-defined network that allows cloud resources to communicate with each other.

For example, in AWS, a **Virtual Private Cloud (VPC)** provides an isolated virtual network environment.

### Example

Imagine an organization has:

- Web servers.
- Application servers.
- Database servers.

A virtual network allows these servers to communicate securely.

**Example Technologies:**

- AWS VPC
- Azure Virtual Network

## B. Subnets

A **subnet (subnetwork)** is a smaller logical network created by dividing a larger network into smaller network segments.

### Example

Imagine a company has a virtual network with three subnets:

| Subnet                     | Purpose                                |
| -------------------------- | -------------------------------------- |
| Public subnet              | Hosts publicly accessible web servers. |
| Private application subnet | Hosts internal application servers.    |
| Private database subnet    | Hosts database servers.                |

### Why Use Subnets?

- Organize network resources.
- Separate different systems.
- Control network traffic.
- Improve security through network segmentation.

## C. Firewalls

A **firewall** is a security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

### Example

Imagine a company wants to protect its database server.

It configures firewall rules:

- Allow HTTPS traffic (TCP port 443) to the web server.
- Allow database connections only from authorized application servers.
- Block unauthorized incoming connections.

### Types of Firewalls

- Network-based firewall.
- Host-based firewall.
- Next-generation firewall (NGFW).
- Cloud firewall.

**Security+ Exam Tip:** A firewall helps prevent unauthorized network access by filtering traffic according to security rules.

## D. Load Balancers

A **load balancer** distributes incoming network traffic across multiple servers.

### Example

Imagine an e-commerce website receives 90,000 requests.

Instead of sending every request to one server, a load balancer distributes the traffic:

- Server 1 → 30,000 requests.
- Server 2 → 30,000 requests.
- Server 3 → 30,000 requests.

### Benefits of Load Balancers

- Prevents server overload.
- Improves performance.
- Increases availability.
- Helps maintain service reliability.

# 3. Storage

**Storage** refers to the infrastructure used to store, manage, and retrieve data.

There are three storage resources discussed here.

## A. Block Volumes

A **block volume** is a storage device that divides data into fixed-sized blocks and presents them to a server as a disk.

Think of it as an additional hard drive attached to a virtual machine.

### Examples

- Store operating system files.
- Store application data.
- Store database files.

**Example Technology:** AWS EBS (Elastic Block Store).

### Simple Example

Your MacBook has an internal SSD. A virtual machine can also have its own virtual disk through block storage.

## B. Object Storage

**Object storage** stores data as individual objects rather than traditional files on a disk or blocks.

Each object typically contains:

- **Actual data:** The content being stored.
- **Metadata:** Information describing the data.
- **Unique identifier:** Identifies the object.

### Examples

- Images.
- Videos.
- Documents.
- Backup files.
- Log archives.

**Example Technology:** AWS S3 (Simple Storage Service).

### Simple Example

Imagine an e-commerce website where customers upload product images.

The company can store those images in AWS S3 using object storage.

## C. Managed Databases

A **managed database** is a database service operated and maintained by a cloud provider.

Instead of installing, configuring, updating, and maintaining a database server yourself, the cloud provider handles many administrative tasks.

### Responsibilities Handled by the Cloud Provider

- Database installation.
- Software updates.
- Backups.
- Database maintenance.
- Infrastructure availability.

### Example Technologies

- AWS RDS.
- Azure SQL Database.
- Google Cloud SQL.

### Example

Imagine an e-commerce website stores:

- Customer information.
- Product information.
- Orders.
- Payment transaction records.

The application can connect to a managed database to store and retrieve this information.

# 4. How Do These Three Categories Work Together?

Imagine an organization wants to build an e-commerce website.

Here is how the three categories work together:

| Category | Resource          | Responsibility                        |
| -------- | ----------------- | ------------------------------------- |
| Servers  | Virtual machines  | Run the website and applications.     |
| Servers  | Container hosts   | Run containerized applications.       |
| Networks | Virtual networks  | Connect infrastructure resources.     |
| Networks | Subnets           | Separate network environments.        |
| Networks | Firewalls         | Control network traffic.              |
| Networks | Load balancers    | Distribute incoming requests.         |
| Storage  | Block volumes     | Provide disk storage for servers.     |
| Storage  | Object storage    | Store images, videos, and files.      |
| Storage  | Managed databases | Store customer and order information. |

### Example Workflow

1. A customer visits the e-commerce website.
2. The load balancer receives the incoming request.
3. The request is forwarded to an available web server.
4. The web server communicates with the application server.
5. The application server retrieves customer information from the managed database.
6. Product images are retrieved from object storage.
7. The website displays the information to the customer.

# 5. CompTIA Security+ Exam Perspective

For CompTIA Security+ SY0-701, understand the differences between these infrastructure resources.

| Resource         | What You Should Remember                                     |
| ---------------- | ------------------------------------------------------------ |
| Virtual Machine  | A software-based computer with its own guest OS.             |
| Container Host   | A system that runs containers.                               |
| Virtual Network  | Connects cloud infrastructure resources.                     |
| Subnet           | Divides a network into smaller network segments.             |
| Firewall         | Filters network traffic based on security rules.             |
| Load Balancer    | Distributes incoming traffic across servers.                 |
| Block Volume     | Provides block-level disk storage.                           |
| Object Storage   | Stores data as objects with metadata and unique identifiers. |
| Managed Database | A database service maintained by a cloud provider.           |

Remember these three categories:

- **Servers = Computing Power** (run applications and services).
- **Networks = Connectivity** (connect resources and control communication).
- **Storage = Data** (store and retrieve information).

Together, these three categories form the foundation of modern IT infrastructure and cloud computing.
