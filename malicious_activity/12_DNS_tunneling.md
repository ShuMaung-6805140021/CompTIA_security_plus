# DNS Tunneling

**Definition:**

DNS Tunneling is a technique that uses the DNS protocol to encapsulate non-DNS data inside DNS queries and responses.

Attackers can use DNS Tunneling to bypass certain firewall restrictions, communicate with malware through Command and Control (C2) channels, or exfiltrate sensitive data from a compromised system.

**Key Concept:**
DNS Tunneling hides non-DNS communication inside DNS traffic.

## 1. How does DNS Tunneling work?

1. An attacker compromises a computer inside an organization's network.
2. Malware collects information or prepares commands.
3. The malware encapsulates the data inside DNS queries.
4. The DNS queries travel through the network, commonly using port 53.
5. The attacker's controlled DNS server receives the queries.
6. The attacker extracts the hidden data or sends commands back through DNS responses.

## 2. Why do attackers use DNS Tunneling?

Many organizations allow DNS traffic because computers need DNS to resolve domain names.

Attackers may abuse this trusted protocol to hide malicious communication.

Common purposes:

| Purpose                  | Explanation                                                             |
| ------------------------ | ----------------------------------------------------------------------- |
| Command and Control (C2) | Communicating with compromised devices through DNS traffic.             |
| Data Exfiltration        | Secretly transferring sensitive information outside an organization.    |
| Firewall Evasion         | Bypassing certain firewall restrictions by using permitted DNS traffic. |
| Malware Communication    | Allowing malware to communicate with an attacker's infrastructure.      |

## 3. What is Data Exfiltration?

Data Exfiltration is the unauthorized transfer of sensitive information from an organization or computer system to an external destination.

Example:

An attacker compromises an employee's computer and steals confidential company documents. Instead of sending the files directly through a blocked connection, malware encodes the data inside DNS queries and sends it to an attacker-controlled DNS server.

## 4. Important Terminology

| Term                     | Meaning                                                                   |
| ------------------------ | ------------------------------------------------------------------------- |
| DNS Tunneling            | Encapsulating non-DNS data inside DNS queries and responses.              |
| Encapsulation            | Wrapping one type of data inside another protocol.                        |
| Port 53                  | The standard port used by DNS (UDP and TCP).                              |
| C2 (Command and Control) | Infrastructure used by attackers to communicate with compromised devices. |
| Data Exfiltration        | Unauthorized transfer of sensitive information outside an organization.   |
| Firewall Evasion         | Bypassing firewall restrictions to communicate with external systems.     |
| Malware                  | Malicious software designed to perform unauthorized activities.           |

## 5. DNS Tunneling vs DNS Amplification

| Feature        | DNS Tunneling                         | DNS Amplification                                 |
| -------------- | ------------------------------------- | ------------------------------------------------- |
| Main Purpose   | Hide communication inside DNS traffic | Overwhelm a target with DNS traffic               |
| Attack Type    | Data exfiltration / C2                | DDoS                                              |
| Technique      | Encapsulates non-DNS data             | Uses spoofed IP addresses and amplified responses |
| Common Port    | 53                                    | 53                                                |
| Main Objective | Secret communication                  | Service disruption                                |

## 6. How to detect and prevent DNS Tunneling

- DNS Monitoring: Monitor unusual DNS queries and responses.
- IDS/IPS: Detect suspicious DNS traffic patterns.
- DNS Filtering: Block suspicious or malicious domains.
- SIEM: Analyze DNS logs to identify unusual activity.
- Egress Filtering: Restrict unauthorized outbound DNS traffic.
- DNS Inspection: Look for unusually long domain names, high query volumes, and suspicious encoded data.
