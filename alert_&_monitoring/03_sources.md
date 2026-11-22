# Log Aggregation Sources (CompTIA Security+)

## 1. Common Log Aggregation Sources

Log aggregation sources are devices, systems, applications,
and security tools that generate logs and send them to a
centralized logging platform or SIEM.

| Log Source               | Information Provided                                |
| ------------------------ | --------------------------------------------------- |
| Servers                  | System events, authentication attempts, errors      |
| Workstations / Endpoints | User activity, application events, malware alerts   |
| Firewalls                | Allowed and blocked network connections             |
| Routers                  | Network traffic and routing changes                 |
| Switches                 | Port activity, VLAN changes, network events         |
| IDS / IPS                | Suspicious traffic and intrusion attempts           |
| Applications             | Application errors, user activities, access events  |
| Web Servers              | HTTP requests, response codes, client IP addresses  |
| Databases                | Database access, queries, authentication attempts   |
| Cloud Services           | Cloud API activity, resource changes, access events |
| Authentication Systems   | Login attempts, failed logins, MFA events           |
| VPN                      | Remote access connections and disconnections        |
| DNS Servers              | DNS queries and suspicious domain requests          |
| Email Servers            | Email delivery, spam, phishing-related events       |

## 2. Visual Example

Imagine a company uses Splunk as its centralized SIEM.

Different sources send their logs to Splunk:

- Firewall → Blocked malicious connections.
- Windows Server → Failed login attempts.
- Linux Server → SSH authentication failures.
- IDS → Detected suspicious network traffic.
- VPN → Unusual remote login.
- DNS → Requests to suspicious domains.

Splunk analyzes these logs and can generate security alerts.

## 3. Important Log Sources to Remember for Security+

| Category          | Examples                                |
| ----------------- | --------------------------------------- |
| Network Devices   | Router, Switch, Firewall                |
| Security Devices  | IDS, IPS, EDR                           |
| Operating Systems | Windows, Linux, macOS                   |
| Applications      | Web applications, Database applications |
| Authentication    | Active Directory, LDAP, RADIUS          |
| Cloud             | AWS CloudTrail, Azure Activity Logs     |
| Remote Access     | VPN, Remote Desktop                     |
| Network Services  | DNS, DHCP, Proxy                        |

### Security+ Exam Tip

Remember these five particularly important log sources:

1. Firewall
2. IDS/IPS
3. Operating Systems (Windows/Linux)
4. Authentication Systems
5. Cloud Services

Understand what type of security information each source
provides and how a SIEM uses that information to detect
suspicious activity.
