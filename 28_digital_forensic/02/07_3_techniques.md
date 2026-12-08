# Three File Integrity Techniques

There are three common techniques used in cybersecurity to protect and verify the integrity of files and digital evidence:

1. **Cryptographic Hashes**
2. **Digital Signatures**
3. **File Integrity Monitoring (FIM)**

## 1. Cryptographic Hashes

**Cryptographic Hashes** are mathematical functions that generate a fixed-length hash value based on the contents of a file.

They are used to detect whether a file has been modified.

**How it works:**

1. Calculate the hash of the original file.
2. Save the hash value.
3. Calculate the hash again when you want to verify the file.
4. Compare both hash values.

**Example:**

```bash
sha256sum evidence.txt
```

**Example output:**

```plaintext
a3f5c8d9e2b1f4a6... evidence.txt
```

- **Matching hashes:** The file contents have not changed since the original hash was calculated.
- **Different hashes:** The file contents have changed.

**Common algorithms:**

- MD5
- SHA-1
- SHA-256
- SHA-512

**Purpose:** Detect unauthorized modifications to files.

## 2. Digital Signatures

**Digital Signatures** use public-key cryptography to verify the authenticity and integrity of digital files or messages.

They help prove that a file or message was signed using a particular private key and that its signed contents have not changed.

**How it works:**

1. The sender creates a digital signature using their private key.
2. The sender sends the file and its digital signature to the receiver.
3. The receiver uses the sender's public key to verify the signature.
4. If verification succeeds, the signature is valid for the received content.

**Example:**

Imagine a software company releases a software update.

- The company digitally signs the software using its private key.
- A user downloads the software.
- The user verifies the digital signature using the company's public key.
- If verification succeeds, the signature confirms the file's integrity and its association with the signing key.

**Purpose:**

- Verify authenticity.
- Detect file modifications.
- Establish trust in the software publisher.

## 3. File Integrity Monitoring (FIM)

**File Integrity Monitoring (FIM)** is a security technique that continuously or periodically monitors files and directories to detect unauthorized changes.

It helps security teams identify suspicious modifications to important system files.

**What Does FIM Monitor?**

- File creation.
- File modification.
- File deletion.
- File permission changes.
- File ownership changes.
- Changes to critical system configurations.

**Example:**

Imagine an attacker modifies an important Windows system configuration file.

A FIM solution detects the change and generates a security alert.

```plaintext
File:       C:\Windows\System32\config\hosts
Event:      File Modified
Timestamp:  10:30:00
Alert:      Unauthorized File Modification
Severity:   High
```

**Purpose:**

- Detect unauthorized file modifications.
- Monitor critical system files.
- Identify suspicious activities.
- Support security investigations.

## 4. Comparison of Three Integrity Techniques

| Technique                       | Main Purpose                       | How It Works                                                    |
| ------------------------------- | ---------------------------------- | --------------------------------------------------------------- |
| _Cryptographic_ Hashes          | Detect file modifications.         | Calculate and compare hash values.                              |
| Digital Signatures              | Verify authenticity and integrity. | Use private and public key cryptography.                        |
| File Integrity Monitoring (FIM) | Monitor changes to files.          | Continuously or periodically monitor files and generate alerts. |

## 5. Practical SOC Example

Imagine a SOC analyst discovers suspicious changes to a company's server.

The analyst uses all three techniques:

1. **Cryptographic Hashes:** Compare the current file hash with a previously recorded trusted hash.
2. **Digital Signatures:** Verify whether an executable file has a valid signature from its expected publisher.
3. **File Integrity Monitoring:** Review alerts showing when important files were created, modified, or deleted.

By combining these techniques, the SOC team can detect suspicious file modifications and investigate potential attacks.

## Remember

- **Cryptographic Hashes:** Help detect whether file contents have changed.
- **Digital Signatures:** Help verify authenticity and integrity.
- **File Integrity Monitoring (FIM):** Detects changes to important files and generates alerts.

**SOC Analyst Tip:** These three techniques complement each other. Hashes verify file contents, digital signatures verify signed content and signer identity, and FIM monitors file changes over time.
