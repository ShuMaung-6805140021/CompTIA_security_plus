# Forensic Analysis Layers (Digital Forensics)

**Forensic Analysis Layers** refer to the different areas of digital systems that investigators examine when investigating a cybersecurity incident.

Different types of forensic analysis focus on different sources of digital evidence.

There are five important layers:

1. Disk Forensics
2. Memory Forensics
3. Network Forensics
4. Cloud Forensics
5. Software-as-a-Service (SaaS) Forensics

Let's understand each one with examples.

## 1. Disk Forensics

**Disk Forensics** is the process of collecting and analyzing digital evidence stored on storage devices, such as:

- Hard disk drives (HDDs)
- Solid-state drives (SSDs)
- USB drives
- Memory cards
- External storage devices

Investigators examine storage devices to discover what happened on a computer.

**What can investigators find?**

- Existing files and folders
- Deleted files
- Malware and suspicious programs
- Browser history
- Downloaded files
- Operating system logs
- File access timestamps
- Evidence of unauthorized access

**Example:**

Imagine an employee is suspected of stealing confidential company documents.

A forensic investigator examines the employee's hard drive and discovers:

- Confidential files that were accessed.
- USB device connection history.
- Recently deleted documents.
- Suspicious file transfers.

These findings may help investigators understand how the information was stolen.

**Common tools:**

- FTK Imager
- Autopsy
- EnCase
- X-Ways Forensics

**Key idea:** Disk forensics focuses on evidence stored on storage devices.

## 2. Memory Forensics

**Memory Forensics** is the process of collecting and analyzing data stored in a computer's RAM (Random Access Memory).

Unlike disk forensics, which focuses on stored data, memory forensics focuses on information that is currently or was recently held in memory.

**What can investigators find?**

- Running processes
- Active network connections
- Malware running in memory
- Encryption keys
- Passwords or credentials that may be present in memory
- Command history and command-line arguments
- Injected code and suspicious processes

**Example:**

Imagine a computer is infected with fileless malware.

The malware runs directly in memory without necessarily creating a traditional malicious file on the hard drive.

A disk investigation might not reveal the full malware activity.

However, a memory investigator can capture a RAM dump and analyze it to discover:

- Suspicious running processes.
- Malicious code injected into legitimate processes.
- Active connections to suspicious IP addresses.

**Common tools:**

- Volatility
- MemProcFS
- Redline
- WinPmem

**Important concept: Volatile Evidence**

RAM is volatile memory, meaning its contents can disappear when the computer loses power or shuts down.

Therefore, investigators often need to capture memory before shutting down the system.

**Key idea:** Memory forensics focuses on evidence found in RAM, including running malware and active processes.

## 3. Network Forensics

**Network Forensics** is the process of capturing, monitoring, and analyzing network traffic to investigate suspicious or malicious activities.

Investigators examine communication between devices across a network.

**What can investigators find?**

- Suspicious network connections
- Communication with malicious IP addresses
- Data exfiltration
- Unusual DNS requests
- Command-and-control (C2) communication
- Port scanning activities
- Unauthorized network access

**Example:**

Imagine a company suspects that an attacker has stolen confidential information from its internal network.

A network forensic investigator analyzes packet captures using Wireshark and discovers:

- A computer communicating with a suspicious external IP address.
- Unusual outbound traffic.
- Large amounts of data being transferred outside the company.

These findings may indicate data exfiltration.

**Common tools:**

- Wireshark
- tcpdump
- Zeek
- NetworkMiner
- Security Onion

**Important concept: Packet Capture (PCAP)**

A PCAP file contains captured network packets that investigators can analyze to understand network communication.

For example, investigators can examine:

- Source and destination IP addresses.
- Source and destination ports.
- Protocols.
- Packet timestamps.
- Communication patterns.

**Key idea:** Network forensics focuses on evidence from network traffic and communication.

## 4. Cloud Forensics

**Cloud Forensics** is the process of collecting and analyzing digital evidence from cloud computing environments.

Organizations commonly use cloud platforms to store data, host applications, and manage infrastructure.

Examples include:

- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)

**What can investigators find?**

- Cloud access logs
- User authentication records
- Virtual machine activity
- Cloud storage access history
- Unauthorized account access
- Suspicious API calls
- Changes to cloud configurations

**Example:**

Imagine an attacker gains unauthorized access to a company's AWS account.

A cloud forensic investigator examines AWS logs and discovers:

- An unusual login from an unfamiliar location.
- A suspicious API call.
- Unauthorized access to an S3 bucket.
- A virtual machine created without authorization.

These findings help investigators understand how the attacker accessed the cloud environment and what resources were affected.

**Common tools and services:**

- AWS CloudTrail
- AWS CloudWatch
- Microsoft Azure Monitor
- Microsoft Defender for Cloud
- Google Cloud Audit Logs

**Important concept: Cloud Logs**

Cloud platforms maintain logs that record activities performed by users, applications, and services.

For example, AWS CloudTrail can record API activity in an AWS account.

**Key idea:** Cloud forensics focuses on evidence from cloud infrastructure, services, and environments.

## 5. Software-as-a-Service (SaaS) Forensics

**SaaS Forensics** is the process of collecting and analyzing digital evidence from Software-as-a-Service applications.

SaaS applications are cloud-based software services that users access through a web browser or application.

