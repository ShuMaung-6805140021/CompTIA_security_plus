# Network and Metadata Logs

**Network and Metadata Logs** are records that describe communications and interactions happening across an organization's IT environment.

They provide information about:

1. **Machine-to-machine communication** – How computers, servers, and network devices communicate with each other.
2. **People-to-people communication** – Metadata about organizational communications, such as emails, messaging platforms, and collaboration tools.

## 1. Network Logs (Machine-to-Machine)

These logs record network activities and connections between devices.

**Examples:**

- Source and destination IP addresses.
- Source and destination ports.
- Connection timestamps.
- Network protocols (TCP, UDP, HTTP, DNS).
- Connection status (allowed or blocked).
- Data transfer volume.

**Example:**

```
Source IP:        192.168.1.10
Destination IP:   192.168.1.20
Source Port:      51524
Destination Port: 443
Protocol:         TCP
Action:           Allowed
Timestamp:        2026-12-08 10:30:00
```

This tells a SOC analyst that one machine communicated with another machine over TCP port 443, commonly used for HTTPS.

## 2. Communication Metadata Logs (People-to-People)

These logs contain information about communications between employees through organizational platforms.

**Examples:**

- Email sender and recipient.
- Email timestamp.
- Message delivery status.
- Login and logout activities.
- Meeting participants.
- Communication platform activity.

**Example:**

```
Sender:     alice@company.com
Recipient:  bob@company.com
Timestamp:  2026-12-08 10:35:00
Platform:   Microsoft Outlook
Action:     Email Sent
```

This tells an analyst that Alice sent an email to Bob at a particular time.

## 3. Why Are They Important in a SOC?

| Purpose                     | Explanation                                         |
| --------------------------- | --------------------------------------------------- |
| Threat Detection            | Identify suspicious network connections.            |
| Incident Investigation      | Reconstruct communication activities.               |
| Data Exfiltration Detection | Identify unusual outbound data transfers.           |
| Malware Detection           | Detect suspicious connections to malicious servers. |
| Insider Threat Detection    | Identify unusual communication patterns.            |

## 4. Practical Cybersecurity Example

Imagine an employee's computer becomes infected with malware.

A SOC analyst investigates:

1. **Network logs:** Discover that the employee's computer connected to an unfamiliar external IP address.
2. **DNS logs:** Discover that the computer resolved a suspicious domain.
3. **Email metadata logs:** Discover that the employee received an unusual email shortly before the suspicious activity.
4. **Authentication logs:** Identify whether the employee's account had suspicious login activity.

By correlating these logs in a SIEM such as Splunk, the analyst can better understand what happened.

## 5. Important Distinction

- **Network logs:** Describe communication between devices.
- **Communication metadata logs:** Describe who communicated with whom, when, and through which platform.
- **Packet capture:** Can contain the actual network packets and, depending on encryption, potentially their contents.

**Remember:** Metadata generally describes the communication, not necessarily the actual content of the conversation.
