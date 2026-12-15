# Infrastructure as Code (IaC)

**Infrastructure as Code (IaC)** is an important concept in cloud computing, DevOps, and IT automation.

The main idea is:

Instead of manually creating servers, networks, and storage, you describe the infrastructure you want using code. An automation tool reads that code and creates the infrastructure for you.

## 1. What Is Infrastructure as Code (IaC)?

**Infrastructure as Code (IaC)** is the practice of defining, configuring, and managing IT infrastructure using machine-readable configuration files instead of manually configuring everything.

### Traditional Infrastructure Management

- An administrator manually creates a server.
- Manually configures networking.
- Manually creates storage.
- Manually configures security settings.

### Infrastructure as Code

- An administrator writes a configuration file.
- An IaC tool reads the file.
- The tool automatically creates and configures the infrastructure.

**Example:**

Instead of manually creating 10 virtual machines in AWS, you can describe the 10 machines in a Terraform configuration file and let Terraform create them.

## 2. Understanding the Three Important Parts of IaC

There are three important ideas to understand.

### A. Infrastructure Can Be Described as What You Want It to Look Like

This means you describe the desired final state of your infrastructure.

For example, imagine you want to create:

- 3 virtual machines.
- 1 virtual network.
- 1 firewall.
- 2 storage volumes.

Instead of manually creating each resource, you describe these requirements in a configuration file.

The IaC tool then works to make the actual infrastructure match your desired configuration.

This is called **Desired State Configuration**.

### B. Text-Based Configuration File

A **text-based configuration file** is a file containing instructions or declarations about the infrastructure you want.

For example, Terraform uses files with the `.tf` extension.

### Example Terraform Configuration

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
}
```

Let's understand this example:

| Code            | Meaning                                    |
| --------------- | ------------------------------------------ |
| `resource`      | Defines an infrastructure resource.        |
| `aws_instance`  | Specifies an AWS virtual machine resource. |
| `web_server`    | Name given to this resource in Terraform.  |
| `ami`           | Specifies the Amazon Machine Image.        |
| `instance_type` | Specifies the virtual machine size/type.   |

This configuration describes an AWS virtual machine.

Terraform can use this configuration to provision the server.

**Note:** The AMI ID above is an illustrative placeholder, not a guaranteed valid AWS image.

### C. Written in a Declarative Language

A **declarative language** describes WHAT you want the system to achieve rather than specifying every individual step required to achieve it.

Imagine you want three virtual machines.

**Declarative Approach:**

You tell Terraform:

"I want three virtual machines."

Terraform determines what actions are needed to achieve that desired state.

```text
Desired number of servers = 3
```

The tool determines how to achieve the desired result.

**Imperative Approach:**

You tell a script exactly what to do:

1. Create the first virtual machine.
2. Create the second virtual machine.
3. Create the third virtual machine.

```text
1. Create server 1
2. Create server 2
3. Create server 3
```

You specify the individual steps to execute.

### Declarative vs. Imperative

| Declarative                                | Imperative                               |
| ------------------------------------------ | ---------------------------------------- |
| Describes WHAT you want.                   | Describes HOW to do it.                  |
| Focuses on the desired final state.        | Focuses on individual steps or commands. |
| The tool determines the necessary actions. | You specify the actions to execute.      |
| Example: Terraform.                        | Example: A step-by-step shell script.    |

**Important:** Terraform is commonly associated with declarative IaC, while tools such as Ansible support both declarative and imperative approaches.

## 3. How Does Infrastructure as Code Work?

Imagine an organization wants to build a cloud environment using AWS.

### Step 1: Write Configuration File

Define the desired infrastructure using Terraform code.

### Step 2: IaC Tool Reads the File

Terraform analyzes the configuration and determines what changes are required.

### Step 3: Communicate with Cloud Provider

Terraform uses the AWS provider to request infrastructure resources.

The infrastructure resources may include:

- Servers.
- Networks.
- Firewalls.
- Storage.

### Step 4: Infrastructure Created

The actual infrastructure is configured to match the desired state.

## 4. Technologies Used for Infrastructure as Code

These are important technologies to recognize.

### A. Terraform

**Terraform** is used to define and provision infrastructure through configuration files.

Example:

- Creating AWS servers.
- Creating networks.
- Creating storage.

### B. AWS CloudFormation

**AWS CloudFormation** is an AWS service used to create and manage AWS infrastructure using templates.

### C. Ansible

**Ansible** automates:

- Server configuration.
- Software installation.
- Infrastructure management.

## 5. Benefits of Infrastructure as Code

| Benefit             | Explanation                                            |
| ------------------- | ------------------------------------------------------ |
| Automation          | Creates infrastructure automatically.                  |
| Consistency         | Uses the same configuration every time.                |
| Scalability         | Easily creates additional infrastructure resources.    |
| Version Control     | Tracks infrastructure changes using Git.               |
| Reusability         | Reuses configuration files for different environments. |
| Reduced Human Error | Minimizes manual configuration mistakes.               |
| Speed               | Deploys infrastructure much faster.                    |

## 6. Why Is IaC Important in Cybersecurity?

Infrastructure as Code is also important in cybersecurity.

For example, imagine an organization wants every cloud server to follow specific security requirements.

It can define configurations such as:

- Only allow authorized network traffic.
- Disable unnecessary ports.
- Require encrypted storage.
- Configure secure network access.
- Apply consistent security settings.

These configurations can be reused when creating new infrastructure.

### Security Risks of IaC

Incorrect configurations can also create security vulnerabilities.

For example:

An IaC file that accidentally allows unrestricted inbound traffic could expose a server to the internet.

Therefore, organizations should review and scan IaC configurations before deploying them.

## 7. CompTIA Security+ Exam Perspective

Understand these important concepts:

| Concept                      | Meaning                                                       |
| ---------------------------- | ------------------------------------------------------------- |
| Infrastructure as Code (IaC) | Managing infrastructure using code or configuration files.    |
| Declarative                  | Describes what the desired final state should look like.      |
| Imperative                   | Describes the specific steps to perform.                      |
| Configuration File           | A file that defines infrastructure requirements.              |
| Desired State                | The final configuration that the infrastructure should match. |
| Automation                   | Automatically performs infrastructure tasks.                  |

### Important Technologies to Remember

- **Terraform** → Infrastructure as Code.
- **AWS CloudFormation** → AWS infrastructure provisioning.
- **Ansible** → Configuration management and automation.

### Answer Key

1. B — Managing infrastructure using code and configuration files.
2. A — What you want the final result to look like.
3. B — Terraform.
4. B — Track and manage configuration changes.
5. A — Declarative.

## 9. Key Takeaway

Remember:

- **Infrastructure as Code (IaC)** = Manage infrastructure using code.
- **Configuration File** = Describes the infrastructure you want.
- **Declarative** = Defines WHAT you want.
- **Imperative** = Defines HOW to do it.
- **Terraform** = A popular IaC tool.

**The most important concept:**

Instead of manually configuring infrastructure, organizations describe their desired infrastructure in code, and an IaC tool automatically creates and manages it.

## Store it in git

## Review it as code

## Roll it back
