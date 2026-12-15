# GitOps (Git-based Operations)

**GitOps** is a modern approach to managing and provisioning infrastructure and applications where the desired state of the system is stored in a Git repository.

The main idea is:

Instead of manually configuring infrastructure or applications, you store the desired configuration in Git. Automated tools continuously check the actual environment and synchronize it with the configuration stored in Git.

## 1. What Is GitOps?

**GitOps** is an approach that uses Git as the central source of truth for infrastructure and application configurations.

### In Simple Words

- Git stores what you want your infrastructure to look like.
- Automation tools read the configuration from Git.
- The tools compare the desired state with the actual state.
- They synchronize the environment with the desired configuration.

### Example

Imagine an organization wants to deploy an e-commerce application.

The desired infrastructure includes:

- 3 application containers.
- 2 web server containers.
- 1 database.
- Specific network configurations.

Instead of manually configuring everything, the administrator stores these requirements in a Git repository.

An automation tool reads the repository and helps ensure the actual environment matches the desired configuration.

## 2. Understanding the Three Important Concepts

### A. Git Repository

A **Git repository** is a place where files, configuration changes, and version history are stored and managed.

For example, an organization might store:

- Kubernetes configuration files.
- Infrastructure configuration files.
- Application deployment configurations.
- Security policies.

### Popular Git Platforms

- GitHub
- GitLab
- Bitbucket

### B. Desired State

**Desired state** describes how you want your infrastructure or application to look and operate.

For example:

```yaml
replicas: 3
image: nginx
```

This configuration describes a desired state:

- Run 3 application replicas.
- Use the Nginx container image.

### C. Actual State

**Actual state** describes what is currently running in the real environment.

For example:

| Configuration        | Desired State | Actual State |
| -------------------- | ------------: | -----------: |
| Application replicas |             3 |            2 |
| Container image      |         nginx |        nginx |
| Application status   |       Running |      Running |

There is a difference between the desired and actual states because only two replicas are currently running.

A GitOps tool can detect this difference and attempt to restore the desired state.

## 3. How Does GitOps Work?

Imagine a developer wants to update an application.

### Step 1: Developer Updates Configuration

Changes application configuration files.

### Step 2: Push Changes to Git

Git stores the updated desired configuration.

### Step 3: GitOps Tool Detects Changes

Compares desired state with actual state.

### Step 4: Synchronize the Environment

Applies the required changes to the environment.

## 4. Example: What Happens If Someone Deletes a Container?

Imagine your company wants to maintain three application containers.

Your Git repository specifies:

```yaml
replicas: 3
```

However, someone accidentally deletes one container.

Now:

|               | Number of Containers |
| ------------- | -------------------: |
| Desired State |                    3 |
| Actual State  |                    2 |

A GitOps tool such as Argo CD can detect the difference.

Kubernetes can then create another container to restore the desired number of replicas.

**Desired state restored:** The environment returns to three running replicas, assuming the necessary resources are available and the workload can be scheduled.

**Important:** GitOps detects and reconciles configuration drift; Kubernetes performs the actual container management.

## 5. What Is the Relationship Between GitOps and Argo CD?

**Argo CD** is a popular GitOps tool for Kubernetes.

Argo CD continuously monitors Git repositories and compares their desired configuration with the actual Kubernetes environment.

### Example

1. Developer changes the Kubernetes configuration in Git.
2. Argo CD detects the change.
3. Argo CD identifies differences between Git and Kubernetes.
4. Argo CD synchronizes Kubernetes with the desired configuration.

This is why Argo CD is commonly used for GitOps.

## 6. GitOps vs. Infrastructure as Code (IaC)

These concepts are related but have different focuses.

| Infrastructure as Code (IaC)                         | GitOps                                                                 |
| ---------------------------------------------------- | ---------------------------------------------------------------------- |
| Defines infrastructure using code.                   | Uses Git as the source of truth for desired configuration.             |
| Focuses on provisioning and managing infrastructure. | Focuses on maintaining the desired state through Git-driven workflows. |
| Example: Terraform.                                  | Example: Argo CD.                                                      |
| Can work without GitOps.                             | Commonly uses IaC and declarative configuration.                       |

**Important:** IaC and GitOps can work together. Terraform configurations can be stored in Git, while GitOps tools such as Argo CD can manage Kubernetes application configurations.

## 7. Why Is GitOps Important in Cybersecurity?

GitOps can improve security and configuration management.

| Benefit                       | Explanation                                                              |
| ----------------------------- | ------------------------------------------------------------------------ |
| Version Control               | Tracks configuration changes over time.                                  |
| Accountability                | Helps identify who changed a configuration.                              |
| Consistency                   | Helps maintain consistent configurations.                                |
| Auditability                  | Provides a history of infrastructure and application changes.            |
| Configuration Drift Detection | Identifies differences between desired and actual configurations.        |
| Controlled Changes            | Git review and approval processes can help prevent unauthorized changes. |

**Security Consideration:** Git repositories must be protected. Never commit passwords, API keys, private keys, or other secrets in plaintext.

## 8.

Understand these important terms:

| Concept             | Meaning                                                                    |
| ------------------- | -------------------------------------------------------------------------- |
| GitOps              | Managing infrastructure and applications using Git as the source of truth. |
| Git Repository      | Stores configuration files and version history.                            |
| Desired State       | How you want the environment to look.                                      |
| Actual State        | How the environment currently looks.                                       |
| Configuration Drift | Difference between desired and actual configurations.                      |
| Argo CD             | GitOps tool that synchronizes Kubernetes with Git.                         |

### Easy Way to Remember

- **Git** = Stores configuration.
- **Desired State** = What you want.
- **Actual State** = What currently exists.
- **GitOps** = Keeps the environment aligned with Git.
- **Argo CD** = Helps synchronize Kubernetes with Git.

## 10. Key Takeaway

Remember:

- **GitOps** = Uses Git as the source of truth.
- **Git Repository** = Stores configuration and version history.
- **Desired State** = What you want.
- **Actual State** = What currently exists.
- **Configuration Drift** = Difference between desired and actual states.
- **Argo CD** = Synchronizes Kubernetes with Git.

**The Most Important Concept:**

GitOps allows organizations to manage infrastructure and applications through Git. Automated tools compare the desired configuration stored in Git with the actual environment and synchronize them to maintain consistency.
