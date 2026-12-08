# Volatility Hierarchy in Digital Forensics

The **Volatility Hierarchy** is the order in which digital evidence should be collected, based on how quickly it can disappear or change.

### In Simple English

It means investigators should collect the most temporary and easily lost evidence first, before collecting evidence that remains available for a long time.

**Golden Rule:** The more volatile the evidence, the earlier it should be collected.

---

## 1. CPU Registers and Cache

CPU registers and cache are extremely temporary storage locations inside or close to the CPU.

### Examples

- CPU registers
- CPU cache (L1, L2, L3)
- Currently processed instructions
- Temporary CPU data

### Why Is It Volatile?

This information changes extremely quickly as the CPU executes instructions and is generally lost when power is removed.

**Remember:** CPU Registers and Cache = Extremely temporary data.

---

## 2. System Memory (RAM)

RAM stores information currently being used by the operating system and running applications.

### Examples

- Running processes
- Active sessions
- Open applications
- Active network connections
- Encryption keys that may be present in memory
- Malware running in memory

### Why Is It Volatile?

RAM is volatile memory. Most of its contents disappear when the computer loses power.

**Useful Tool:** Volatility

### Example

An investigator captures RAM from a compromised Windows computer to identify malware running in memory.

**Remember:** RAM = Current system activity.

---

## 3. Network State and Routing Table

Network state contains information about the computer's current network communication and configuration.

### Examples

- Active network connections
- Routing tables
- ARP cache
- Network interface information
- Active communication sessions

### Useful Commands (Windows)

**1. netstat -ano**

```cmd
netstat -ano
```

Displays active network connections and listening ports.

**2. route print**

```cmd
route print
```

Displays the IP routing table.

**3. arp -a**

```cmd
arp -a
```

Displays the ARP cache.

### Why Is It Volatile?

Network connections can disappear when a system shuts down, a session ends, or network configurations change.

**Remember:** Network State = Current network activity and connections.

---

## 4. Temporary Files and Swap Space

Temporary files and swap space contain data that the operating system uses temporarily.

### Examples

- Temporary files
- Windows Temp directory
- Linux `/tmp` directory
- Pagefile (`pagefile.sys`)
- Swap space

### Why Is It Volatile?

Temporary files may be deleted automatically, while swap space can be overwritten as the operating system manages memory.

**Remember:** Temporary Files and Swap Space = Temporary operating system data.

---

## 5. Non-Volatile Storage

Non-volatile storage retains information even when the computer is powered off.

### Examples

- HDD (Hard Disk Drive)
- SSD (Solid State Drive)
- USB flash drives
- Memory cards

### Examples of Stored Evidence

- Documents
- Pictures and videos
- Installed applications
- Browser history
- Deleted file remnants

### Why Is It Less Volatile?

Data generally remains stored after the computer is shut down.

**Useful Tool:** Autopsy

**Remember:** Non-Volatile Storage = Long-term stored data.

---

## 6. Remotely Logged Data

Remotely logged data is information collected and stored on external systems rather than only on the investigated computer.

### Examples

- Remote Syslog servers
- SIEM logs (Splunk, QRadar)
- Firewall logs
- Centralized Windows Event Logs
- Cloud audit logs

### Why Is It Less Volatile?

The information may remain available even if the investigated computer shuts down, provided the remote logging system retains it.

### Example

An attacker deletes local Windows Event Logs, but the company's SIEM still has copies of previously forwarded security events.

**Remember:** Remotely Logged Data = Evidence stored on another system.

---

## 7. Archival Media

Archival media refers to storage used to preserve information for long periods.

### Examples

- Backup tapes
- Archived hard drives
- Optical discs (CD/DVD/Blu-ray)
- Long-term backup storage

### Why Is It the Least Volatile?

Archival data is generally stored for long-term retention and is not frequently modified.

**Remember:** Archival Media = Long-term preserved evidence.

---

## 8. Volatility Hierarchy Summary

### Most Volatile → Least Volatile

Collect evidence in this order, following the hierarchy in your notes.

| Order | Evidence Type                 | Description                       |
| ----- | ----------------------------- | --------------------------------- |
| 1     | CPU Registers and Cache       | Extremely temporary CPU data      |
| 2     | System Memory (RAM)           | Running processes and active data |
| 3     | Network State & Routing Table | Connections, ARP cache, routes    |
| 4     | Temporary Files & Swap Space  | Temporary OS data                 |
| 5     | Non-Volatile Storage          | HDD, SSD, USB drives              |
| 6     | Remotely Logged Data          | SIEM and remote logs              |
| 7     | Archival Media                | Long-term backups and archives    |

**Most volatile:** CPU Registers and Cache

**Least volatile:** Archival Media

---

## 9. Important Exam Points

| Evidence Type            | Key Thing to Remember          |
| ------------------------ | ------------------------------ |
| CPU Registers and Cache  | CPU's temporary data           |
| RAM                      | Running processes and memory   |
| Network State            | Active connections and routing |
| Temporary Files and Swap | Temporary OS data              |
| Non-Volatile Storage     | HDD and SSD                    |
| Remotely Logged Data     | SIEM and remote logs           |
| Archival Media           | Long-term backups              |

### Easy Way to Remember

1. CPU Registers and Cache = CPU activity.
2. RAM = Running programs.
3. Network State = Network connections.
4. Temporary Files = Temporary data.
5. Non-Volatile Storage = HDD/SSD.
6. Remotely Logged Data = Remote logs.
7. Archival Media = Long-term backups.

---

## 10. Exam Tip

**Question: Why must investigators collect RAM before examining the hard drive?**

**Answer:**

Because RAM is more volatile. Its contents can disappear when power is lost, while hard drive data generally remains available after shutdown.

### Important Distinction

**Volatility Hierarchy** is the order of evidence collection based on how quickly data can disappear.

**Volatility (the software tool)** is a framework used to analyze memory dumps.

They are not the same thing.
