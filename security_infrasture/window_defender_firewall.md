# Windows Defender Firewall

## 1. Definition

**Windows Defender Firewall (Microsoft Defender Firewall)** is a built-in security feature in Microsoft Windows that monitors and controls incoming and outgoing network traffic based on predefined firewall rules.

**Main Purpose:**

- Protects computers from unauthorized network access.
- Allows or blocks network connections based on firewall rules.
- Helps prevent potentially harmful network connections.

## 2. How Does It Work?

Windows Defender Firewall checks network traffic against its configured firewall rules before allowing or blocking connections.

It controls two types of traffic:

- **Inbound Traffic:** Network traffic coming into your computer.
- **Outbound Traffic:** Network traffic leaving your computer.

**Example:**

- Someone tries to access your computer through an unauthorized connection → Firewall can block it.
- An application tries to communicate with an external server → Firewall checks whether the connection is allowed.

## 3. Main Functions

| Function             | Explanation                                                       |
| -------------------- | ----------------------------------------------------------------- |
| Traffic Filtering    | Filters incoming and outgoing network traffic.                    |
| Access Control       | Allows or blocks network connections based on firewall rules.     |
| Port Filtering       | Controls access to specific ports (e.g., 22, 80, 443).            |
| IP Address Filtering | Allows or blocks traffic from specific IP addresses.              |
| Application Control  | Controls which applications can communicate through the firewall. |
| Network Protection   | Helps prevent unauthorized network access.                        |

## 4. Three Network Profiles

Windows Defender Firewall has three network profiles:

### 1. Public Network

- Used when connecting to untrusted networks, such as public Wi-Fi at airports or coffee shops.
- Generally uses stricter network access settings.
- Helps prevent other devices from accessing your computer.

### 2. Private Network

- Used for trusted networks, such as home networks.
- Allows more network discovery and file sharing if configured.
- Suitable for trusted devices.

### 3. Domain Network

- Used when a computer is connected to an Active Directory domain network.
- Typically managed by an organization's network administrator.
- Firewall settings can be controlled through Group Policy.

## 5. Example: Blocking an Incoming Connection

Imagine you are running an SSH server on your Windows computer.

SSH normally uses TCP port 22.

You want to prevent other computers from connecting to your SSH server.

You can create a Windows Defender Firewall rule:

| Setting   | Value   |
| --------- | ------- |
| Rule Type | Port    |
| Protocol  | TCP     |
| Port      | 22      |
| Direction | Inbound |
| Action    | Block   |

**Result:** Windows Defender Firewall blocks matching incoming TCP connections to port 22.

## 6. How to Open Windows Defender Firewall

**Method 1: Using Run**

1. Press `Windows + R`.
2. Type `wf.msc`.
3. Press Enter.
4. Windows Defender Firewall with Advanced Security will open.

**Main Sections:**

| Section                   | Explanation                                    |
| ------------------------- | ---------------------------------------------- |
| Inbound Rules             | Control incoming network traffic.              |
| Outbound Rules            | Control outgoing network traffic.              |
| Connection Security Rules | Configure IPsec connection security.           |
| Monitoring                | View firewall rules and security associations. |

## 7. Windows Defender Firewall vs. Network Firewall

| Windows Defender Firewall                    | Network Firewall                           |
| -------------------------------------------- | ------------------------------------------ |
| Installed on an individual Windows computer. | Usually protects an entire network.        |
| Protects the host computer.                  | Protects multiple devices on a network.    |
| Example: Microsoft Defender Firewall.        | Examples: Cisco ASA, FortiGate, Palo Alto. |
| Host-based firewall.                         | Typically network-based firewall.          |

**Important:** Windows Defender Firewall is a host-based firewall because it protects an individual computer rather than an entire network.

## 8. Key Terms to Remember

| Term                | Meaning                                                  |
| ------------------- | -------------------------------------------------------- |
| Host-based Firewall | A firewall installed on an individual device.            |
| Inbound Rule        | Controls incoming network traffic.                       |
| Outbound Rule       | Controls outgoing network traffic.                       |
| Allow               | Permits matching network traffic.                        |
| Block               | Denies matching network traffic.                         |
| Firewall Profile    | Defines firewall settings for a particular network type. |

## 9. Summary

- Windows Defender Firewall is a built-in Windows security feature.
- It monitors and filters incoming and outgoing network traffic.
- It uses firewall rules to allow or block connections.
- It has three network profiles: Public, Private, and Domain.
- It is classified as a host-based firewall.
