# Terraform – Three-Tier Web Application Infrastructure

This topic demonstrates a practical example of **Infrastructure as Code (IaC) using Terraform**.

The main idea is that you can use approximately 30 lines of Terraform configuration (HCL) to define an entire **three-tier web application environment** instead of manually creating and configuring every infrastructure resource.

# 1. What Is Terraform?

**Terraform** is an Infrastructure as Code (IaC) tool developed by HashiCorp.

Terraform allows administrators and engineers to define infrastructure using configuration files written in **HCL (HashiCorp Configuration Language)**.

Instead of manually creating:

- Virtual networks.
- Subnets.
- Internet gateways.
- Load balancers.
- Web servers.
- Application servers.
- Databases.
- Firewall rules.

You describe the desired infrastructure in Terraform configuration files, and Terraform works with the cloud provider to create and manage those resources.

### Important Terminology

| Term      | Meaning                                                                  |
| --------- | ------------------------------------------------------------------------ |
| Terraform | Infrastructure as Code tool.                                             |
| HCL       | HashiCorp Configuration Language.                                        |
| `.tf`     | Common file extension for Terraform configuration files.                 |
| Provider  | Plugin that allows Terraform to communicate with a platform such as AWS. |
| Resource  | An infrastructure component Terraform manages.                           |

# 2. What Is a Three-Tier Web Application?

A **three-tier architecture** separates a web application into three layers.

### A. Presentation Tier

**Web servers** display the website to users.

### B. Application Tier

**Application servers** process business logic and requests.

### C. Data Tier

**Databases** store and retrieve application data.

### Example: E-commerce Website

| Tier         | Example            | Responsibility                          |
| ------------ | ------------------ | --------------------------------------- |
| Presentation | Web server         | Displays products and website pages.    |
| Application  | Application server | Processes orders and business logic.    |
| Data         | Database           | Stores customers, products, and orders. |

### Simple Way to Remember

- **Presentation Tier** = What users see.
- **Application Tier** = How the application works.
- **Data Tier** = Where information is stored.

# 3. Understanding the Infrastructure Components

The architecture includes eight infrastructure components.

## A. Virtual Network

A **virtual network** is a software-defined network that connects and organizes cloud resources.

For example, AWS provides a service called **VPC (Virtual Private Cloud)**.

Imagine an organization wants to build an e-commerce website. It creates a VPC to contain its:

- Web servers.
- Application servers.
- Database.
- Load balancer.

The VPC provides an isolated networking environment for these resources.

**Terraform automatically creates the virtual network based on the configuration file.**

## B. Public and Private Subnets

A **subnet** is a smaller network segment inside a larger network.

There are two important subnet types.

### Public Subnet

A public subnet contains resources that need direct internet connectivity through an appropriate internet gateway and routing configuration.

Examples:

- Public-facing load balancers.
- Public web servers, when required by the architecture.

### Private Subnet

A private subnet contains resources that should not be directly accessible from the public internet.

Examples:

- Application servers.
- Database servers.

### Public Subnet vs. Private Subnet

| Public Subnet                            | Private Subnet                                       |
| ---------------------------------------- | ---------------------------------------------------- |
| Can have a route to an internet gateway. | Does not have a direct route to an internet gateway. |
| Can host public-facing resources.        | Commonly hosts internal resources.                   |
| Example: Internet-facing load balancer.  | Example: Database server.                            |

**Security Benefit:** Keeping application and database servers in private subnets reduces their direct exposure to internet-based attacks.

## C. Internet Gateway (IGW)

An **Internet Gateway (IGW)** is a component that enables communication between a VPC and the internet when the appropriate routes and security rules are configured.

### Example

Imagine a customer wants to visit an e-commerce website.

1. The customer sends an HTTPS request.
2. The request reaches the organization's public-facing infrastructure.
3. The internet gateway provides the VPC's internet connectivity.
4. The request reaches the appropriate public-facing resource.

**Important:** Simply creating an internet gateway does not automatically make every server publicly accessible. Routing, public IP addressing, and security rules must also be configured.

## D. Load Balancer

A **load balancer** distributes incoming requests across multiple servers.

### Example

Imagine an e-commerce website receives 30,000 requests.

Instead of sending all requests to one web server, the load balancer distributes them:

- Web Server 1 → 10,000 requests.
- Web Server 2 → 10,000 requests.
- Web Server 3 → 10,000 requests.

### Benefits

- Prevents one server from becoming overloaded.
- Improves application availability.
- Improves performance.
- Supports scalability.

**Example Technology:** AWS Elastic Load Balancing (ELB).

## E. Web Servers

A **web server** receives HTTP/HTTPS requests from users and delivers website content or forwards requests to application services.

### Example

When you visit an e-commerce website:

1. Your browser sends an HTTPS request.
2. The load balancer forwards the request to an available web server.
3. The web server delivers the website page or communicates with the application tier.

### Examples of Web Server Software

- Apache HTTP Server.
- Nginx.
- Microsoft IIS.

**In this architecture:** Web servers belong to the Presentation Tier.

## F. Application Servers

An **application server** executes the application's business logic and processes requests.

### Example

Imagine you purchase a laptop from an e-commerce website.

The application server handles tasks such as:

