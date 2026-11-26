# Hypothesis-Driven Investigations

## 1. What Is a Hypothesis-Driven Investigation?

**Hypothesis-Driven Investigation** is an investigation approach in which security analysts develop an assumption (hypothesis) about a possible security threat and then collect and analyze evidence to determine whether the assumption is true or false.

In cybersecurity, analysts use this approach during **Threat Hunting** to proactively search for hidden threats that may not have triggered security alerts.

**Main idea:** Start with a possible threat, investigate it using available evidence, and confirm or reject the hypothesis.

**Example:**

A security analyst suspects that an attacker may have compromised an employee's account.

The analyst creates the following hypothesis:

"An attacker may be using stolen employee credentials to access the company's network."

The analyst investigates:

- Login history
- Failed login attempts
- Unusual login locations
- Login times
- Access to sensitive files
- Unusual user activities

After analyzing the evidence, the analyst determines whether the account has actually been compromised.

## 2. Steps in a Hypothesis-Driven Investigation

There are five main steps:

### Step 1: Develop a Hypothesis

Create an assumption about a possible security threat.

**Examples:**

- An attacker may be using PowerShell to execute malicious commands.
- An employee account may have been compromised.
- An attacker may be moving laterally between computers.

### Step 2: Collect Data

Gather relevant information from security tools and systems.

**Examples:**

- SIEM logs
- Firewall logs
- Windows Event Logs
- EDR data
- Network traffic
- Authentication logs

### Step 3: Analyze Evidence

Examine the collected information to identify suspicious activities or patterns.

**Examples:**

- Multiple failed login attempts.
- Successful login from an unusual location.
- Unexpected PowerShell execution.
- Unusual connections between internal computers.

### Step 4: Validate the Hypothesis

Determine whether the collected evidence supports or rejects the original assumption.

There are two possible outcomes:

- **Confirmed:** Evidence supports the hypothesis.
- **Rejected:** Evidence does not support the hypothesis.

### Step 5: Take Action

If a threat is confirmed:

- Investigate the scope of the attack.
- Contain compromised systems.
- Remove malicious activities.
- Improve security monitoring.

If the hypothesis is rejected, document the findings and consider other possible explanations.

## 3. Practical Example

**Scenario:**

A security analyst notices unusual network traffic coming from an employee's computer.

The analyst suspects that the computer may be communicating with a Command and Control (C2) server.

**Investigation:**

1. **Hypothesis:** The employee's computer may be infected with malware and communicating with a C2 server.
2. **Collect Data:** Examine firewall logs, DNS logs, and network traffic.
3. **Analyze Evidence:** Discover repeated connections to a suspicious external IP address.
4. **Validate:** Compare the IP address against threat intelligence sources and investigate the communication pattern.
5. **Take Action:** If malicious activity is confirmed, isolate the computer and investigate the malware.

**Result:** The analyst determines whether the suspicious network activity is actually associated with malware.

## 4. Hypothesis-Driven Investigation vs. Alert-Based Investigation

| Hypothesis-Driven Investigation                   | Alert-Based Investigation                                  |
| ------------------------------------------------- | ---------------------------------------------------------- |
| Starts with an assumption about a possible threat | Starts with a security alert                               |
| Proactive approach                                | Usually reactive approach                                  |
| Actively searches for hidden threats              | Investigates detected suspicious activities                |
| Does not require an existing alert                | Usually triggered by an alert                              |
| Commonly used in threat hunting                   | Commonly used in security monitoring and incident response |

## 5. Tools Used in Hypothesis-Driven Investigations

| Tool                            | Purpose                                                 |
| ------------------------------- | ------------------------------------------------------- |
| Splunk                          | Search and analyze security logs                        |
| Microsoft Sentinel              | Investigate security events and correlate data          |
| Wireshark                       | Analyze network traffic                                 |
| Microsoft Defender for Endpoint | Investigate endpoint activities                         |
| Windows Event Viewer            | Examine Windows system and security logs                |
| Threat Intelligence Platforms   | Check suspicious IP addresses, domains, and file hashes |

## 6. Important CompTIA Security+ Exam Notes

Remember these key points for SY0-701:

- **Hypothesis-Driven Investigation:** Starts with an assumption about a possible security threat.
- **Hypothesis:** A proposed explanation that must be tested using evidence.
- **Data Collection:** Gather relevant logs and security information.
- **Evidence Analysis:** Examine data for suspicious activities and patterns.
- **Validation:** Confirm or reject the hypothesis based on evidence.
- **Threat Hunting:** Often uses hypothesis-driven investigations to discover hidden threats.

**Exam Tip:** If a question describes a security analyst creating an assumption about a possible attack and then collecting logs and analyzing evidence to verify it, the answer is likely **Hypothesis-Driven Investigation**.

## 7. Test Your Knowledge

### Question 1

A security analyst suspects that an attacker may be using stolen credentials to access an organization's network. The analyst examines authentication logs and login history to verify the suspicion.

What investigation approach is being used?

A. Vulnerability Scanning

B. Hypothesis-Driven Investigation

C. Patch Management

D. Disaster Recovery

**Answer: B. Hypothesis-Driven Investigation**

### Question 2

What is the first step in a hypothesis-driven investigation?

A. Isolate the compromised computer.

B. Delete suspicious files.

C. Develop a hypothesis.

D. Restore the affected system.

**Answer: C. Develop a hypothesis.**

### Question 3

A security analyst investigates a suspicious IP address but discovers that the network traffic is legitimate. What should the analyst conclude?

A. The hypothesis is rejected.

B. The attack is confirmed.

C. The system must be isolated.

D. The malware must be removed.

**Answer: A. The hypothesis is rejected.**
