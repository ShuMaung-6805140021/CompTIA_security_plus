## Split Tunnel VPN

**Definition:**

Split Tunnel VPN is a VPN configuration that allows a client device to send **some network traffic through the VPN tunnel while sending other traffic directly to the Internet**.

In simple words, only traffic destined for the organization's private network travels through the VPN. Other Internet traffic can bypass the VPN and use the user's regular Internet connection.

### 1. Real-World Example

Imagine you are working from home and connect your laptop to your company's VPN.

You want to access two things:

- Company's internal resources (file servers, databases, applications).
- Public websites (Google, YouTube, etc.).

With Split Tunnel VPN:

- Traffic to company servers travels through the VPN tunnel.
- Traffic to Google and YouTube goes directly through your home Internet connection.
- Only selected traffic uses the VPN connection.

### 2. How Does Split Tunnel VPN Work?

1. Your laptop connects to the Internet.
2. You establish a VPN connection to the company's VPN gateway.
3. The VPN establishes a secure tunnel.
4. Your laptop determines where the network traffic needs to go.
5. Traffic destined for company resources travels through the VPN tunnel.
6. Traffic destined for public websites travels directly through your normal Internet connection.

### 3. Split Tunnel VPN Architecture

```text id="4hw2ue"
              Remote Employee
                   (Laptop)
                      |
                  VPN Client
                      |
                +-----+-----+
                |           |
                |           |
          VPN Traffic   Internet Traffic
                |           |
                |           |
         Encrypted VPN   Direct Internet
             Tunnel       Connection
                |           |
                |           |
        Company VPN       Google /
           Gateway        YouTube
                |
                |
        Company Private Network
                |
          +-----+------+
          |            |
      File Server   Database
```

### 4. Important Characteristics

| Feature                | Description                                                                                                                                  |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Traffic Routing        | Only selected traffic goes through the VPN tunnel.                                                                                           |
| Encryption             | Protects traffic traveling through the VPN tunnel.                                                                                           |
| Security               | Provides protection for traffic sent through the VPN, but direct Internet traffic does not pass through the company's VPN security controls. |
| Internet Traffic       | Usually goes directly to the Internet.                                                                                                       |
| Private Network Access | Uses the VPN tunnel to access internal company resources.                                                                                    |
| Usage                  | Organizations that want to reduce VPN bandwidth usage and improve performance.                                                               |

### 5. Advantages of Split Tunnel VPN

- Reduces bandwidth usage on company VPN gateways.
- Improves Internet browsing performance.
- Reduces unnecessary traffic passing through the company network.
- Allows users to access public websites directly.
- Reduces workload on VPN infrastructure.

### 6. Disadvantages of Split Tunnel VPN

- Direct Internet traffic may bypass company security monitoring.
- Increases the risk of security threats entering through the user's device.
- Makes centralized traffic monitoring more difficult.
- Requires careful routing and security configuration.

### 7. Split Tunnel VPN vs Full Tunnel VPN

| Feature                 | Split Tunnel VPN                              | Full Tunnel VPN                                        |
| ----------------------- | --------------------------------------------- | ------------------------------------------------------ |
| Traffic Routing         | Only selected traffic goes through the VPN.   | All traffic goes through the VPN.                      |
| Company Resources       | Uses VPN tunnel                               | Uses VPN tunnel                                        |
| Public Internet Traffic | Usually goes directly to the Internet         | Goes through the VPN tunnel                            |
| Security                | Less centralized control                      | More centralized control                               |
| Bandwidth Usage         | Lower company bandwidth usage                 | Higher company bandwidth usage                         |
| Performance             | Often faster for direct Internet traffic      | May introduce additional latency                       |
| Usage                   | Organizations allowing direct Internet access | Organizations requiring centralized traffic inspection |

### 8. Exam Tips

Remember these key points:

- **Split Tunnel VPN** = Divides network traffic between the VPN tunnel and direct Internet connection.
- **VPN Traffic** = Travels through the encrypted VPN tunnel.
- **Internet Traffic** = Usually travels directly through the user's Internet connection.
- **Main Advantage** = Reduces company bandwidth usage and improves performance.
- **Main Disadvantage** = Some Internet traffic bypasses company security controls.
- **Common Usage** = Remote employees accessing company resources while browsing the Internet directly.

**Exam Definition:**

Split Tunnel VPN is a VPN configuration that routes selected network traffic through an encrypted VPN tunnel while allowing other traffic to travel directly through the Internet without passing through the organization's VPN gateway.
