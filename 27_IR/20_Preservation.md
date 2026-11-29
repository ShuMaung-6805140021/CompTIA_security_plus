# Preservation

**Preservation** is the process of protecting digital evidence from being deleted, modified, damaged, or destroyed during an investigation.

Its main purpose is to ensure that digital evidence remains **intact, reliable, and available** for future forensic analysis or legal proceedings.

In simple words, **Preservation means protecting evidence so investigators can examine it later without losing or changing important information.**

Examples of digital evidence that may need preservation include:

- Hard drives
- USB drives
- Emails
- Text messages
- Network logs
- Cloud storage files
- Database records
- Memory dumps
- System logs

## 1. Why Is Evidence Preservation Important?

Imagine a company discovers that an employee may have stolen confidential information.

The investigation team needs to preserve evidence such as:

- Emails exchanged with external accounts.
- Files accessed or downloaded by the employee.
- USB connection history.
- Browser history.
- Login records.
- Cloud storage activity.

If the evidence is deleted, modified, or overwritten before investigators collect it, important information may be permanently lost.

**Key purposes:**

1. **Maintain evidence integrity:** Prevent unauthorized modification of evidence.
2. **Prevent data loss:** Protect evidence from accidental or intentional deletion.
3. **Support forensic investigations:** Keep evidence available for future analysis.
4. **Support legal proceedings:** Ensure relevant evidence can be used in legal investigations.
5. **Maintain chain of custody:** Document how evidence is protected, accessed, and transferred.

## 2. Common Evidence Preservation Techniques

### 1. Forensic Imaging

**Forensic Imaging** creates a bit-by-bit copy of a storage device.

Instead of examining the original hard drive directly, investigators analyze the forensic copy.

**Example:**

An investigator creates a forensic image of an employee's hard drive using FTK Imager and preserves the original drive securely.

### 2. Hash Verification

Hashing helps investigators verify that digital evidence has not changed.

Common algorithms include:

- SHA-256
- SHA-1
- MD5 (older and not recommended for strong integrity protection)

**Example:**

| Evidence          | SHA-256 Hash |
| ----------------- | ------------ |
| Original evidence | `ABC123XYZ`  |
| Forensic copy     | `ABC123XYZ`  |

Matching hashes indicate that the compared data is identical with an extremely high level of confidence.

### 3. Write Blocker

A **Write Blocker** prevents data from being written to the original storage device during forensic acquisition.

Its purpose is to prevent investigators from accidentally modifying the original evidence.

**Example:**

An investigator connects a suspect's hard drive through a hardware write blocker before creating a forensic image.

### 4. Secure Storage

Evidence should be stored in a secure location to prevent unauthorized access, modification, or damage.

Examples:

- Locked evidence cabinets.
- Restricted-access forensic laboratories.
- Encrypted evidence storage.
- Access-controlled evidence repositories.

### 5. Legal Hold

**Legal Hold** is an instruction that requires an organization to preserve potentially relevant information because of an anticipated or ongoing legal case.

**Example:**

A company involved in a lawsuit instructs employees not to delete relevant emails, documents, or chat messages.

This prevents potentially important evidence from being destroyed.

### 6. Log Preservation

Investigators should preserve relevant system and security logs before they are overwritten or deleted.

Examples:

- Windows Event Logs
- Firewall logs
- Authentication logs
- DNS logs
- VPN logs
- Cloud audit logs

**Example:**

A company suspects unauthorized access to its network.

The security team exports and securely stores firewall and authentication logs before the log retention period expires.

## 3. What Is the Difference Between Preservation and Collection?

These two concepts are related but have different purposes.

| Concept      | Main Purpose                                                | Example                                         |
| ------------ | ----------------------------------------------------------- | ----------------------------------------------- |
| Preservation | Protects evidence from being changed, deleted, or destroyed | Prevent employees from deleting relevant emails |
| Collection   | Gathers evidence for investigation                          | Export emails and collect hard drive data       |

