# SD-WAN (Software-Defined Wide Area Network)

## 1. What is SD-WAN?

- SD-WAN stands for Software-Defined Wide Area Network.
- It is a technology that simplifies the management and operation of a Wide Area Network (WAN).
- It uses software to centrally manage network connections between different branch offices, data centers, and cloud services.
- It supports multiple connection types, such as:
  - MPLS
  - Broadband Internet
  - Fiber
  - LTE/4G
  - 5G

## 2. Purpose of SD-WAN

- Simplifies WAN management.
- Improves network performance.
- Reduces networking costs.
- Provides automatic traffic routing.
- Improves reliability through multiple network connections.
- Provides secure communication between different locations.

## 3. How Does SD-WAN Work?

1. SD-WAN connects different branch offices, data centers, and cloud environments.
2. It monitors available network connections, such as MPLS, broadband, and LTE.
3. It analyzes network conditions, including latency, packet loss, and bandwidth.
4. It selects the most suitable network path based on predefined policies.
5. If one connection fails or becomes slow, SD-WAN can automatically redirect traffic to another available connection.

## 4. Key Features of SD-WAN

### 4.1 Centralized Management

- Administrators can manage multiple branch networks from a central dashboard.
- Network policies can be configured centrally.

### 4.2 Dynamic Path Selection

- Automatically selects the best network path based on network conditions.
- Can redirect traffic when a connection becomes unavailable.

### 4.3 Application-Aware Routing

- Identifies different types of application traffic.
- Can prioritize important applications, such as VoIP and video conferencing.

### 4.4 Load Balancing

- Distributes network traffic across multiple connections.
- Helps improve bandwidth utilization.

### 4.5 Security

- Supports encrypted communication using IPsec VPN tunnels.
- Can integrate with firewalls and other security solutions.

### 4.6 Automatic Failover

- Switches traffic to another available connection when the primary connection fails.

## 5. Example of SD-WAN

Imagine a company has three branch offices:

- Bangkok
- Chiang Mai
- Phuket

Each branch uses two Internet connections:

- Broadband Internet
- LTE connection

If the Bangkok branch's broadband connection fails, SD-WAN can automatically redirect traffic through LTE.

This helps maintain communication between the branches and the company's headquarters.

## 6. SD-WAN vs Traditional WAN

| Traditional WAN                               | SD-WAN                                     |
| --------------------------------------------- | ------------------------------------------ |
| Often relies on manually configured routing   | Uses software-based centralized management |
| More difficult to manage across many branches | Easier centralized management              |
| May rely heavily on MPLS                      | Supports MPLS, broadband, LTE, and 5G      |
| May have less flexible path selection         | Supports dynamic path selection            |
| Changes may require manual configuration      | Policies can be configured centrally       |

## 7. SD-WAN Components (Cisco SD-WAN)

- **vManage:** Centralized management and monitoring platform.
- **vSmart:** Centralized control-plane component that distributes routing and policy information.
- **vBond:** Orchestrates device authentication and helps establish connections between SD-WAN components.
- **WAN Edge:** Devices located at branch offices or data centers that forward network traffic.

## 8. Benefits of SD-WAN

- Reduces WAN operational costs.
- Improves application performance.
- Provides centralized network management.
- Supports multiple WAN connection types.
- Improves network availability.
- Provides secure communication between locations.
- Makes it easier to scale networks as a company grows.

## 9. Important Terms to Remember

| Term                      | Meaning                                                           |
| ------------------------- | ----------------------------------------------------------------- |
| WAN                       | Wide Area Network                                                 |
| SD-WAN                    | Software-Defined Wide Area Network                                |
| MPLS                      | Multiprotocol Label Switching                                     |
| LTE                       | Long-Term Evolution (4G technology)                               |
| Dynamic Path Selection    | Automatically selecting the best network path                     |
| Application-Aware Routing | Routing traffic based on application requirements                 |
| Failover                  | Switching to another connection when the primary connection fails |
| Load Balancing            | Distributing traffic across multiple connections                  |
| IPsec VPN                 | A technology used to secure network communication                 |

## 10. Exam Key Points

- SD-WAN uses software to manage WAN connections.
- SD-WAN provides centralized network management.
- SD-WAN supports multiple connection types, including MPLS, broadband, LTE, and 5G.
- SD-WAN can dynamically select the best network path.
- SD-WAN supports application-aware routing.
- SD-WAN can automatically redirect traffic when a connection fails.
- SD-WAN can use IPsec VPN tunnels to secure communication.
- SD-WAN improves WAN flexibility, performance, and reliability.
