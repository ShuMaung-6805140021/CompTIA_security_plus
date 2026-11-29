# Detection – Incident Response

## 1. What is Detection?

**Detection** is the process of identifying suspicious activities, abnormal behavior, or potential security threats within an organization's systems, networks, applications, and endpoints.

The main goal of detection is to identify potential security incidents as early as possible so that the security team can investigate and respond before significant damage occurs.

**Example:**

Imagine an attacker attempts to access a company's server using stolen credentials.

A security monitoring system detects:

- Multiple failed login attempts.
- A successful login from an unusual IP address.
- Access outside normal working hours.
- Unusual access to sensitive files.

The security team receives an alert and begins investigating the activity.

## 2. Common Detection Sources

Organizations use different security tools and systems to detect potential threats.

| Detection Source | Purpose                                                                    |
| ---------------- | -------------------------------------------------------------------------- |
| SIEM             | Collects and analyzes security logs to identify suspicious activities.     |
| IDS              | Monitors network traffic and detects potential attacks.                    |
| IPS              | Detects and blocks malicious network traffic.                              |
| EDR              | Monitors endpoints and detects suspicious processes and activities.        |
| NDR              | Analyzes network traffic to identify abnormal behavior and threats.        |
| Firewall         | Monitors network connections and identifies potentially malicious traffic. |
| Antivirus        | Detects malware and other malicious files.                                 |
| System Logs      | Provide records of system activities that can reveal suspicious behavior.  |

## 3. Types of Detection

### 1. Signature-Based Detection

**Signature-Based Detection** identifies threats by comparing files, network traffic, or activities against known malicious patterns or signatures.

**Example:**

An antivirus program detects a malware file by matching its hash or code pattern against its database of known malware signatures.

**Key point:** Detects known threats using predefined signatures.

### 2. Anomaly-Based Detection

**Anomaly-Based Detection** identifies suspicious activities by comparing current behavior against an established baseline of normal behavior.

If an activity significantly deviates from normal behavior, the system generates an alert.

**Example:**

An employee normally downloads 50 MB of data daily.

Suddenly, the employee's account downloads 20 GB of sensitive company data.

The security monitoring system identifies this unusual activity and generates an alert.

**Key point:** Detects unusual behavior that deviates from normal patterns.

### 3. Behavior-Based Detection

**Behavior-Based Detection** identifies threats by analyzing the actions and behavior of users, applications, processes, or systems.

Instead of relying only on known malware signatures, it looks for suspicious actions that may indicate malicious activity.

**Example:**

An endpoint security solution detects a process that:

- Attempts to disable antivirus software.
- Modifies critical system files.
- Encrypts multiple files rapidly.
- Attempts to access sensitive directories.

These behaviors may indicate ransomware activity.

**Key point:** Detects threats by analyzing suspicious actions and behavior.

## 4. Detection vs. Prevention

| Detection                                   | Prevention                             |
| ------------------------------------------- | -------------------------------------- |
| Identifies potential threats.               | Stops or blocks potential threats.     |
| Generates security alerts.                  | Takes protective actions.              |
| Helps security teams investigate incidents. | Helps prevent attacks from succeeding. |
| Example: IDS.                               | Example: IPS.                          |

## 5. Real-World Example: Detecting a Brute-Force Attack

Imagine an attacker attempts to access a company's Windows Server using a brute-force attack.

### Detection Workflow

1. **Monitor Login Attempts**
   - The SIEM collects authentication logs from Windows Server.

2. **Identify Suspicious Activity**
   - The system detects hundreds of failed login attempts.

3. **Generate an Alert**
   - SIEM generates an alert indicating possible brute-force activity.

4. **Notify Security Analysts**
   - Security analysts receive the alert and investigate.

5. **Investigate the Activity**
   - Analysts examine source IP addresses, usernames, timestamps, and authentication logs.

**Result:**

The security team identifies a potential brute-force attack and can begin incident response activities.

## 6. Important Exam Points – CompTIA Security+ SY0-701

| Concept                   | What to Remember                                        |
| ------------------------- | ------------------------------------------------------- |
| Detection                 | Identifies suspicious activities and potential threats. |
| Signature-Based Detection | Detects known threats using predefined signatures.      |
| Anomaly-Based Detection   | Detects activities that deviate from normal behavior.   |
| Behavior-Based Detection  | Detects threats by analyzing suspicious actions.        |
| SIEM                      | Collects and analyzes security logs.                    |
| IDS                       | Detects suspicious network activities.                  |
| IPS                       | Detects and blocks malicious traffic.                   |
| EDR                       | Detects suspicious endpoint activities.                 |
| NDR                       | Detects suspicious network behavior.                    |

## 7. Quick Exam Memory Tricks

- **Signature-Based:** Match against known threats.
- **Anomaly-Based:** Find unusual activities.
- **Behavior-Based:** Analyze suspicious actions.
- **SIEM:** Analyze logs and generate alerts.
- **IDS:** Detect attacks.
- **IPS:** Detect and block attacks.
- **EDR:** Detect endpoint threats.
- **NDR:** Detect network threats.

- Antivirus detects malware using a known signature → **Signature-Based Detection**.
- An employee suddenly downloads an unusually large amount of data → **Anomaly-Based Detection**.
- A process attempts to disable antivirus software → **Behavior-Based Detection**.
- A system detects hundreds of failed login attempts → **Detection of potential brute-force activity**.

**Remember:** Detection identifies potential security threats. It does not automatically mean that a confirmed security incident has occurred. Security analysts must investigate and validate suspicious activities.