Examples include:

- Microsoft 365
- Google Workspace
- Salesforce
- Dropbox
- Slack

Unlike traditional software installed and managed on a local computer, SaaS applications are hosted and managed by service providers.

**What can investigators find?**

- User login history
- File sharing activities
- File download and upload records
- Email activity
- Deleted files or messages, if records are available
- Changes to user permissions
- Suspicious account activity

**Example:**

Imagine an employee is suspected of leaking confidential company information through Google Drive.

A SaaS forensic investigator examines Google Workspace audit logs and discovers:

- The employee accessed confidential documents.
- The employee shared files with an external account.
- Several files were downloaded.
- The employee accessed the account at unusual times.

These findings may help investigators determine whether company information was improperly shared.

**Common tools and services:**

- Microsoft Purview
- Google Workspace investigation tools
- Salesforce Event Monitoring
- SaaS audit logs
- Cloud-based SIEM platforms

**Important concept: Audit Logs**

Audit logs record activities performed by users within an application.

For example, Microsoft 365 audit logs can help investigators identify activities such as:

- User sign-ins.
- File access.
- File sharing.
- Email-related activities.
- Changes to permissions.

**Key idea:** SaaS forensics focuses on evidence from cloud-based applications and user activities within those applications.

## 6. Comparison of the Five Forensic Analysis Layers

| Forensic Layer    | Main Focus           | Example Evidence                                       |
| ----------------- | -------------------- | ------------------------------------------------------ |
| Disk Forensics    | Storage devices      | Deleted files, browser history, malware files          |
| Memory Forensics  | RAM                  | Running processes, injected code, encryption keys      |
| Network Forensics | Network traffic      | IP addresses, packets, suspicious connections          |
| Cloud Forensics   | Cloud infrastructure | API calls, cloud access logs, virtual machine activity |
| SaaS Forensics    | Cloud applications   | File sharing, login history, email activity            |

## 7. Real-World Example: Investigating a Cyberattack

Imagine an attacker compromises a company's employee account and steals confidential information.

A forensic investigation team may use all five layers:

| Forensic Layer    | What Investigators Examine                                                                          |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| Disk Forensics    | Look for malware, downloaded files, and deleted documents on the employee's computer.               |
| Memory Forensics  | Identify suspicious processes and malware running in RAM.                                           |
| Network Forensics | Analyze network traffic to identify communication with the attacker and possible data exfiltration. |
| Cloud Forensics   | Investigate cloud infrastructure logs and suspicious API activity.                                  |
| SaaS Forensics    | Examine Google Drive or Microsoft 365 logs to identify unauthorized file access and sharing.        |

By combining evidence from all five layers, investigators can build a more complete picture of the attack.

## 8. Important Concepts to Remember for CompTIA Security+ SY0-701

| Concept           | Remember This                                                         |
| ----------------- | --------------------------------------------------------------------- |
| Disk Forensics    | Investigates files and evidence stored on storage devices.            |
| Memory Forensics  | Investigates RAM, running processes, and memory-resident malware.     |
| Network Forensics | Investigates network traffic and suspicious communication.            |
| Cloud Forensics   | Investigates cloud infrastructure, resources, and activity logs.      |
| SaaS Forensics    | Investigates activities within cloud-based applications.              |
| Volatile Evidence | Evidence that can disappear when power is lost, such as RAM contents. |
| PCAP              | A file containing captured network packets.                           |
| Audit Logs        | Records of activities performed by users and systems.                 |

### Practice Questions

**Question 1**

A security investigator wants to identify malware running directly in a computer's RAM. Which forensic analysis should be performed?

A. Disk Forensics  
B. Memory Forensics  
C. Network Forensics  
D. Cloud Forensics

**Answer: B. Memory Forensics**

**Question 2**

A company suspects that an attacker is transferring confidential information to an external server. Which forensic analysis would help investigate the network communication?

A. Disk Forensics  
B. Memory Forensics  
C. Network Forensics  
D. SaaS Forensics

**Answer: C. Network Forensics**

**Question 3**

An investigator examines AWS CloudTrail logs to identify suspicious API calls and unauthorized changes to cloud resources. Which forensic analysis is this?

A. Disk Forensics  
B. Network Forensics  
C. Cloud Forensics  
D. Memory Forensics

**Answer: C. Cloud Forensics**

**Question 4**

An employee shares confidential company documents with an external user through Google Drive. Which forensic analysis would be most relevant?

A. SaaS Forensics  
B. Disk Forensics  
C. Memory Forensics  
D. Network Forensics

**Answer: A. SaaS Forensics**

**Question 5**

An investigator needs to examine captured network packets to identify suspicious communication between an internal computer and an external IP address. Which file format might be analyzed?

A. E01  
B. PCAP  
C. DOCX  
D. JPEG

**Answer: B. PCAP**

## 9. Easy Way to Remember

**Disk Forensics**

- What is stored on the disk?

**Memory Forensics**

- What is happening in RAM?

**Network Forensics**

- What is happening across the network?

**Cloud Forensics**

- What is happening in cloud infrastructure?

**SaaS Forensics**

- What are users doing inside cloud applications?

**The most important thing to remember:** Each forensic layer investigates a different source of digital evidence. Investigators may combine multiple layers to understand what happened during a cyberattack.
