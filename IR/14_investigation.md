# Investigation in Incident Response

## 1. What Is an Investigation?

**Investigation** is the process of examining security events, collecting evidence, and analyzing information to determine what happened, how an attack occurred, which systems were affected, and who or what may be responsible.

In cybersecurity, investigation helps security analysts understand the nature and scope of a security incident.

**Main goals:**

- Identify what happened.
- Determine how the attack occurred.
- Identify affected systems and accounts.
- Find the attacker's activities.
- Determine the impact of the incident.
- Collect evidence for further analysis.

**Example:**

A SIEM system generates an alert indicating multiple failed login attempts followed by a successful login from an unusual location.

A security analyst investigates:

- Authentication logs.
- User login history.
- Source IP addresses.
- Account activities.
- Access to sensitive files.

The analyst determines whether the account has been compromised.

## 2. Main Steps in a Security Investigation

### Step 1: Identify the Incident

Determine whether a security event is actually a security incident.

**Examples:**

- Suspicious login attempts.
- Malware detection.
- Unusual network traffic.
- Unauthorized account access.

### Step 2: Collect Evidence

Gather relevant information from different sources.

**Examples:**

- SIEM logs.
- Firewall logs.
- Windows Event Logs.
- EDR data.
- Network traffic.
- Authentication logs.

### Step 3: Analyze Evidence

Examine the collected information to understand what happened.

**Examples:**

- Identify suspicious IP addresses.
- Investigate unusual processes.
- Analyze malware behavior.
- Identify unauthorized account activities.

### Step 4: Determine the Scope

Identify how far the attack has spread and which systems are affected.

**Examples:**

- Number of compromised computers.
- Number of affected user accounts.
- Accessed or stolen data.
- Other potentially affected servers.

### Step 5: Document Findings

Record all investigation findings.

**Examples:**

- Date and time of the incident.
- Source IP addresses.
- Affected systems.
- Attack techniques.
- Evidence collected.
- Actions taken.

## 3. Types of Evidence in a Security Investigation

| Evidence Type          | Explanation                             | Example                         |
| ---------------------- | --------------------------------------- | ------------------------------- |
| Digital Evidence       | Information stored electronically       | Files, emails, logs             |
| Network Evidence       | Information from network communications | PCAP files, firewall logs       |
| System Evidence        | Information from operating systems      | Windows Event Logs              |
| Endpoint Evidence      | Information collected from endpoints    | EDR alerts, process information |
| User Activity Evidence | Records of user activities              | Login history, access records   |

## 4. Investigation Techniques

| Technique                       | Explanation                                     |
| ------------------------------- | ----------------------------------------------- |
| Log Analysis                    | Examine logs to identify suspicious activities  |
| Network Analysis                | Investigate network traffic and connections     |
| Malware Analysis                | Examine suspicious files and malware behavior   |
| Behavioral Analysis             | Identify unusual user or system behavior        |
| Threat Hunting                  | Proactively search for hidden threats           |
| Hypothesis-Driven Investigation | Develop a hypothesis and test it using evidence |

## 5. Investigation vs. Threat Hunting

| Investigation                                       | Threat Hunting                                     |
| --------------------------------------------------- | -------------------------------------------------- |
| Examines a suspected or confirmed security incident | Proactively searches for hidden threats            |
| Often starts with an alert or reported incident     | Can start without any security alert               |
| Determines what happened and the impact             | Looks for threats that may have bypassed detection |
| Focuses on understanding an incident                | Focuses on discovering hidden malicious activities |

## 6. Investigation in the Incident Response Lifecycle

Investigation is especially important during the Detection and Analysis phase.

| Incident Response Phase | Investigation Activities                                            |
| ----------------------- | ------------------------------------------------------------------- |
| Preparation             | Prepare investigation procedures and logging capabilities           |
| Detection and Analysis  | Investigate alerts, collect evidence, and determine incident scope  |
| Containment             | Identify affected systems and help determine isolation requirements |
| Eradication             | Identify and remove malicious components                            |
| Recovery                | Verify that affected systems are safe to restore                    |
| Lessons Learned         | Document findings and improve security procedures                   |

## 7. Important CompTIA Security+ Exam Notes

Remember these key concepts for SY0-701:

- **Investigation:** Examines security incidents to determine what happened.
- **Evidence Collection:** Gathers logs, files, network traffic, and other relevant information.
- **Evidence Analysis:** Examines collected information to identify malicious activities.
- **Scope:** Determines how many systems, accounts, and resources are affected.
- **Documentation:** Records investigation findings and actions taken.
- **Chain of Custody:** Documents who handled evidence, when it was handled, and how it was transferred to maintain evidence integrity.

**Exam Tip:** If a question describes a security analyst examining logs, collecting evidence, identifying affected systems, and determining how an attack occurred, the answer is likely related to **Incident Investigation**.

## 8. Test Your Knowledge

### Question 1

A security analyst receives an alert about suspicious login activities. The analyst examines authentication logs, source IP addresses, and user activities to determine whether an account was compromised.

What is the analyst performing?

A. Vulnerability Scanning

B. Incident Investigation

C. Patch Management

D. Disaster Recovery

**Answer: B. Incident Investigation**

### Question 2

Which activity determines how many systems and user accounts have been affected by a cyberattack?

A. Scope Determination

B. Patch Management

C. Encryption

D. Backup Management

**Answer: A. Scope Determination**

### Question 3

What is the purpose of maintaining a Chain of Custody?

A. Improve network performance.

B. Encrypt sensitive files.

C. Maintain documentation of evidence handling and integrity.

D. Automatically detect malware.

**Answer: C. Maintain documentation of evidence handling and integrity.**
