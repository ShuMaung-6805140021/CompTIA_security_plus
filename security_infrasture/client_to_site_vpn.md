## Client-to-Site VPN (Remote Access VPN)

**Definition:**

A Client-to-Site VPN is a type of VPN that allows an individual device (such as a laptop or smartphone) to securely connect to an organization's private network over a public network (such as the Internet).

It enables remote users to access company resources as if they were physically connected to the organization's internal network.

### 1. Real-World Example

Imagine you work for a company in Bangkok, but you are currently staying at home.

You need to access company resources, such as:

- Internal file servers.
- Company databases.
- Internal applications.
- Shared folders.

Instead of going to the office, you can use a Client-to-Site VPN to securely connect your laptop to the company's private network.

### 2. How Does Client-to-Site VPN Work?

1. An employee works remotely using a laptop.
2. The laptop connects to the Internet.
3. The employee launches VPN client software.
4. The VPN client establishes a secure connection to the company's VPN gateway.
5. The employee authenticates using credentials or another authentication method.
6. An encrypted VPN tunnel is established.
7. The employee can securely access authorized company resources.

### 3. Client-to-Site VPN Architecture

```text
Remote Employee
(Laptop)
    |
VPN Client Software
    |
Public Internet
    |
Encrypted VPN Tunnel
    |
Company VPN Gateway
    |
Company Private Network
    |
    +------ File Server
    |
    +------ Database Server
    |
    +------ Internal Applications
```

### 4. Important Characteristics

| Feature          | Description                                                   |
| ---------------- | ------------------------------------------------------------- |
| Purpose          | Allows individual users to access a private network remotely. |
| Connection       | Device-to-network                                             |
| VPN Client       | Usually required on the user's device.                        |
| VPN Gateway      | Receives and manages remote VPN connections.                  |
| Network          | Uses a public network such as the Internet.                   |
| Security         | Uses encryption and authentication.                           |
| Common Protocols | IPsec, SSL/TLS VPN, OpenVPN, WireGuard                        |
| Usage            | Remote employees accessing company resources.                 |

### 5. Client-to-Site VPN vs Site-to-Site VPN

| Feature      | Client-to-Site VPN           | Site-to-Site VPN                   |
| ------------ | ---------------------------- | ---------------------------------- |
| Connection   | Individual device to network | Network to network                 |
| Endpoint     | VPN client and VPN gateway   | VPN gateways                       |
| Users        | Individual remote users      | Entire office networks             |
| VPN Client   | Usually required             | Not required on individual devices |
| Example      | Employee working from home   | Bangkok office to Singapore office |
| Common Usage | Remote access                | Connecting branch offices          |

### 6. Why Is Client-to-Site VPN Important?

- Allows employees to work remotely.
- Provides secure access to internal company resources.
- Protects data traveling across public networks.
- Supports remote access to company servers and applications.
- Reduces the need for employees to be physically present in the office.

### 7. Exam Tips

Remember these key points:

- **Client-to-Site VPN** = Connects an individual device to an organization's private network.
- **Remote Access VPN** = Another common name for Client-to-Site VPN.
- **VPN Client** = Software used to establish the VPN connection.
- **VPN Gateway** = Device that receives and manages VPN connections.
- **Encrypted Tunnel** = Protects data traveling across the Internet.
- **Common Usage** = Employees accessing company resources remotely.

**Exam Definition:**

A Client-to-Site VPN (Remote Access VPN) allows individual devices to securely connect to an organization's private network over a public network, enabling remote users to access internal company resources.
