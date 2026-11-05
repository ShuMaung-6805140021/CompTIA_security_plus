# Jump Server / Jump Box

## 1. Definition

**Jump Server (Jump Box)** is a dedicated server that acts as a secure gateway between administrators and devices located in different security zones within a network.

Its main purpose is to provide a controlled and secure access point for system administrators to manage remote servers, network devices, and other critical systems.

## 2. How Does a Jump Server Work?

A jump server acts as an intermediary between an administrator and a target device.

1. An administrator connects to the jump server.
2. The jump server verifies the administrator's identity through authentication.
3. If authentication succeeds, the administrator gains access to the jump server.
4. The administrator connects from the jump server to an authorized target device.
5. The administrator manages the target device through the jump server.

**Connection Process:**

Administrator → Jump Server → Authorized Target Server

**Example:**

An administrator wants to manage a Linux server located inside a restricted internal network.

- The administrator first connects to the jump server.
- The jump server authenticates the administrator.
- The administrator then connects to the internal Linux server through the jump server.

## 3. Why Do Organizations Use Jump Servers?

| Function               | Explanation                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------- |
| Secure Remote Access   | Provides a controlled gateway for administrators to access internal systems.       |
| Access Control         | Restricts which administrators can access specific devices.                        |
| Network Segmentation   | Helps control access between different security zones.                             |
| Authentication         | Requires administrators to verify their identities before accessing systems.       |
| Activity Logging       | Records administrative activities and access attempts.                             |
| Centralized Management | Provides a central access point for managing multiple servers and network devices. |
| Reduced Attack Surface | Reduces the need to expose internal servers directly to external networks.         |

## 4. Real-World Example

Imagine a company has three network zones:

- **DMZ:** Contains public-facing web servers.
- **Internal Network:** Contains company application servers.
- **Restricted Network:** Contains sensitive database servers.

The administrator needs to manage all three zones.

Instead of allowing direct administrative connections from their workstation to every server, the company uses a jump server.

**Connection Process:**

Administrator → Jump Server → Authorized Target Server

This provides a centralized and controlled access point.

## 5. Jump Server vs Proxy Server

| Jump Server                                              | Proxy Server                                                        |
| -------------------------------------------------------- | ------------------------------------------------------------------- |
| Provides secure administrative access to remote systems. | Acts as an intermediary for client requests to destination servers. |
| Mainly used by system and network administrators.        | Used by regular users, applications, or servers.                    |
| Provides access to servers and network devices.          | Provides traffic forwarding, filtering, and caching.                |
| Focuses on administrative access control.                | Focuses on network communication management.                        |
| Example: Accessing an internal Linux server through SSH. | Example: Controlling employees' access to websites.                 |

## 6. Important Security Practices

- **MFA (Multi-Factor Authentication):** Require additional authentication for administrator access.
- **Least Privilege:** Give administrators only the permissions they need.
- **Logging and Monitoring:** Record administrative activities.
- **Network Segmentation:** Restrict communication between security zones.
- **Patching:** Keep the jump server operating system and software updated.
- **Restricted Access:** Allow connections only from authorized administrators and devices.

## 7. Important CompTIA Security+ Exam Notes

- Jump Server = Dedicated gateway for secure administrative access.
- Also called Jump Box or Bastion Host (in common usage).
- Used to access devices in different network security zones.
- Provides centralized administrative access.
- Helps enforce authentication and access control.
- Supports logging and monitoring of administrative sessions.
- Reduces the need for direct access to internal servers.

**Remember:**

Administrator → Jump Server → Internal Server

**Exam Tip:** If a question describes a dedicated gateway that administrators use to securely access devices in different security zones, the answer is **Jump Server / Jump Box**.
