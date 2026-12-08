# Evidence Preservation

**Evidence Preservation** means protecting the original state of digital evidence so that nothing about it changes between collection and analysis.

### In Simple English

It means keeping digital evidence unchanged and protecting it from accidental modification, deletion, or contamination during an investigation.

---

## 1. Write Blockers

A **Write Blocker** is a hardware or software tool that prevents data from being written to an original storage device while allowing investigators to read its contents.

### Purpose

- Prevent accidental modification of the original hard drive.
- Protect original evidence.
- Allow investigators to create forensic images safely.

### Example

An investigator wants to examine a suspect's HDD.

1. Connect the HDD through a write blocker.
2. Create a forensic image of the HDD.
3. Calculate the SHA-256 hash.
4. Analyze the forensic copy instead of the original HDD.

### Remember

**Write Blocker = Protect original storage evidence from write operations.**

---

## 2. Volatility

**Volatility** is an open-source memory forensics framework used to analyze RAM (Random Access Memory) images.

### Purpose

- Analyze running processes.
- Identify suspicious or malicious processes.
- Examine network connections.
- Investigate malware running in memory.
- Extract useful information from memory images.

### Example

An investigator suspects that malware is running on a compromised Windows computer.

1. Capture the computer's RAM.
2. Save the memory dump as a forensic evidence file.
3. Calculate its SHA-256 hash.
4. Analyze the memory dump using Volatility.
5. Identify suspicious processes and network connections.

### Example Command (Volatility 3)

```bash
vol -f memory.dmp windows.pslist
```

**Explanation:**

- `vol` = Launches Volatility 3.
- `-f` = Specifies the input file.
- `memory.dmp` = The RAM memory dump being analyzed.
- `windows.pslist` = Lists processes found in the Windows memory image.

### Remember

**Volatility = Analyze RAM evidence to investigate suspicious activities.**

---

## 3. Write Blocker vs Volatility

| Feature       | Write Blocker                  | Volatility                |
| ------------- | ------------------------------ | ------------------------- |
| Main Purpose  | Protect original storage       | Analyze memory            |
| Evidence Type | HDD/SSD                        | RAM image                 |
| Main Function | Prevent write operations       | Examine memory contents   |
| Used For      | Evidence preservation          | Memory forensics          |
| Example       | Prevent modifying original HDD | Find suspicious processes |

---

## 4. Important Exam Points

- **Write Blocker:** Prevents modifications to original storage evidence.
- **Volatility:** Analyzes memory images (RAM).
- **Forensic Imaging:** Creates a bit-by-bit copy of a storage device.
- **SHA-256:** Helps verify evidence integrity.

### Easy Way to Remember

- Write Blocker = Protect the original HDD/SSD.
- Volatility = Investigate RAM.
- SHA-256 = Verify evidence integrity.
- Forensic Image = Copy the original evidence.

### Important Distinction

**Volatility is an analysis tool, not a write blocker.**

Evidence preservation happens before and during analysis; Volatility helps investigators examine the preserved memory evidence.