**Example:**

Imagine an employee is suspected of stealing company information.

1. **Preservation:** The company prevents relevant emails and documents from being deleted.
2. **Collection:** Investigators collect the emails and documents for examination.

**Key difference:** Preservation protects evidence, while collection gathers evidence.

## 4. Preservation vs. Forensic Imaging vs. Chain of Custody

| Concept          | Purpose                                                       |
| ---------------- | ------------------------------------------------------------- |
| Preservation     | Protects evidence from modification, deletion, or destruction |
| Forensic Imaging | Creates a bit-by-bit copy of a storage device                 |
| Chain of Custody | Documents who handled, transferred, and stored evidence       |
| Hashing          | Helps verify evidence integrity                               |

These concepts work together to maintain reliable digital evidence.

## 5. Real-World Example

Imagine a company discovers that an attacker has accessed an employee's Microsoft 365 account.

The security and investigation teams need to preserve evidence.

They might:

1. Preserve relevant Microsoft 365 audit logs.
2. Prevent automatic deletion of relevant emails.
3. Apply a legal hold if required.
4. Export relevant email and file-sharing records.
5. Calculate hashes for collected forensic evidence where appropriate.
6. Store the collected evidence securely.
7. Maintain chain-of-custody documentation.

This helps ensure that important evidence remains available for investigation.

## 6. Important Concepts to Remember for CompTIA Security+ SY0-701

| Concept           | Remember This                                                         |
| ----------------- | --------------------------------------------------------------------- |
| Preservation      | Protects digital evidence from deletion, modification, or destruction |
| Forensic Imaging  | Creates a bit-by-bit copy of storage evidence                         |
| Hash Verification | Helps verify evidence integrity                                       |
| Write Blocker     | Prevents writing to the original storage device                       |
| Secure Storage    | Protects evidence from unauthorized access                            |
| Legal Hold        | Prevents potentially relevant information from being deleted          |
| Log Preservation  | Protects important system and security logs                           |
| Chain of Custody  | Documents evidence handling and transfers                             |

### Practice Questions

**Question 1**

A company is involved in a lawsuit. The legal team instructs employees not to delete emails or documents related to the case.

What is the main purpose of this action?

A. Data Encryption  
B. Evidence Preservation  
C. Network Monitoring  
D. Vulnerability Scanning

**Answer: B. Evidence Preservation**

**Question 2**

A forensic investigator wants to prevent accidental modification of an original hard drive while creating a forensic image.

What should the investigator use?

A. Firewall  
B. Write Blocker  
C. Proxy Server  
D. Load Balancer

**Answer: B. Write Blocker**

**Question 3**

A security team exports firewall logs before they are automatically overwritten.

What is the team performing?

A. Log Preservation  
B. Data Encryption  
C. Network Segmentation  
D. Vulnerability Assessment

**Answer: A. Log Preservation**

**Question 4**

What is the main difference between evidence preservation and evidence collection?

A. Preservation protects evidence, while collection gathers it.  
B. Preservation deletes evidence, while collection encrypts it.  
C. Both mean exactly the same thing.  
D. Collection prevents unauthorized access, while preservation monitors network traffic.

**Answer: A. Preservation protects evidence, while collection gathers it.**

## 7. Easy Way to Remember

### Evidence Preservation

1. **Protect** – Prevent evidence from being changed or deleted.
2. **Copy** – Create forensic images when appropriate.
3. **Verify** – Use hashes to check evidence integrity.
4. **Secure** – Store evidence in a protected location.
5. **Document** – Maintain chain-of-custody records.
6. **Retain** – Keep relevant evidence for investigation or legal proceedings.

**The most important thing to remember for Security+:**

- **Preservation = Protect the evidence.**
- **Collection = Gather the evidence.**
- **Forensic Imaging = Create a copy of the evidence.**
- **Chain of Custody = Track who handled the evidence.**
