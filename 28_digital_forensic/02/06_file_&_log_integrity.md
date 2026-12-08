# File and Log Integrity

**File and Log Integrity** refers to ensuring that files and log records have not been altered, corrupted, or tampered with, either intentionally or accidentally.

In cybersecurity, maintaining file and log integrity is important because security analysts and digital forensic investigators need to trust the evidence they collect.

## 1. Why Is File and Log Integrity Important?

**Examples:**

- **Evidence Protection:** Ensure that digital evidence has not been modified.
- **Incident Investigation:** Maintain trustworthy logs during security investigations.
- **Tampering Detection:** Identify unauthorized changes to files or logs.
- **Compliance:** Help organizations meet security and auditing requirements.
- **Forensic Reliability:** Ensure that evidence can be trusted and presented during investigations.

## 2. How Can We Verify File and Log Integrity?

One common method is using **cryptographic hash functions**.

A hash function generates a unique-looking fixed-length value based on the contents of a file.

**Common hashing algorithms:**

| Algorithm | Hash Length |
| --------- | ----------- |
| MD5       | 128 bits    |
| SHA-1     | 160 bits    |
| SHA-256   | 256 bits    |
| SHA-512   | 512 bits    |

**Example using SHA-256:**

```bash
sha256sum evidence.txt
```

**Example output:**

```plaintext
a3f5c8d9e2b1f4a6... evidence.txt
```

If even a small part of the file changes, its SHA-256 hash will produce a different value.

## 3. Practical Cybersecurity Example

Imagine a SOC analyst collects a log file during a security incident.

The analyst wants to ensure that the evidence is not modified.

1. **Before transferring:** Calculate the SHA-256 hash of the original log file.
2. **Transfer:** Copy the log file to a secure forensic storage location.
3. **After transferring:** Calculate the SHA-256 hash again.
4. **Compare hashes:** Check whether both hash values match.

- **Matching hashes:** The file contents are unchanged.
- **Different hashes:** The file contents have changed or become corrupted.

## 4. Useful Commands

**Linux / macOS:**

```bash
sha256sum evidence.log
```

On macOS, you can also use:

```bash
shasum -a 256 evidence.log
```

**Windows PowerShell:**

```powershell
Get-FileHash evidence.log -Algorithm SHA256
```

## Remember

- **File Integrity:** Ensures files have not been modified unexpectedly.
- **Log Integrity:** Ensures log records have not been altered or deleted without authorization.
- **Hash Function:** Generates a fixed-length value based on file contents.
- **SHA-256:** A widely used cryptographic hashing algorithm.
- **Hash Comparison:** Helps detect changes to digital evidence.

**SOC Analyst Tip:** Always calculate and record the hash of digital evidence when collecting it. A matching hash helps demonstrate that the file contents have remained unchanged, but it does not independently prove who created the file or whether it was trustworthy before collection.
