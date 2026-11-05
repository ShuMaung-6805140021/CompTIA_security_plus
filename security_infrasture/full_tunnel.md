## Full Tunnel VPN

**Definition:**

Full Tunnel VPN is a VPN configuration that routes **all network traffic from a client's device through the VPN tunnel** to the organization's VPN gateway.

All traffic, including Internet traffic and traffic destined for the company's private network, passes through the VPN connection.

### 1. Real-World Example

Imagine you are working from home and connect your laptop to your company's VPN.

Normally, you want to access two things:

- Company's internal resources (file servers, databases, applications).
- Public websites (Google, YouTube, etc.).

With Full Tunnel VPN:

- Traffic to company servers travels through the VPN tunnel.
- Traffic to public websites also travels through the VPN tunnel.
- Your company's VPN gateway handles the traffic before it reaches its destination.

### 2. How Does Full Tunnel VPN Work?

1. Your laptop connects to the Internet.
2. You establish a VPN connection to the company's VPN gateway.
3. The VPN creates an encrypted tunnel.
4. All network traffic from your laptop is routed through this tunnel.
5. The company VPN gateway receives and decrypts the traffic.
6. The gateway forwards traffic to the appropriate destination, such as internal company servers or public websites.

### 3. Full Tunnel VPN Architecture

```text
              Remote Employee
                   (Laptop)
                      |
                  VPN Client
                      |
                Public Internet
                      |
             Encrypted VPN Tunnel
                      |
             Company VPN Gateway
                      |
              Company Network
                      |
             +--------+--------+
             |                 |
        Internal Servers   Internet Access
             |                 |
         Databases         Google / YouTube
         File Servers      Other Websites
```

### 4. Important Characteristics

| Feature                | Description                                                             |
| ---------------------- | ----------------------------------------------------------------------- |
| Traffic Routing        | Routes all client network traffic through the VPN tunnel.               |
| Encryption             | Protects traffic traveling through the VPN tunnel.                      |
| Security               | Provides centralized traffic inspection and security control.           |
| Internet Traffic       | Routed through the organization's VPN gateway.                          |
| Private Network Access | Allows access to internal company resources.                            |
| Usage                  | Organizations that require centralized security monitoring and control. |

### 5. Advantages of Full Tunnel VPN

- Provides centralized control over network traffic.
- Allows organizations to inspect and monitor Internet traffic.
- Helps enforce company security policies.
- Protects traffic traveling through the VPN tunnel.
- Reduces the risk of employees bypassing company security controls.

### 6. Disadvantages of Full Tunnel VPN

- Can consume more company network bandwidth.
- May increase latency because traffic travels through the company VPN gateway.
- Can create additional workloads for VPN gateways.
- Internet access may become slower if the company VPN infrastructure is overloaded.

### 7. Full Tunnel VPN vs Split Tunnel VPN

| Feature                 | Full Tunnel VPN                                        | Split Tunnel VPN                              |
| ----------------------- | ------------------------------------------------------ | --------------------------------------------- |
| Traffic Routing         | All traffic goes through the VPN.                      | Only selected traffic goes through the VPN.   |
| Company Resources       | Uses VPN tunnel                                        | Uses VPN tunnel                               |
| Public Internet Traffic | Uses VPN tunnel                                        | Usually goes directly to the Internet         |
| Security                | More centralized control                               | Less centralized control                      |
| Bandwidth Usage         | Higher company bandwidth usage                         | Lower company bandwidth usage                 |
| Performance             | May introduce additional latency                       | Often faster for direct Internet traffic      |
| Usage                   | Organizations requiring centralized traffic inspection | Organizations allowing direct Internet access |

### 8. Exam Tips

Remember these key points:

- **Full Tunnel VPN** = All client traffic travels through the VPN tunnel.
- **Encryption** = Protects traffic traveling through the VPN tunnel.
- **Centralized Control** = Organization can inspect and manage traffic.
- **Internet Traffic** = Also passes through the company VPN gateway.
- **Main Advantage** = Better centralized security control.
- **Main Disadvantage** = Higher bandwidth usage and potentially increased latency.

**Exam Definition:**

Full Tunnel VPN routes all network traffic from a client device through an encrypted VPN tunnel to the organization's VPN gateway, allowing centralized security monitoring and control.
