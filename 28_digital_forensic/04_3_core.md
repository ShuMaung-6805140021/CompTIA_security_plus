# Three Core Practices in Digital Forensics

The three core practices of digital forensics are:

1. **Chain of Custody**
2. **Evidence Preservation**
3. **Electronic Discovery (E-Discovery)**

These practices help ensure that digital evidence is properly handled, protected, and available for investigation or legal proceedings.

---

## 1. Chain of Custody

**Chain of Custody** is the documented record of who collected, accessed, transferred, stored, and handled digital evidence throughout an investigation.

### In Simple English

It is a tracking record that shows exactly who has handled the evidence from the moment it was collected until it is presented in court.

### Example

Imagine investigators collect a hard drive from a computer suspected of being hacked.

1. Investigator A collects the hard drive.
2. Investigator A records the date, time, and location.
3. Investigator A transfers the hard drive to Investigator B.
4. Investigator B signs the evidence transfer form.
5. The hard drive is stored securely.
6. The investigator documents every subsequent access.

### Important Information to Record

- Who collected the evidence?
- When was it collected?
- Where was it collected?
- Who accessed the evidence?
- When was it transferred?
- Where is the evidence stored?

### Why Is It Important?

It helps demonstrate that evidence was properly controlled and that there are no unexplained gaps in its handling history.

---

## 2. Evidence Preservation

**Evidence Preservation** is the process of protecting digital evidence from modification, deletion, damage, or contamination.

### In Simple English

It means keeping the original digital evidence safe and ensuring that its integrity is maintained throughout the investigation.

### Example

An investigator needs to investigate a suspect's hard drive.

Instead of directly analyzing the original hard drive, the investigator:

1. Uses a write blocker to prevent accidental modifications.
2. Creates a forensic image (bit-by-bit copy) of the hard drive.
3. Calculates the SHA-256 hash of the original evidence.
4. Calculates the SHA-256 hash of the forensic image.
5. Compares the hashes to verify that the image matches the original at the time of acquisition.
6. Performs the investigation using the forensic copy.

### Important Tools and Techniques

| Tool / Technique | Purpose                                                  |
| ---------------- | -------------------------------------------------------- |
| Write Blocker    | Prevents writing to the original storage device.         |
| SHA-256 Hashing  | Helps verify evidence integrity.                         |
| Forensic Imaging | Creates a bit-by-bit copy of a storage device.           |
| Secure Storage   | Protects evidence from unauthorized access.              |
| Documentation    | Records evidence collection and preservation activities. |

### Why Is It Important?

If digital evidence is modified or destroyed, investigators may lose important information or face challenges proving that the evidence is reliable.

---

## 3. Electronic Discovery (E-Discovery)

**Electronic Discovery (E-Discovery)** is the process of identifying, collecting, reviewing, and producing electronically stored information (ESI) for legal proceedings or investigations.

### In Simple English

E-Discovery means finding and gathering relevant digital information that may be needed as evidence in a legal case.

### Examples of Electronically Stored Information (ESI)

- Emails
- Documents (PDF, DOCX, TXT)
- Chat messages
- Spreadsheets
- Images and videos
- Database records
- Cloud storage files
- Social media messages

### Example

Imagine a company is involved in a legal dispute with a former employee who is suspected of stealing confidential information.

The legal team may need to:

1. Identify relevant company emails.
2. Collect documents from company computers.
3. Search Microsoft Teams conversations.
4. Retrieve relevant files from OneDrive.
5. Review the collected information.
6. Produce relevant evidence for legal proceedings.

### Common E-Discovery Process

#### 1. Identification

Identify relevant electronically stored information.

#### 2. Preservation

Protect relevant information from deletion or modification.

#### 3. Collection

Gather relevant emails, documents, messages, and other digital information.

#### 4. Processing

Organize and prepare collected data for examination.

#### 5. Review

Examine information to determine which items are relevant to the case.

#### 6. Production

Provide relevant information to the opposing party or legal authorities according to applicable rules.

### Why Is It Important?

It helps legal teams find, organize, and present relevant electronic information during lawsuits, investigations, and regulatory proceedings.

---

## 4. Comparison of the Three Core Practices

| Practice              | Main Purpose                                     | Key Focus                                         |
| --------------------- | ------------------------------------------------ | ------------------------------------------------- |
| Chain of Custody      | Track evidence handling                          | Who handled the evidence?                         |
| Evidence Preservation | Protect evidence integrity                       | Has the evidence been changed?                    |
| Electronic Discovery  | Find and produce relevant electronic information | What digital information is relevant to the case? |

---

## 5. Easy Way to Remember for Exams

### 1. Chain of Custody

**WHO handled the evidence?**

Tracks everyone who collected, accessed, and transferred evidence.

### 2. Evidence Preservation

**IS the evidence still intact?**

Protects evidence from modification, deletion, and contamination.

### 3. Electronic Discovery (E-Discovery)

**WHAT electronic information is relevant?**

Identifies, collects, reviews, and produces electronic information for legal proceedings.

---

## 6. Important Exam Points

Pay special attention to the differences between Chain of Custody and Evidence Preservation. They are related but not the same.

- **Chain of Custody** = Tracking the handling of evidence.
- **Evidence Preservation** = Protecting the integrity of evidence.
- **E-Discovery** = Finding and producing relevant electronic information.

### Key Takeaway

All three practices help ensure that digital evidence is properly managed, reliable, and available for investigations or legal proceedings.
