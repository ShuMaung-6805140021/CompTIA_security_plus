# ASLR (Address Space Layout Randomization)

## 1. Definition

ASLR (Address Space Layout Randomization) is a security mechanism used by operating systems to randomly arrange memory addresses of important program components every time a program runs.

**Main purpose:** To make memory addresses unpredictable and make buffer overflow attacks and other memory corruption exploits more difficult.

## 2. Why Do We Need ASLR?

Without ASLR, memory addresses may remain predictable across program executions. Attackers can use known memory addresses to redirect program execution during an exploitation attempt.

ASLR makes these addresses change between executions, making exploitation more difficult.

## 3. How Does ASLR Work?

ASLR randomizes the memory locations of different program components when an application starts.

It can randomize:

- Stack: Stores local variables and function call information.
- Heap: Stores dynamically allocated memory.
- Shared Libraries: Stores loaded libraries such as libc.
- Memory-mapped regions: Stores mapped files and other memory objects.
- Executable Code: Can be randomized when the program supports PIE.

Example:

- Program Run 1: Stack address = 0x7FFFFFFFE000
- Program Run 2: Stack address = 0x7FFF8000

The addresses are different because of ASLR.

## 4. How Does ASLR Protect Against Buffer Overflow?

Without ASLR:

1. An attacker discovers a useful memory address.
2. The attacker overwrites the return address.
3. The program may jump to the attacker's intended location.

With ASLR:

1. An attacker discovers a useful memory address.
2. The application restarts with different randomized memory locations.
3. The previously discovered address may no longer be valid.
4. The exploit becomes less reliable.

ASLR does not eliminate buffer overflow vulnerabilities. It makes successful exploitation more difficult.

## 5. Linux ASLR Configuration

Check whether ASLR is enabled:

```bash
cat /proc/sys/kernel/randomize_va_space
```

Possible values:

| Value | Meaning                  |
| ----- | ------------------------ |
| 0     | ASLR disabled            |
| 1     | Partial randomization    |
| 2     | Full standard Linux ASLR |

Enable ASLR:

```bash
sudo sysctl -w kernel.randomize_va_space=2
```

Disable ASLR (for isolated security testing only):

```bash
sudo sysctl -w kernel.randomize_va_space=0
```

Restore ASLR:

```bash
sudo sysctl -w kernel.randomize_va_space=2
```

## 6. ASLR vs DEP vs Stack Canary

| Security Mechanism | Main Purpose                                                      |
| ------------------ | ----------------------------------------------------------------- |
| ASLR               | Randomizes memory addresses.                                      |
| DEP                | Prevents execution of code in non-executable memory regions.      |
| NX                 | Marks memory regions as non-executable.                           |
| Stack Canary       | Detects certain stack buffer overflows before a function returns. |
| PIE                | Allows executable code to be loaded at randomized addresses.      |

## 7. How Attackers Bypass ASLR

ASLR is not perfect. Attackers may use several techniques:

- Information Leak: Obtains memory addresses from a vulnerable application.
- Memory Disclosure: Reads memory that should not be accessible.
- Brute Force: Attempts to guess randomized memory addresses.
- Return-Oriented Programming (ROP): Reuses existing executable code snippets called gadgets.

### What is ROP?

ROP (Return-Oriented Programming) is an exploitation technique that reuses small sequences of existing machine instructions called gadgets.

Instead of injecting completely new executable code, attackers chain existing instructions together to perform unintended operations.

ROP can help bypass DEP/NX, while ASLR makes locating the required gadgets more difficult.

## 8. Important Terms to Remember

| Term              | Meaning                                 |
| ----------------- | --------------------------------------- |
| ASLR              | Address Space Layout Randomization      |
| PIE               | Position Independent Executable         |
| DEP               | Data Execution Prevention               |
| NX                | Non-Executable Memory                   |
| ROP               | Return-Oriented Programming             |
| Information Leak  | Reveals sensitive memory information    |
| Stack Canary      | Detects certain stack memory corruption |
| Memory Disclosure | Allows unauthorized reading of memory   |

## 9. Key Takeaways

- ASLR is a memory protection mechanism.
- It randomizes memory addresses every time a program runs.
- It makes buffer overflow exploitation more difficult.
- It does not completely prevent buffer overflow attacks.
- Attackers may use information leaks and ROP techniques to overcome some memory protections.
- ASLR works together with DEP/NX, Stack Canary, and PIE to improve application security.

**Remember:**

- ASLR = Makes memory addresses unpredictable.
- DEP/NX = Prevents execution from non-executable memory.
- Stack Canary = Detects certain stack corruption.
- PIE = Allows executable code to be loaded at randomized addresses.
