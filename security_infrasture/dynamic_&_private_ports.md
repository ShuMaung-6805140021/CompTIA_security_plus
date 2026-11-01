## Dynamic and Private Ports

**Definition:**
Dynamic and Private Ports are port numbers ranging from
49152 to 65535 that can be used for temporary or private
network communication without requiring individual
registration with IANA.

**Main Purpose:**

- Support temporary network connections.
- Provide source ports for client applications.
- Allow multiple network connections simultaneously.

**Example:**
A computer connects to a Google web server using HTTPS.

| Field                   | Value         |
| ----------------------- | ------------- |
| Client IP               | 192.168.1.10  |
| Client Source Port      | 52000         |
| Server IP               | 142.250.72.14 |
| Server Destination Port | 443           |
| Protocol                | TCP           |

**Characteristics:**

- Port Range: 49152–65535.
- IANA registration is not required for use.
- Commonly used as ephemeral source ports.
- Ports can be reused after connections end.

**Important:**
Dynamic ports are commonly used by client applications
when initiating connections to remote servers.
