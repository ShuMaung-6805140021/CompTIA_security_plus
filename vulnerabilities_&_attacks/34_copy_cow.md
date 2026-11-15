# Dirty COW (CVE-2016-5195) in Cybersecurity

## 1. Definition

**Dirty COW:** A Linux kernel race condition vulnerability discovered in 2016 that exploits a flaw in the Copy-On-Write (COW) memory-management mechanism.

It can allow a local attacker to modify memory backed by read-only files, potentially leading to privilege escalation and root access.

**CVE:** CVE-2016-5195

## 2. What is Copy-On-Write (COW)?

Copy-On-Write (COW) is a memory-management technique that allows multiple processes to share the same memory pages until one process attempts to modify them.

When a process tries to modify a shared memory page, the operating system should create a separate copy for that process.

This prevents one process from directly modifying another process's protected memory.

## 3. How Does Dirty COW Work?

Dirty COW exploits a race condition in the Linux kernel's Copy-On-Write mechanism.

The vulnerability involves two competing operations:

- `madvise()` attempts to discard or invalidate a memory page.
- `/proc/self/mem` is used to write to the process's memory.

By repeatedly racing these operations, an attacker could trigger incorrect Copy-On-Write behavior.

This may allow modification of data backed by a read-only file mapping.

## 4. Dirty COW Attack Process

1. Find a vulnerable Linux kernel.
2. Access a read-only memory mapping.
3. Trigger competing memory operations.
4. Exploit the race condition in the Copy-On-Write mechanism.
5. Modify protected data.
6. Potentially achieve privilege escalation.

## 5. Why Is Dirty COW Dangerous?

Dirty COW is dangerous because it can allow a normal local user to modify protected files under vulnerable kernel conditions.

Possible consequences:

- Privilege Escalation: Gain higher permissions than originally authorized.
- Unauthorized File Modification: Modify files that should be protected.
- Modification of Privileged Executables: Change programs that run with elevated permissions.
- Root Access: Potentially obtain Linux superuser privileges.
- System Compromise: Affect the security and integrity of the operating system.

## 6. Dirty COW and Race Conditions

| Concept              | Explanation                                                   |
| -------------------- | ------------------------------------------------------------- |
| Race Condition       | Two operations compete based on timing.                       |
| Copy-On-Write        | Creates a separate memory copy when modification is required. |
| Memory Mapping       | Maps files or other objects into a process's memory.          |
| Read-only Mapping    | Prevents normal writes through that memory mapping.           |
| Dirty COW            | Exploits a race condition in Linux kernel COW handling.       |
| Privilege Escalation | Obtaining higher permissions than originally authorized.      |

## 7. How to Check and Prevent Dirty COW

Check your Linux kernel version:

```bash
uname -r
```

Check your Linux distribution:

```bash
cat /etc/os-release
```

Update Kali Linux:

```bash
sudo apt update
sudo apt full-upgrade
```

Reboot after installing a kernel update:

```bash
sudo reboot
```

**Important:** Kernel version numbers alone are not always sufficient to determine vulnerability status because Linux distributions may backport security patches. Check your distribution's security advisories.

## 8. Important Terms

| Term                 | Meaning                                                         |
| -------------------- | --------------------------------------------------------------- |
| Dirty COW            | Linux kernel race condition vulnerability.                      |
| CVE-2016-5195        | Official identifier for Dirty COW.                              |
| COW                  | Copy-On-Write memory-management technique.                      |
| Race Condition       | A vulnerability caused by unexpected timing or execution order. |
| Memory Mapping       | Mapping a file or object into process memory.                   |
| madvise()            | Linux system call that provides advice about memory usage.      |
| /proc/self/mem       | Interface for accessing the calling process's memory.           |
| Privilege Escalation | Gaining higher permissions than originally authorized.          |
| Root                 | The superuser account in Linux.                                 |

## 9. Key Takeaways

- Dirty COW is a Linux kernel vulnerability.
- It was discovered in 2016.
- Its CVE identifier is CVE-2016-5195.
- It exploits a race condition in the Copy-On-Write mechanism.
- It can allow modification of data backed by read-only files.
- It may lead to privilege escalation and root access.
- Updating the Linux kernel with the appropriate security patches prevents exploitation.

**Remember:**

- Dirty COW = Linux kernel race condition vulnerability.
- COW = Copy-On-Write.
- CVE-2016-5195 = Dirty COW identifier.
- Race Condition = Timing-related vulnerability.
- Privilege Escalation = Gaining higher permissions.
- Root = Linux superuser.

Reference: https://nvd.nist.gov/vuln/detail/CVE-2016-5195
