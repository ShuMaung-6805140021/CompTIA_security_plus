# Splunk

**Splunk** is a data analytics platform commonly used in cybersecurity to collect, search, monitor, analyze, and visualize machine-generated data, such as logs and security events.

In cybersecurity, Splunk is widely used as a **SIEM solution** to help Security Operations Center (SOC) analysts detect suspicious activities, investigate security incidents, and monitor an organization's IT infrastructure.

**Official Website:** https://www.splunk.com/

## 1. What Is Splunk Used For?

Imagine a company has:

- 100 employee computers.
- 10 Windows servers.
- 5 Linux servers.
- 3 firewalls.
- 2 network routers.
- 1 Active Directory server.

All these devices generate logs about their activities.

Instead of checking each device individually, the company sends its logs to Splunk.

Splunk allows security analysts to search and analyze logs from one centralized platform.

**Common Uses:**

- **Log Management:** Collect and store logs from different devices.
- **Security Monitoring:** Monitor network and system activities.
- **Threat Detection:** Identify suspicious activities and potential attacks.
- **Incident Investigation:** Investigate security incidents using collected logs.
- **Alert Generation:** Generate alerts when suspicious conditions are detected.
- **Data Visualization:** Display security information through dashboards and charts.

## 2. How Does Splunk Work?

Splunk follows a process to collect, process, store, and analyze machine-generated data.

**Splunk Workflow:**

1. **Data Input:** Collect logs from computers, servers, firewalls, applications, and network devices.
2. **Data Parsing:** Process incoming data and identify important information, such as timestamps, IP addresses, and event types.
3. **Indexing:** Store and organize the data so it can be searched efficiently.
4. **Searching:** Use Search Processing Language (SPL) to search and analyze collected data.
5. **Visualization:** Display results through dashboards, charts, and reports.
6. **Alerting:** Generate notifications when specific conditions or suspicious activities are detected.

## 3. Main Components of Splunk

### 1. Forwarder

Collects data from machines and forwards it to Splunk.

**Example:** A Windows server sends its event logs to Splunk.

### 2. Indexer

Processes, indexes, and stores incoming data so it can be searched.

**Example:** Stores Windows login events and firewall logs.

### 3. Search Head

Provides the interface where users search, analyze, and visualize indexed data.

**Example:** An analyst searches for failed login attempts.

### Simple Splunk Architecture

1. **Data Sources:** Windows, Linux, firewalls, and applications.
2. **Forwarder:** Collects and forwards logs.
3. **Indexer:** Processes and stores data.
4. **Search Head:** Searches and analyzes data.
5. **SOC Analyst:** Investigates alerts and monitors threats.

## 4. What Is SPL (Search Processing Language)?

**SPL (Search Processing Language)** is Splunk's search language used to search, filter, analyze, and visualize machine-generated data.

SOC analysts use SPL to investigate security events.

### Example 1: Search for All Events

```spl
index=main
```

Displays events stored in the `main` index.

### Example 2: Find Failed Login Attempts

```spl
index=main "failed login"
```

Searches for events containing the phrase `failed login`.

### Example 3: Find Events from a Specific IP Address

```spl
index=main src_ip="192.168.1.50"
```

Searches for events where the source IP address is `192.168.1.50`.

### Example 4: Count Failed Login Attempts

```spl
index=main "failed login"
| stats count
```

Counts the number of matching failed login events.

### Example 5: Identify the Most Active Source IP Addresses

```spl
index=main
| stats count by src_ip
| sort - count
```

Counts events from each source IP address and sorts them from highest to lowest.

**Note:** These examples assume the events are stored in the `main` index and contain the specified searchable text or fields.

## 5. Real-World Example: Detecting a Brute-Force Attack

Imagine an attacker attempts to access an employee's account by repeatedly guessing passwords.

Splunk collects authentication logs from the Windows server.

**Example:**

| Time  | Source IP    | Event        |
| ----- | ------------ | ------------ |
| 10:00 | 192.168.1.50 | Failed login |
| 10:01 | 192.168.1.50 | Failed login |
| 10:02 | 192.168.1.50 | Failed login |
| 10:03 | 192.168.1.50 | Failed login |
| 10:04 | 192.168.1.50 | Failed login |

The SOC analyst uses SPL to investigate the activity.

```spl
index=main "failed login"
| stats count by src_ip
| where count >= 5
```

This search identifies source IP addresses associated with at least five matching failed login events.

The analyst can then:

1. Investigate the suspicious IP address.
2. Check whether the targeted account is compromised.
3. Review other related security events.
4. Escalate the incident if necessary.
5. Block the malicious IP address if confirmed and authorized.

## 6. Splunk vs. SIEM

| Splunk                                                                           | SIEM                                                                         |
| -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| A software platform used for searching, analyzing, and visualizing machine data. | A category of security technology.                                           |
| Can be used for log management, analytics, and security monitoring.              | Collects and analyzes security events to detect threats.                     |
| Can provide SIEM capabilities through Splunk Enterprise Security.                | Includes products such as Splunk Enterprise Security and Microsoft Sentinel. |

**Important:** Splunk is not exclusively a SIEM. Splunk Enterprise Security is its dedicated SIEM solution.

## 7. Splunk vs. Splunk Enterprise Security

| Splunk Platform                                   | Splunk Enterprise Security                                                 |
| ------------------------------------------------- | -------------------------------------------------------------------------- |
| General-purpose data analytics platform.          | Security-focused SIEM solution built on Splunk.                            |
| Searches and analyzes machine data.               | Focuses on security monitoring and threat detection.                       |
| Supports dashboards, reports, and alerts.         | Provides security alerts, incident investigation, and risk-based analysis. |
| Used across different industries and departments. | Primarily used by SOC and security teams.                                  |

## 8. CompTIA Security+ Exam Tip

**Remember for the exam:**

**Splunk = Collect + Index + Search + Analyze + Visualize + Alert.**

**Important Keywords:**

- SIEM.
- Log management.
- Log analysis.
- Search Processing Language (SPL).
- Forwarder.
- Indexer.
- Search Head.
- Security monitoring.
- Threat detection.
- Incident investigation.

### Practice Question

A SOC analyst wants to investigate repeated failed login attempts across multiple Windows servers. The organization uses Splunk to collect and analyze security logs.

Which Splunk language should the analyst use to search and analyze the collected log data?

A. SQL

B. SPL

C. HTML

D. Python

**Correct Answer: B. SPL**

**Explanation:** SPL (Search Processing Language) is used in Splunk to search, filter, analyze, and visualize machine-generated data.

## 9. Practical Learning Recommendation

If you want to become a SOC Analyst or eventually work in penetration testing, learning Splunk and SPL hands-on is valuable.

Start with:

1. Searching logs.
2. Filtering events.
3. Identifying failed login attempts.
4. Detecting brute-force attempts.
5. Analyzing suspicious IP addresses.
6. Building security dashboards.
7. Creating security alerts.
