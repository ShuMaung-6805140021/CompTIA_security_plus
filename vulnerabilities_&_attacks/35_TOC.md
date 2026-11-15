# Time-of-Check (TOC) in Cybersecurity

## 1. Definition

**Time-of-Check (TOC):** The stage when an application checks the state, permissions, or validity of a system resource before performing an operation.

In cybersecurity, TOC is important because an attacker may change the resource after the application checks it but before the application uses it.

**Key idea:** The application checks whether a resource is safe, but the resource may change before it is used.

## 2. Understanding TOC and TOU

- **Time-of-Check (TOC):** The application checks whether a resource is safe or valid.
- **Time-of-Use (TOU):** The application performs an operation using that resource.
- **TOCTOU:** A vulnerability where a resource changes between checking and using it.

## 3. Real-World Example

Imagine a Linux application checks whether a file is safe before writing sensitive information into it.

The process:

1. Application checks whether `/tmp/file.txt` is safe.
2. The file passes the security check.
3. An attacker replaces the file with a symbolic link to another file.
4. The application writes sensitive information using the original file path.
5. The application may unintentionally modify another file.

## 4. TOC vs TOU vs TOCTOU

| Term   | Meaning                                                               |
| ------ | --------------------------------------------------------------------- |
| TOC    | Time-of-Check: Application checks a resource.                         |
| TOU    | Time-of-Use: Application uses the resource.                           |
| TOCTOU | Vulnerability where a resource changes between checking and using it. |

## 5. Possible Consequences

- Privilege Escalation: Gain higher permissions.
- Unauthorized File Access: Access restricted files.
- Data Manipulation: Modify sensitive information.
- File Overwriting: Overwrite unintended files.
- System Compromise: Affect system security and integrity.

## 6. How to Prevent TOCTOU Vulnerabilities

- Use secure file-handling techniques.
- Avoid checking a file by path and opening it separately.
- Use file descriptors to operate on the same opened resource.
- Apply proper file permissions.
- Use atomic operations where appropriate.
- Synchronize access to shared resources.

## 7. Important Terms

| Term             | Meaning                                                             |
| ---------------- | ------------------------------------------------------------------- |
| TOC              | Time-of-Check                                                       |
| TOU              | Time-of-Use                                                         |
| TOCTOU           | Time-of-Check to Time-of-Use                                        |
| Race Condition   | A vulnerability caused by unexpected timing or execution order.     |
| Symbolic Link    | A file-system reference that points to another file or directory.   |
| File Descriptor  | A reference used by a process to access an opened file or resource. |
| Atomic Operation | An operation that executes as an indivisible unit.                  |

## 8. Key Takeaways

- TOC is the stage when an application checks a resource.
- TOU is the stage when an application uses that resource.
- TOCTOU is a type of race condition.
- An attacker may change a resource between the checking and using stages.
- TOCTOU vulnerabilities can lead to privilege escalation and unauthorized file access.

**Remember:**

- TOC = Time-of-Check (checking a resource).
- TOU = Time-of-Use (using a resource).
- TOCTOU = Resource changes between checking and using.
