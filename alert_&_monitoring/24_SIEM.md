# SIEM (Security Information and Event Management) – CompTIA Security+

**SIEM (Security Information and Event Management)** is a cybersecurity solution that collects, aggregates, monitors, and analyzes security logs and event data from multiple sources to detect suspicious activities, identify potential threats, and generate security alerts.

Organizations use SIEM tools to monitor their IT infrastructure and help security teams investigate security incidents.

## 1. How Does SIEM Work?

Imagine a company has:

- 50 employee computers.
- 5 Windows servers.
- 2 firewalls.
- 3 network switches.
- 1 Active Directory server.

Each device generates logs containing information about its activities.

A SIEM collects these logs and analyzes them to identify suspicious patterns.

**SIEM Workflow:**

1. **Log Collection:** Collect logs from computers, servers, firewalls, applications, and network devices.
2. **Log Aggregation:** Combine logs from different sources into a centralized location.
3. **Normalization:** Convert logs into a consistent format so they can be analyzed together.
4. **Correlation:** Connect related security events to identify suspicious patterns.
5. **Analysis:** Analyze collected data to identify potential security threats.
6. **Alerting:** Generate alerts when suspicious activities are detected.
7. **Investigation:** Security analysts investigate alerts and respond to potential incidents.

## 2. What Data Does SIEM Collect?

| Data Source      | Examples                                                  |
| ---------------- | --------------------------------------------------------- |
| Windows Servers  | Login attempts, account creation, account modification.   |
| Linux Servers    | SSH login attempts, sudo activities, system events.       |
| Firewalls        | Allowed and blocked network connections.                  |
| Network Devices  | Network traffic and connection events.                    |
| Applications     | Application errors, authentication activities.            |
| Endpoint Devices | Malware detection, suspicious process execution.          |
| Active Directory | User authentication, account lockouts, privilege changes. |

## 3. Important SIEM Functions

| Function                | Explanation                                         |
| ----------------------- | --------------------------------------------------- |
| Log Collection          | Collect security logs from multiple devices.        |
| Log Aggregation         | Combine logs into a centralized system.             |
| Log Analysis            | Examine logs to identify suspicious activities.     |
| Event Correlation       | Connect related events to detect potential attacks. |
| Alert Generation        | Notify analysts about suspicious activities.        |
| Threat Detection        | Identify potential security threats.                |
| Incident Investigation  | Help analysts investigate security incidents.       |
| Dashboard and Reporting | Display security events, alerts, and trends.        |

## 4. Real-World Example: Detecting a Brute-Force Attack

Imagine an attacker tries to access an employee account.

The attacker enters incorrect passwords repeatedly.

The SIEM collects authentication logs from the Windows server.

**Example:**

| Time  | Event                                  |
| ----- | -------------------------------------- |
| 10:00 | Failed login attempt from 192.168.1.50 |
| 10:01 | Failed login attempt from 192.168.1.50 |
| 10:02 | Failed login attempt from 192.168.1.50 |
| 10:03 | Failed login attempt from 192.168.1.50 |
| 10:04 | Failed login attempt from 192.168.1.50 |

The SIEM detects multiple failed login attempts from the same IP address.

It correlates these events and generates a security alert.

The SOC analyst investigates the alert to determine whether a brute-force attack is occurring.

## 5. Popular SIEM Tools

### Splunk Enterprise Security

SIEM platform used to collect, search, analyze, and monitor security data.

Website: https://www.splunk.com/

### IBM QRadar

SIEM solution that analyzes security events and helps detect threats.

Website: https://www.ibm.com/products/qradar-siem

### Microsoft Sentinel

Cloud-native SIEM and security analytics solution.

Website: https://www.microsoft.com/en-us/security/business/siem-and-xdr/microsoft-sentinel

### Google Security Operations

Security operations platform with SIEM and threat investigation capabilities.

Website: https://cloud.google.com/chronicle

## 6. SIEM vs. SOAR

| SIEM                                                | SOAR                                                   |
| --------------------------------------------------- | ------------------------------------------------------ |
| Security Information and Event Management.          | Security Orchestration, Automation, and Response.      |
| Collects and analyzes security logs.                | Automates security workflows and responses.            |
| Detects suspicious activities and generates alerts. | Helps investigate and respond to alerts automatically. |
| Focuses on monitoring and detection.                | Focuses on orchestration and response.                 |

**Example:**

- **SIEM:** Detects multiple failed login attempts and generates an alert.
- **SOAR:** Automatically executes a predefined response, such as notifying the security team or temporarily disabling an account under an approved playbook.

## 7. SIEM and Alert Tuning

SIEM effectiveness can be improved through alert tuning.

| Technique                    | Purpose                                                    |
| ---------------------------- | ---------------------------------------------------------- |
| Adjust Thresholds            | Change the limit that triggers an alert.                   |
| Add Context and Conditions   | Add more information to improve detection accuracy.        |
| Suppress Known-Good Behavior | Reduce alerts generated by verified legitimate activities. |
| Prioritize Alerts            | Rank alerts based on severity and potential impact.        |

## 8. CompTIA Security+ Exam Tip

**Remember for the exam:**

**SIEM = Collect + Aggregate + Analyze + Correlate + Alert.**

Important keywords:

- Centralized log management.
- Log aggregation.
- Event correlation.
- Security monitoring.
- Threat detection.
- Alert generation.
- Incident investigation.
