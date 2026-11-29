# Threat Hunting in Incident Response

## 1. What Is Threat Hunting?

**Threat Hunting** is the proactive process of searching for hidden threats, suspicious activities, and potential attackers inside an organization's network or systems.

Unlike traditional security monitoring, which mainly waits for alerts from security tools, threat hunting involves actively looking for threats that may have bypassed existing security controls.

**Example:**

An attacker compromises an employee's computer and secretly collects credentials.

The antivirus does not detect anything suspicious.

A threat hunter investigates:

- Unusual login activities.
- Suspicious PowerShell commands.
- Unexpected network connections.
- Unusual processes running in the background.

The goal is to discover the attacker before more damage occurs.

## 2. Threat Hunting vs. Threat Detection

| Threat Detection                 | Threat Hunting                                                        |
| -------------------------------- | --------------------------------------------------------------------- |
| Reactive approach                | Proactive approach                                                    |
| Waits for alerts                 | Actively searches for threats                                         |
| Uses automated security tools    | Uses tools and human investigation                                    |
| Identifies suspicious activities | Looks for hidden or unknown threats                                   |
| Example: SIEM generates an alert | Example: Analyst investigates unusual login patterns without an alert |

## 3. Threat Hunting Process

There are four important steps:

### Step 1: Establish a Hypothesis

Develop an assumption about a possible threat.

Example:

- An attacker may be using PowerShell to execute malicious commands.
- An attacker may have compromised an employee account.

### Step 2: Investigate and Collect Data

Collect information from different sources.

Examples:

- SIEM logs
- Endpoint Detection and Response (EDR)
- Firewall logs
- Network traffic
- Windows Event Logs

### Step 3: Analyze and Identify Threats

Look for suspicious patterns and activities.

Example:

- Multiple failed login attempts followed by a successful login.
- Unexpected connections to suspicious IP addresses.
- Unusual processes running on a server.

### Step 4: Respond and Improve Security

If a threat is discovered:

- Isolate compromised devices.
- Remove malicious files.
- Disable compromised accounts.
- Block malicious IP addresses.
- Update detection rules.

## 4. Common Threat Hunting Techniques

| Technique                | Explanation                         | Example                                       |
| ------------------------ | ----------------------------------- | --------------------------------------------- |
| Log Analysis             | Examine system and security logs    | Investigate unusual login attempts            |
| Network Traffic Analysis | Monitor network communications      | Find connections to suspicious IP addresses   |
| Endpoint Analysis        | Investigate endpoint activities     | Identify suspicious processes                 |
| Behavioral Analysis      | Look for unusual user behavior      | Employee account accessing unusual resources  |
| IOC Hunting              | Search for Indicators of Compromise | Search for known malicious IPs or file hashes |

### What Is IOC (Indicator of Compromise)?

**IOC (Indicator of Compromise)** is evidence that a system may have been compromised.

Examples:

- Malicious IP addresses
- Suspicious domain names
- Malware file hashes
- Unusual registry changes
- Suspicious files

## 5. Tools Used in Threat Hunting

| Tool                            | Purpose                                    |
| ------------------------------- | ------------------------------------------ |
| Splunk                          | Search and analyze security logs           |
| Microsoft Sentinel              | SIEM and security analytics                |
| Microsoft Defender for Endpoint | Detect and investigate endpoint threats    |
| Wireshark                       | Analyze network traffic                    |
| EDR                             | Monitor endpoint activities                |
| YARA                            | Identify malware using pattern-based rules |

## 6. Threat Hunting in the Incident Response Lifecycle

Threat hunting is particularly useful during the Detection and Analysis phase of incident response.

However, it can also support other phases.

| Incident Response Phase | How Threat Hunting Helps                                        |
| ----------------------- | --------------------------------------------------------------- |
| Preparation             | Develop hunting hypotheses and detection capabilities           |
| Detection and Analysis  | Search for hidden threats and investigate suspicious activities |
| Containment             | Identify other compromised systems                              |
| Eradication             | Find remaining malware and attacker persistence mechanisms      |
| Recovery                | Check whether systems are clean                                 |
| Lessons Learned         | Improve detection rules and future hunting activities           |

## 7. Practical Example (Real-World Scenario)

Imagine an attacker compromises a company's Windows Server.

The attacker creates a hidden account and uses it to access sensitive files.

The SIEM does not generate an alert.

A threat hunter decides to investigate unusual account activities.

**Investigation:**

1. Search Windows Event Logs for unusual account creation.
2. Identify a newly created account that was not authorized.
3. Investigate the account's login history.
4. Discover that the account accessed sensitive company files.
5. Confirm that the server has been compromised.

**Response:**

- Disable the malicious account.
- Isolate the compromised server if necessary.
- Investigate other potentially affected systems.
- Remove attacker persistence.
- Improve monitoring rules.

## 8. Important CompTIA Security+ Exam Notes

Remember these key concepts for SY0-701:

| Concept             | Meaning                                                            |
| ------------------- | ------------------------------------------------------------------ |
| Threat Hunting      | Proactively searches for hidden threats                            |
| Proactive           | Does not wait for security alerts                                  |
| Hypothesis          | An assumption about a possible threat that guides an investigation |
| IOC                 | Evidence that a system may have been compromised                   |
| SIEM                | Collects and analyzes security logs                                |
| EDR                 | Monitors and investigates endpoint activities                      |
| Behavioral Analysis | Identifies unusual activities and patterns                         |

## 9. Key Differences to Remember

- **Threat Hunting:** Proactively searches for hidden threats.
- **Threat Detection:** Identifies suspicious activities using security monitoring and detection tools.
- **Threat Intelligence:** Collects and analyzes information about potential threats and attackers.
- **Vulnerability Scanning:** Identifies security weaknesses in systems and networks.

**Exam Tip:** If a question describes a security analyst actively investigating suspicious activities without receiving an alert, the answer is likely **Threat Hunting**.
