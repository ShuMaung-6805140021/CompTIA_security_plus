## Site-to-Site VPN

**Definition:**

A Site-to-Site VPN is a type of VPN that securely connects two or more separate private networks over a public network (such as the Internet).

It allows devices in different office locations to communicate with each other as if they were connected to the same private network.

### 1. Real-World Example

Imagine a company has two offices:

- Bangkok Office
- Singapore Office

Each office has its own private network (LAN).

The company wants employees in Bangkok to access resources located in Singapore, such as file servers and databases.

Instead of sending data over the public Internet without protection, the company establishes a Site-to-Site VPN between the two office networks.

### 2. How Does Site-to-Site VPN Work?

1. The Bangkok office has a VPN-enabled router.
2. The Singapore office also has a VPN-enabled router.
3. Both routers establish a VPN connection over the Internet.
4. An encrypted tunnel is created between the two office networks.
5. Data travels securely through the tunnel.
6. Employees in both offices can communicate with resources in the other office.

### 3. Site-to-Site VPN Architecture

```text
Bangkok Office                         Singapore Office

PC1                                     PC2
 |                                      |
Switch                                  Switch
 |                                      |
VPN Router                              VPN Router
 |                                      |
 +---------- Internet ------------------+
              |
       Encrypted VPN Tunnel
```
