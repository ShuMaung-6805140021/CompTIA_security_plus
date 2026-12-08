# **Digital Evidence Is Fragile**

This slide explains why **digital evidence must be handled very carefully during a digital forensic investigation.**

Digital evidence is fragile because even a small mistake can modify, damage, or reduce the reliability of evidence.

In simple English:

Digital evidence can easily be changed or contaminated. One careless action by an investigator might affect the integrity of evidence and make it difficult to use in a legal investigation.

## **1. Three Things That Can Damage Digital Evidence**

### **1. One Careless Command**

A single command or action can unintentionally modify digital evidence.

**Examples:**

- Running a command that changes file permissions.
- Deleting a file accidentally.
- Opening a file in an application that modifies it.
- Running a cleanup command that removes temporary files.

**Example:**

An investigator accidentally runs:

```
rm important_evidence.txt
```

This command deletes the evidence file.

**Why is this dangerous?**

The investigator may destroy important evidence that could have been used in an investigation.

### **2. One Stray Write to Disk**

A write operation means saving or modifying data on a storage device (HDD or SSD).

Even an unintended write to the original evidence disk can change its contents.

**Examples:**

- Creating a new file on the original hard drive.
- Modifying file metadata.
- Installing software on the original evidence computer.
- Booting an operating system that automatically writes logs or updates system files.

**Example:**

An investigator connects a suspect's hard drive to a computer and accidentally copies a file onto it.

This modifies the original evidence.

**Why is this dangerous?**

- Original evidence may be changed.
- File timestamps or metadata may be affected.
- The integrity of the evidence may become questionable.

**How to prevent this?**

Use a **Write Blocker**.

A write blocker prevents write operations from being performed on the original storage device while allowing investigators to read its contents.

### **3. One Missing Signature**

A missing signature can create problems with the **Chain of Custody**.

Chain of Custody is the documentation that records who collected, accessed, transferred, and handled digital evidence throughout an investigation.

**Example:**

Imagine this situation:

1. Investigator A collects a hard drive.
2. Investigator A transfers it to Investigator B.
3. Investigator B receives the hard drive but forgets to sign the evidence transfer form.
4. Later, someone questions who had access to the evidence during that period.

**Why is this dangerous?**

There is a gap in the documentation.

Investigators may have difficulty demonstrating:

- Who handled the evidence.
- When the evidence was transferred.
- Whether the evidence remained secure.
- Whether unauthorized people accessed it.

**Important:** A missing signature does not automatically mean evidence is invalid, but it can weaken the credibility and admissibility of the evidence.

## **2. Why Is This Important?**

The slide states:

> One careless command, one stray write to disk, or one missing signature can be enough for a defense attorney or regulator to throw out the entire case.

This means that mistakes in evidence handling can seriously undermine an investigation.

For example:

Imagine a company investigates an employee suspected of stealing confidential information.

The investigator:

- Accidentally modifies the original hard drive.
- Does not calculate or record the original SHA-256 hash.
- Fails to document who handled the evidence.

The defense attorney may challenge the integrity and reliability of the evidence.

As a result, the evidence may be considered unreliable or potentially inadmissible, depending on the circumstances and applicable legal rules.

## **3. How to Protect Digital Evidence**

| Protection Method      | Purpose                                              |
| ---------------------- | ---------------------------------------------------- |
| Write Blocker          | Prevents modifications to original storage devices.  |
| Hashing (SHA-256)      | Helps verify evidence integrity.                     |
| Forensic Imaging       | Creates a bit-by-bit copy of a storage device.       |
| Chain of Custody       | Records everyone who handles the evidence.           |
| Evidence Documentation | Records how, when, and where evidence was collected. |
| Secure Storage         | Prevents unauthorized access or modification.        |

## **4. Important Exam Points**

Remember these concepts:

| Term                   | Meaning                                                      |
| ---------------------- | ------------------------------------------------------------ |
| Evidence Integrity     | Ensuring evidence remains unchanged and trustworthy.         |
| Write Operation        | An operation that modifies or adds data to storage.          |
| Write Blocker          | A tool that prevents writing to the original storage device. |
| Chain of Custody       | Documentation of evidence handling and transfers.            |
| SHA-256                | A hashing algorithm used to verify evidence integrity.       |
| Evidence Contamination | Unintentionally modifying or compromising evidence.          |

## **5. Remember This for Your Exam**

**Digital Evidence Is Fragile**

Three major risks:

1. **Careless Command** → May delete or modify evidence.
2. **Stray Write to Disk** → May change original evidence.
3. **Missing Signature** → May create a gap in the Chain of Custody.

**Golden Rule:**

Preserve the original evidence, verify its integrity, document every action, and perform investigations using forensic copies whenever possible.

**My recommendation:** Pay special attention to Write Blockers, SHA-256 hashing, Forensic Imaging, and Chain of Custody. These are fundamental concepts in digital forensics and are important for cybersecurity and incident investigation.
