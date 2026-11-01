## Well-Known Ports

**Definition:**
Well-Known Ports are port numbers ranging from 0 to 1023
that are reserved for commonly used network services and
protocols.

They are assigned and registered by IANA
(Internet Assigned Numbers Authority).

**Purpose:**

- Standardize network communication.
- Help clients identify which ports services use.
- Allow applications and services to communicate consistently.

**Common Well-Known Ports:**

| Port | Protocol / Service | Purpose                       |
| ---- | ------------------ | ----------------------------- |
| 20   | FTP                | File transfer (data)          |
| 21   | FTP                | File transfer (control)       |
| 22   | SSH                | Secure remote access          |
| 23   | Telnet             | Unencrypted remote access     |
| 25   | SMTP               | Sends emails                  |
| 53   | DNS                | Domain name resolution        |
| 67   | DHCP               | DHCP server                   |
| 68   | DHCP               | DHCP client                   |
| 69   | TFTP               | File transfer                 |
| 80   | HTTP               | Unencrypted web communication |
| 110  | POP3               | Retrieves emails              |
| 123  | NTP                | Time synchronization          |
| 143  | IMAP               | Email retrieval               |
| 161  | SNMP               | Network monitoring            |
| 162  | SNMP Trap          | Receives SNMP notifications   |
| 389  | LDAP               | Directory services            |
| 443  | HTTPS              | Secure web communication      |
| 445  | SMB                | File and printer sharing      |
| 514  | Syslog             | System logging                |
| 587  | SMTP Submission    | Outgoing email submission     |
| 636  | LDAPS              | LDAP over TLS                 |
| 993  | IMAPS              | IMAP over TLS                 |
| 995  | POP3S              | POP3 over TLS                 |

**Three Port Categories:**

1. Well-Known Ports:
   - Range: 0–1023
   - Used by common standard services.

2. Registered Ports:
   - Range: 1024–49151
   - Registered for particular applications and services.

3. Dynamic/Private Ports:
   - Range: 49152–65535
   - Commonly used for temporary client connections.

**Cybersecurity Importance:**

- Identify network services.
- Detect unnecessary open ports.
- Identify potentially vulnerable services.
- Configure firewall rules.
- Investigate suspicious network traffic.
