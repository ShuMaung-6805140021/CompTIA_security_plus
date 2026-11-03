A packet-filtering firewall checks packet headers to determine whether network traffic should be allowed or blocked based on predefined rules, such as source/destination IP addresses, port numbers, and protocols.

- In simple words, it examines the header of each network packet and decides whether to allow or deny it.

1. How does it work?
   - When a packet arrives, the firewall checks information in its header.
   - For example, suppose an employee tries to access a web server.

- The packet contains:
  | Header Information | Example |
  |---|---|
  | Source IP | 192.168.1.10 |
  | Destination IP | 203.0.113.20 |
  | Source Port | 51000 |
  | Destination Port | 443 |
  | Protocol | TCP |

- The firewall compares these values against its security rules.
- If the packet matches an ALLOW rule, it permits the packet.
- If the packet matches a DENY rule, it blocks the packet.

2. Example of Packet Filtering Rules

- Imagine a company configures these rules:
  | Rule | Protocol | Destination Port | Action |
  |---|---|---|---|
  | 1 | TCP | 443 (HTTPS) | Allow |
  | 2 | TCP | 80 (HTTP) | Deny |
  | 3 | TCP | 22 (SSH) | Allow |
  | 4 | UDP | 53 (DNS) | Allow |
- For example:
- An employee attempts to access a website using HTTPS (TCP port 443).
- The firewall checks the packet header, finds that TCP port 443 is allowed, and permits the traffic

3. Limitations of Packet Filtering Firewalls

- 1.No deep packet inspection: Traditional packet filtering examines packet headers rather than the actual application data (payload).
- 2.Limited application awareness: It generally cannot identify specific applications based only on basic packet-header information.
- 3.No connection tracking: A basic stateless packet-filtering firewall does not track the state of active connections.

## Packet filtering firewalls cannot prevent certain attacks due to limited inspection capabilities in the packet header
