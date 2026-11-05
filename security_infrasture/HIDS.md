# HIDS (Host-Based Intrusion Detection System)

## 1. Definition

**HIDS (Host-Based Intrusion Detection System)** is a security system that monitors activities on an individual computer, server, or endpoint to detect suspicious behavior, unauthorized access, and potential security threats.

Its main purpose is to **monitor, detect, and alert** administrators about suspicious activities on a specific host.

**Host-Based:** Means the security software operates directly on an individual device, such as a computer, laptop, or server.

## 2. How Does HIDS Work?

1. Install a host-based agent on an individual computer or server.
2. The agent monitors activities occurring on that device.
3. The agent collects relevant information, such as system logs, file changes, processes, and network activities.
4. The collected information is analyzed by a detection engine.
5. If suspicious activities are identified, the system generates security alerts.
6. Administrators or SOC analysts investigate the alerts.

**Example Architecture:**

Host (Windows Server) → Host-Based Agent → Detection Engine → Security Alert

Note: Some HIDS solutions perform detection locally, while others send collected information to a centralized manager for analysis.

## 3. Example

Imagine a company has a Windows Server hosting important company files.

An attacker gains unauthorized access and tries to modify a critical system file.

- HIDS agent monitors the server's file activities.
- The agent detects an unexpected modification to the protected file.
- The detection engine identifies the activity as suspicious.
- HIDS generates a security alert.
- The SOC analyst investigates the suspicious activity.

**Important:** HIDS detects suspicious activities but does not necessarily block them automatically.

## 4. What Can HIDS Detect?

| Attack / Activity              | Explanation                                                    |
| ------------------------------ | -------------------------------------------------------------- |
| Unauthorized File Modification | Detects unexpected changes to important system files.          |
| Malware Activity               | Detects suspicious processes or malicious software activities. |
| Privilege Escalation           | Detects suspicious attempts to gain higher system privileges.  |
| Login Attempts                 | Detects suspicious login activities through system logs.       |
| Log Tampering                  | Detects unauthorized modifications or deletion of log files.   |
| Suspicious Processes           | Detects unusual or unauthorized processes running on the host. |

## 5. HIDS vs NIDS

| HIDS                                                         | NIDS                                                    |
| ------------------------------------------------------------ | ------------------------------------------------------- |
| Host-Based Intrusion Detection System                        | Network-Based Intrusion Detection System                |
| Monitors an individual computer or server.                   | Monitors network traffic.                               |
| Examines system logs, files, processes, and host activities. | Examines network packets and traffic patterns.          |
| Detects suspicious activities on a specific host.            | Detects suspicious activities across a network segment. |
| Example: Detecting unauthorized changes to system files.     | Example: Detecting network port scanning.               |

## 6. Important Terms

| Term                            | Meaning                                                                    |
| ------------------------------- | -------------------------------------------------------------------------- |
| Host                            | An individual device connected to a network, such as a computer or server. |
| Host-Based Agent                | Software installed on a host to collect and monitor security information.  |
| System Logs                     | Records of activities and events occurring on a computer or server.        |
| Detection Engine                | Analyzes collected information to identify suspicious activities.          |
| Security Alert                  | A notification generated when suspicious activities are detected.          |
| File Integrity Monitoring (FIM) | Monitors files to detect unauthorized modifications.                       |

## 7. Real-World Example: Wazuh

**Wazuh** is an open-source security monitoring platform that uses agents to monitor endpoints.

Example workflow:

1. Install Wazuh Agent on Windows Server.
2. The agent monitors activities on Windows Server.
3. The agent collects relevant security events and sends data to the Wazuh Manager.
4. The manager analyzes the data using configured detection rules.
5. If suspicious activity is detected, an alert is generated.

## 8. Important CompTIA Security+ Exam Notes

- HIDS = Host-Based Intrusion Detection System.
- Monitors an individual computer, server, or endpoint.
- Uses a host-based agent to collect and monitor information.
- Monitors system logs, file integrity, processes, and other host activities.
- Detects unauthorized file modifications, malware, and suspicious processes.
- Generates alerts for administrators or SOC analysts.
- Does not necessarily block malicious activities.

**Remember:**

- HIDS = Monitors an individual host.
- NIDS = Monitors network traffic.
- IDS = Detects and alerts.
- IPS = Detects and prevents.