- Processing the order.
- Calculating the total price.
- Checking product availability.
- Applying discounts.
- Communicating with the database.

### Examples of Application Technologies

- Java Spring Boot.
- Node.js.
- Python Django.

**In this architecture:** Application servers belong to the Application Tier.

## G. Managed Database

A **managed database** is a database service maintained by a cloud provider.

Instead of manually installing and maintaining a database server, the cloud provider handles many administrative responsibilities.

### Example: AWS RDS

AWS RDS can help manage:

- Database backups.
- Software updates.
- Database maintenance.
- Infrastructure availability.

An e-commerce website might store:

- Customer information.
- Product information.
- Orders.
- Transaction records.

**In this architecture:** The database belongs to the Data Tier.

### Examples of Managed Database Services

- AWS RDS.
- Azure SQL Database.
- Google Cloud SQL.

## H. Firewall Rules

**Firewall rules** control which network traffic is allowed or denied.

### Example

An organization might configure these rules:

| Source              | Destination         | Port     | Action |
| ------------------- | ------------------- | -------- | ------ |
| Internet            | Load balancer       | TCP 443  | Allow  |
| Load balancer       | Web servers         | TCP 443  | Allow  |
| Web servers         | Application servers | TCP 8080 | Allow  |
| Application servers | Database            | TCP 3306 | Allow  |
| Internet            | Database            | Any      | Deny   |

_The ports above are illustrative examples._

**Security Benefit:** Firewall rules help prevent unauthorized users from directly accessing internal application and database servers.

# 4. How Does Everything Work Together?

Imagine an organization wants to launch an e-commerce website using AWS and Terraform.

### Step-by-Step Workflow

1. A customer opens the e-commerce website.
2. The request enters the AWS VPC through the internet gateway and appropriate network routes.
3. The load balancer receives the incoming HTTPS request.
4. The load balancer forwards the request to an available web server.
5. The web server communicates with an application server.
6. The application server processes the request.
7. The application server retrieves or updates information in the managed database.
8. The response travels back to the customer.

Meanwhile, firewall rules control which components can communicate with each other.

# 5. How Does Terraform Create All These Resources?

Instead of manually creating all eight components in the AWS console, an administrator defines them in Terraform configuration files.

### Example Terraform Configuration

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}

resource "aws_subnet" "private" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.2.0/24"
}
```

This simplified example defines:

- One Virtual Private Cloud (VPC).
- One public subnet.
- One private subnet.

Terraform uses these declarations to manage the resources through AWS.

### Important Terraform Commands

| Command              | Purpose                                                                       |
| -------------------- | ----------------------------------------------------------------------------- |
| `terraform init`     | Initializes the Terraform working directory and downloads required providers. |
| `terraform fmt`      | Formats Terraform configuration files.                                        |
| `terraform validate` | Checks whether the configuration is syntactically valid.                      |
| `terraform plan`     | Shows the proposed infrastructure changes.                                    |
| `terraform apply`    | Applies the changes and provisions infrastructure.                            |
| `terraform destroy`  | Destroys infrastructure managed by the configuration.                         |

**Important:** The slide's approximately 30 lines is an illustration of how concise IaC can be. A complete production-ready three-tier environment usually requires more configuration, including networking, routing, security, resource dependencies, and database settings.

# 6. Security+ Exam Perspective

For CompTIA Security+ SY0-701, understand these relationships:

| Component          | Main Purpose                                                |
| ------------------ | ----------------------------------------------------------- |
| Terraform          | Automates infrastructure provisioning.                      |
| HCL                | Language used to write Terraform configurations.            |
| Virtual Network    | Connects and organizes cloud resources.                     |
| Public Subnet      | Hosts resources designed for public connectivity.           |
| Private Subnet     | Isolates internal resources from direct internet access.    |
| Internet Gateway   | Enables VPC internet connectivity with appropriate routing. |
| Load Balancer      | Distributes incoming traffic across servers.                |
| Web Server         | Delivers website content and handles HTTP/HTTPS requests.   |
| Application Server | Processes application logic.                                |
| Managed Database   | Stores and manages application data.                        |
| Firewall Rules     | Control allowed and denied network traffic.                 |

### Important Security Concepts

- **Network Segmentation:** Separating infrastructure into different network segments.
- **Least Privilege:** Allowing only the necessary access.
- **Defense in Depth:** Using multiple layers of security controls.
- **Infrastructure as Code:** Managing infrastructure through configuration files.

# 8. Key Takeaway

Remember these concepts:

- **Terraform** = Automatically creates and manages infrastructure.
- **HCL** = Language used to describe infrastructure.
- **VPC** = Main virtual network environment.
- **Public Subnet** = Hosts publicly accessible resources.
- **Private Subnet** = Hosts internal resources.
- **Internet Gateway** = Connects a VPC to the internet when properly configured.
- **Load Balancer** = Distributes incoming traffic.
- **Web Server** = Delivers website content.
- **Application Server** = Processes business logic.
- **Managed Database** = Stores application information.
- **Firewall Rules** = Control network communication.

**The most important takeaway:**

Terraform allows an organization to describe an entire three-tier web application environment using HCL configuration files and automatically provision the required cloud infrastructure instead of creating everything manually.
