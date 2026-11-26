# Digital Forensics

## 1. What Is Digital Forensics?

**Digital Forensics** is the process of identifying, collecting, preserving, examining, and analyzing digital evidence from computers, networks, mobile devices, and other digital systems.

In cybersecurity, digital forensics is used to investigate security incidents and understand what happened during a cyberattack.

**Main goals:**

- Identify what happened during a security incident.
- Determine how an attacker gained access.
- Identify compromised systems and accounts.
- Recover deleted or hidden digital evidence.
- Track attacker activities.
- Preserve evidence for legal or disciplinary proceedings.

**Example:**

An attacker compromises a company's Windows Server and steals confidential information.

A digital forensic investigator examines:

- Windows Event Logs.
- System files.
- Browser history.
- Network traffic.
- Deleted files.
- User login activities.

The investigator analyzes the evidence to determine how the attacker gained access and what information was stolen.

## 2. Main Steps in Digital Forensics

There are five important steps.

### Step 1: Identification

Identify potential sources of digital evidence.

**Examples:**

- Computers and laptops.
- Servers.
- Mobile devices.
- Hard drives and USB drives.
- Network devices.
- Cloud storage.

### Step 2: Preservation

Protect digital evidence from modification, deletion, or contamination.

**Examples:**

- Prevent unauthorized access.
- Use write blockers when appropriate.
- Create forensic images.
- Calculate cryptographic hashes.

**Important:** Evidence must remain unchanged to maintain its integrity.

### Step 3: Collection (Acquisition)

Collect digital evidence from the identified devices and systems.

**Examples:**

- Create a forensic image of a hard drive.
- Collect system logs.
- Capture network traffic.
- Collect memory dumps.
- Acquire relevant files.

### Step 4: Examination and Analysis

Examine the collected evidence to identify useful information.

**Examples:**

- Recover deleted files.
- Examine browser history.
- Analyze suspicious processes.
- Investigate login activities.
- Identify malware.
- Reconstruct attack timelines.

### Step 5: Documentation and Reporting

Document the investigation process and report the findings.

**Examples:**

- Evidence collected.
- Tools used.
- Investigation methods.
- Findings and conclusions.
- Date and time of evidence collection.

## 3. Types of Digital Forensics

| Type               | Explanation                                     | Example                                           |
| ------------------ | ----------------------------------------------- | ------------------------------------------------- |
| Computer Forensics | Investigates computers and storage devices      | Analyze hard drives and recover deleted files     |
| Network Forensics  | Investigates network traffic and communications | Analyze PCAP files                                |
| Mobile Forensics   | Investigates smartphones and tablets            | Recover messages and call history                 |
| Memory Forensics   | Examines data stored in RAM                     | Identify running malware and suspicious processes |
| Cloud Forensics    | Investigates cloud environments and services    | Analyze cloud access logs                         |
| Database Forensics | Investigates database activities                | Identify unauthorized database access             |

## 4. Important Digital Forensics Concepts

### A. Forensic Imaging

**Forensic Imaging** is the process of creating an exact bit-by-bit copy of a digital storage device.

**Example:**

An investigator creates a forensic image of a suspect's hard drive instead of directly examining the original drive.

**Purpose:**

- Preserve the original evidence.
- Prevent accidental modification.
- Allow investigators to examine a copy.
- Maintain evidence integrity.

### B. Hashing

**Hashing** is used to generate a unique fixed-length value from digital data.

**Common hashing algorithms:**

- MD5
- SHA-1
- SHA-256

**Example:**

An investigator calculates the SHA-256 hash of an original hard drive image and its forensic copy.

If the hashes match, this supports the conclusion that the two images contain identical data.

**Purpose:** Verify evidence integrity.

### C. Write Blocker

A **Write Blocker** is a hardware or software tool that prevents data from being written to a storage device during forensic acquisition.

**Example:**

An investigator connects a suspect's hard drive through a hardware write blocker.

The investigator can read and acquire the data without modifying the original drive.

**Purpose:** Protect original digital evidence from modification.

### D. Chain of Custody

**Chain of Custody** is the documentation that records who collected, handled, accessed, transferred, and stored digital evidence.

It helps demonstrate that evidence has been properly controlled and maintained.

**Information recorded includes:**

- Who collected the evidence.
- Date and time of collection.
- Evidence description.
- Who accessed the evidence.
- When evidence was transferred.
- Where evidence was stored.

**Purpose:** Maintain evidence integrity and accountability.

## 5. Volatile vs. Non-Volatile Evidence

| Volatile Evidence                                         | Non-Volatile Evidence                        |
| --------------------------------------------------------- | -------------------------------------------- |
| Temporary data                                            | Persistent data                              |
| Usually lost when power is removed                        | Remains after power is removed               |
| Stored mainly in RAM and active system state              | Stored on persistent storage                 |
| Requires timely collection                                | Can generally be collected later             |
| Example: Running processes and active network connections | Example: Hard drives, SSDs, and stored files |

