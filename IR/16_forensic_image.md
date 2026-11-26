# Forensic Imaging (Digital Forensics)

**Forensic Imaging** is the process of creating an exact, bit-by-bit copy of a digital storage device, such as a hard drive, SSD, USB drive, or memory card, for investigation purposes.

The main purpose is to preserve the original evidence while allowing investigators to examine a copy instead of working directly on the original device.

## 1. Why Is Forensic Imaging Important?

Imagine that a company suspects an employee's computer was compromised by malware.

Investigators need to examine the computer to find:

- Malware files
- Deleted files
- Suspicious programs
- Browser history
- Login records
- Evidence of unauthorized access

However, investigating the original hard drive directly could accidentally modify or destroy evidence.

Forensic imaging solves this problem by creating an exact copy of the original storage device.

**Key idea:** Investigators examine the copy, while the original evidence remains preserved.

## 2. How Does Forensic Imaging Work?

The typical process involves these steps:

1. **Identify the storage device**

   Investigators identify the device containing potential evidence, such as a hard drive or USB drive.

2. **Connect a write blocker**

   A write blocker prevents the forensic workstation from writing or modifying data on the original device.

3. **Create a forensic image**

   Specialized forensic software creates a bit-by-bit copy of the original storage device.

4. **Calculate a hash value**

   Investigators calculate a cryptographic hash, such as SHA-256, for the original device and the forensic image.

5. **Verify the image**

   They compare the hash values to confirm that the image matches the original evidence.

6. **Analyze the forensic image**

   Investigators examine the copied image to identify suspicious files, deleted data, malware, and other evidence.

## 3. What Is a Bit-by-Bit Copy?

A normal file copy and a forensic image are different.

| Normal File Copy                              | Forensic Image                                           |
| --------------------------------------------- | -------------------------------------------------------- |
| Copies selected files                         | Copies data at the storage-device level                  |
| Usually copies accessible files               | Can preserve deleted-data remnants and unallocated space |
| Does not necessarily preserve all metadata    | Aims to preserve the original data and relevant metadata |
| Not necessarily suitable as forensic evidence | Designed for forensic investigation                      |

**Example:**

Imagine a 500 GB hard drive contains:

- 300 GB of existing files
- 50 GB of deleted-data remnants
- 150 GB of unallocated space

A normal file copy might only copy the existing accessible files.

A forensic image aims to capture the entire accessible device at the bit level, including areas that may contain remnants of deleted data.

_Note: The exact result depends on the imaging method and the storage device. SSD TRIM, encryption, and inaccessible sectors can affect what can be recovered._

## 4. What Is a Write Blocker?

A **Write Blocker** is a hardware or software tool that prevents data from being written to the original storage device during forensic acquisition.

Its purpose is to protect the integrity of evidence.

For example:

- Without a write blocker: An investigator might accidentally modify files on the original hard drive.
- With a write blocker: The investigator can read data without writing changes to the original device.

**Security+ exam tip:** If a question asks how to prevent modification of original digital evidence during acquisition, think of a write blocker.

## 5. What Is Hash Verification?

A hash is a fixed-length value generated from data using a cryptographic hash algorithm.

Common algorithms include:

- SHA-256
- SHA-1
- MD5 (older and no longer recommended for strong integrity protection)

Investigators use hashes to verify that the forensic image matches the original data.

**Example:**

Suppose the investigator calculates these SHA-256 hashes:

| Evidence            | SHA-256 Hash |
| ------------------- | ------------ |
| Original hard drive | `ABC123XYZ`  |
| Forensic image      | `ABC123XYZ`  |

**Matching hashes:** This indicates that the compared data is identical with an extremely high level of confidence.

But if the hashes are different, investigators must investigate why. The image may be incomplete, the source may have changed, or the acquisition process may have encountered errors.

## 6. Common Forensic Imaging Tools

| Tool       | Purpose                                         |
| ---------- | ----------------------------------------------- |
| FTK Imager | Creates forensic images and previews evidence   |
| EnCase     | Digital forensic acquisition and investigation  |
| Guymager   | Creates forensic disk images, commonly on Linux |
| `dd`       | Linux command-line utility for copying raw data |
| `dc3dd`    | Forensic-oriented data acquisition tool         |

For beginners, **FTK Imager** is a useful tool to learn because it provides a graphical interface for creating and verifying forensic images.

## 7. Common Forensic Image Formats

| Format   | Description                                                      |
| -------- | ---------------------------------------------------------------- |
| RAW / DD | Raw bit-by-bit image of a storage device                         |
| E01      | EnCase Evidence File format; supports metadata and compression   |
| AFF      | Advanced Forensic Format; designed for storing forensic evidence |

These formats are used to store acquired forensic evidence.

## 8. Real-World Example

Imagine a company discovers that an employee may have stolen confidential information.

The incident response team suspects that the employee copied sensitive files to a USB drive.

The forensic investigator might:

1. Seize and document the employee's computer.
2. Connect its hard drive through a write blocker.
3. Create a forensic image using FTK Imager.
4. Calculate and verify SHA-256 hashes.
5. Preserve the original hard drive securely.
6. Analyze the forensic image for USB activity, file access history, and deleted files.
7. Document findings and maintain the chain of custody.

This allows investigators to examine evidence without unnecessarily modifying the original device.

## 9. Important Concepts to Remember for CompTIA Security+ SY0-701

| Concept           | Meaning                                                |
| ----------------- | ------------------------------------------------------ |
| Forensic Imaging  | Creating an exact bit-by-bit copy of a storage device  |
| Write Blocker     | Prevents modifications to original evidence            |
| Hashing           | Generates a value used to verify data integrity        |
| Hash Verification | Checks whether the forensic image matches the original |
| RAW / DD          | Raw forensic image format                              |
| E01               | Common forensic image format                           |
| Chain of Custody  | Documents who handled evidence and when                |

### Practice Questions

**Question 1**

A forensic investigator needs to examine a suspect's hard drive without modifying the original evidence. What should the investigator use?

A. Firewall  
B. Write blocker  
C. Load balancer  
D. Proxy server

**Answer: B. Write blocker**

**Question 2**

After creating a forensic image, an investigator calculates SHA-256 hashes for both the original drive and the image. Why?

A. To encrypt the image  
B. To recover deleted files  
C. To verify data integrity  
D. To remove malware

**Answer: C. To verify data integrity**

**Question 3**

What is the main advantage of forensic imaging over normal file copying?

A. It automatically removes malware.  
B. It can preserve deleted-data remnants and unallocated space.  
C. It makes the original hard drive faster.  
D. It encrypts all files.

**Answer: B. It can preserve deleted-data remnants and unallocated space.**

### Remember This Simple Sequence

1. Identify original evidence
2. Use a write blocker
3. Create a forensic image
4. Calculate and compare hashes
5. Preserve the original evidence
6. Analyze the forensic copy

**The most important thing to remember:** Forensic imaging allows investigators to examine a copy of digital evidence while preserving the original evidence.
