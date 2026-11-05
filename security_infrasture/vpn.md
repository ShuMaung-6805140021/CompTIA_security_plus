## Virtual Private Network (VPN)

**Definition:**

A Virtual Private Network (VPN) is a technology that extends a private network across a public network (such as the Internet), allowing users to securely send and receive data as if they were directly connected to the private network.

In simple words, a VPN creates a secure connection (tunnel) between your device and another network over the Internet.

### 1. Why Do We Need a VPN?

Imagine you are working from home, but your company has an internal network that can only be accessed from the office.

You need to access company resources, such as:

- Internal company servers.
- Shared files and folders.
- Internal applications.
- Company databases.

Instead of physically going to the office, you can use a VPN to securely connect to the company's private network through the Internet.

### 2. How Does a VPN Work?

Imagine you are using your laptop at home.

1. Your laptop connects to the Internet.
2. You establish a VPN connection to your company's VPN server.
3. The VPN creates an encrypted tunnel between your laptop and the company network.
4. Your data travels through this protected tunnel.
5. The company VPN server receives and decrypts the data.
6. You can securely access authorized company resources.

### 3. Important VPN Components

| Component      | Explanation                                                      |
| -------------- | ---------------------------------------------------------------- |
| VPN Client     | Software or device that initiates the VPN connection.            |
| VPN Server     | Receives and manages VPN connections.                            |
| VPN Tunnel     | Protected communication path between VPN endpoints.              |
| Encryption     | Protects data from being read by unauthorized parties.           |
| Authentication | Verifies the identity of users or devices connecting to the VPN. |

### 4. Types of VPN

| Type              | Explanation                                                                | Example                                                        |
| ----------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Remote Access VPN | Allows individual users to securely connect to a private network remotely. | Employee working from home.                                    |
| Site-to-Site VPN  | Connects two or more separate networks over the Internet.                  | Connecting a company's Bangkok office to its Singapore office. |

### 5. Remote Access VPN vs Site-to-Site VPN

**Remote Access VPN:**

- Connects an individual device to a private network.
- Commonly used by employees working remotely.
- Example: An employee connects their laptop to the company's internal network from home.

**Site-to-Site VPN:**

- Connects two or more separate private networks.
- Commonly used by organizations with multiple office locations.
- Example: Connecting a company's Bangkok office network to its Singapore office network.

### 6. Common VPN Protocols

| Protocol    | Description                                                                    |
| ----------- | ------------------------------------------------------------------------------ |
| IPsec       | Provides authentication, encryption, and integrity protection at the IP layer. |
| SSL/TLS VPN | Uses TLS to establish secure remote-access connections.                        |
| WireGuard   | Modern VPN protocol designed to be simple and efficient.                       |
| OpenVPN     | Open-source VPN protocol that uses SSL/TLS technology.                         |
| L2TP/IPsec  | Combines L2TP tunneling with IPsec security.                                   |

### 7. Why Is VPN Important?

- Protects data while traveling across public networks.
- Provides secure remote access to company resources.
- Connects geographically separated office networks.
- Uses encryption to protect transmitted information.
- Provides authentication to prevent unauthorized access.

### 8. Exam Tips

Remember these key points:

- **VPN** = Virtual Private Network.
- **Public Network** = Usually the Internet.
- **Private Network** = An organization's internal network.
- **VPN Tunnel** = Protected communication path between VPN endpoints.
- **Encryption** = Protects data from unauthorized reading.
- **Remote Access VPN** = Connects individual users to a private network.
- **Site-to-Site VPN** = Connects separate private networks.

**Exam Definition:**

A VPN extends a private network over a public network, creating a secure connection that enables users or networks to send and receive data while protecting their communications.