**Important:** Volatile evidence should generally be collected before shutting down a running system because it may disappear.

## 6. Order of Volatility (OOV)

**Order of Volatility** refers to the order in which digital evidence should be collected, starting with the most volatile information and moving toward less volatile information.

**A typical order is:**

1. CPU registers and cache.
2. RAM (memory).
3. Active network connections and routing information.
4. Running processes and system state.
5. Temporary file systems.
6. Hard drives and SSDs.
7. Remote logs and archival data.

**Example:**

If an investigator immediately shuts down a compromised server, information stored in RAM may be lost.

Therefore, investigators should consider collecting volatile evidence before shutting down the system.

## 7. Tools Used in Digital Forensics

| Tool         | Purpose                                                    |
| ------------ | ---------------------------------------------------------- |
| Autopsy      | Analyze disk images and investigate digital evidence       |
| FTK Imager   | Create forensic images and examine storage devices         |
| EnCase       | Perform digital forensic investigations                    |
| Volatility   | Analyze memory dumps                                       |
| Wireshark    | Analyze captured network traffic                           |
| Magnet AXIOM | Examine digital evidence from computers and mobile devices |
| KAPE         | Collect and process Windows forensic artifacts             |

## 8. Digital Forensics in Incident Response

Digital forensics supports incident response by helping investigators understand security incidents and preserve evidence.

| Incident Response Phase | How Digital Forensics Helps                                          |
| ----------------------- | -------------------------------------------------------------------- |
| Preparation             | Prepare forensic tools and evidence-handling procedures              |
| Detection and Analysis  | Examine evidence to understand the incident                          |
| Containment             | Identify affected systems and preserve relevant evidence             |
| Eradication             | Identify malicious files, persistence mechanisms, and attacker tools |
| Recovery                | Verify system integrity and investigate remaining threats            |
| Lessons Learned         | Document findings and improve security procedures                    |

## 9. Digital Forensics vs. Incident Investigation

| Digital Forensics                                                 | Incident Investigation                                         |
| ----------------------------------------------------------------- | -------------------------------------------------------------- |
| Focuses on collecting, preserving, and analyzing digital evidence | Focuses on understanding and investigating a security incident |
| Uses forensic tools and techniques                                | Uses logs, alerts, interviews, and other investigation methods |
| Maintains evidence integrity                                      | Determines incident scope and impact                           |
| May support legal proceedings                                     | Helps organizations respond to security incidents              |
| Example: Recover deleted files from a hard drive                  | Example: Determine which systems were compromised              |

## 10. Important CompTIA Security+ Exam Notes

Remember these key concepts for SY0-701:

- **Digital Forensics:** Collects, preserves, examines, and analyzes digital evidence.
- **Forensic Imaging:** Creates a bit-by-bit copy of a storage device.
- **Hashing:** Verifies the integrity of digital evidence.
- **Write Blocker:** Prevents modification of original storage media.
- **Chain of Custody:** Documents the handling and transfer of evidence.
- **Volatile Evidence:** Temporary data that may disappear when power is removed.
- **Non-Volatile Evidence:** Data that remains stored after power is removed.
- **Order of Volatility:** Collect the most volatile evidence first.

**Exam Tip:** Pay close attention to these scenarios:

| Exam Scenario                                  | Likely Answer       |
| ---------------------------------------------- | ------------------- |
| Prevent modification of an original hard drive | Write Blocker       |
| Verify that a forensic copy has not changed    | Hashing             |
| Create an exact copy of a hard drive           | Forensic Imaging    |
| Document who handled digital evidence          | Chain of Custody    |
| Collect RAM before shutting down a system      | Volatile Evidence   |
| Determine which evidence to collect first      | Order of Volatility |

## 11. Test Your Knowledge

### Question 1

A forensic investigator wants to examine a suspect's hard drive without modifying the original data. Which tool should the investigator use?

A. SIEM

B. Write Blocker

C. Firewall

D. IDS

**Answer: B. Write Blocker**

### Question 2

An investigator calculates the SHA-256 hash of an original forensic image and its copy. What is the primary purpose?

A. Encrypt the hard drive.

B. Recover deleted files.

C. Verify evidence integrity.

D. Detect network attacks.

**Answer: C. Verify evidence integrity.**

### Question 3

Which type of evidence is most likely to disappear when a computer is powered off?

A. Hard drive files

B. Archived logs

C. RAM contents

D. Stored documents

**Answer: C. RAM contents**

### Question 4

Which concept documents who collected, accessed, transferred, and stored digital evidence?

A. Order of Volatility

B. Chain of Custody

C. Hashing

D. Forensic Imaging

**Answer: B. Chain of Custody**

### Question 5

A forensic investigator needs to create an exact bit-by-bit copy of a suspect's hard drive. What should the investigator perform?

A. Forensic Imaging

B. Vulnerability Scanning

C. Network Monitoring

D. Data Encryption

**Answer: A. Forensic Imaging**
