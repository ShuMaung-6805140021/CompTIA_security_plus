## Registered Ports

**Definition:**
Registered Ports are port numbers ranging from 1024 to 49151
that are registered with IANA (Internet Assigned Numbers Authority)
for specific applications, services, or protocols.

**Purpose:**

- Provide port numbers for specific applications and services.
- Help standardize network communication.
- Allow applications to communicate using registered port numbers.

**Common Registered Ports:**

| Port | Service              | Purpose                            |
| ---- | -------------------- | ---------------------------------- |
| 1433 | Microsoft SQL Server | Database communication             |
| 1521 | Oracle Database      | Database communication             |
| 3306 | MySQL                | Database communication             |
| 3389 | RDP                  | Remote Desktop access              |
| 5432 | PostgreSQL           | Database communication             |
| 5900 | VNC                  | Remote desktop access              |
| 8080 | HTTP Alternative     | Alternative web server port        |
| 8443 | HTTPS Alternative    | Alternative secure web server port |

**Cybersecurity Risks:**

- Unauthorized database access.
- Brute-force attacks against remote access services.
- Exposure of sensitive information.
- Exploitation of vulnerable applications.

**Security Recommendations:**

- Restrict unnecessary access to registered ports.
- Use firewall rules.
- Require strong authentication.
- Monitor network traffic.
