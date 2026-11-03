## Layer 4 Firewall (Transport Layer Firewall)

- A firewall that operates at Layer 4 (Transport Layer)
  of the OSI model.
- Filters network traffic based on transport-layer information.
- Examines TCP and UDP protocols and port numbers.
- Can also use source and destination IP addresses.
- Does not inspect actual application payload content
  in basic Layer 4 filtering.

### What It Checks

- Source IP address
- Destination IP address
- Source port number
- Destination port number
- Transport protocol (TCP/UDP)
- TCP flags (depending on implementation)

### Example Firewall Rules

- Allow TCP port 443 (HTTPS).
- Allow UDP port 53 (DNS).
- Block TCP port 22 (SSH).

### Advantages

- Fast traffic filtering.
- Simple to configure.
- Lower processing overhead than deep packet inspection.

### Disadvantages

- Cannot deeply inspect application data.
- Cannot identify malicious content based only on port numbers.
- Cannot distinguish different applications that use the same
  permitted port through basic port filtering.

### Layer 4 vs Layer 7 Firewall

Layer 4:

- Focuses on IP addresses, ports, and TCP/UDP protocols.
- Does not deeply inspect application payloads.

Layer 7:

- Understands application protocols.
- Can inspect URLs, HTTP headers, requests, and payloads.
