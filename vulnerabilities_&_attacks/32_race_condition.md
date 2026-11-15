# Race Condition in Cybersecurity

## 1. Definition

**Race Condition:** A software vulnerability where the outcome depends on the timing or order of events not matching the developer's intended order.

It commonly occurs when multiple processes or threads access or modify shared resources simultaneously without proper synchronization.

**Key idea:** The program does not properly control the order in which operations happen, resulting in unexpected behavior.

## 2. How Does a Race Condition Happen?

A race condition happens when multiple processes or threads compete to access or modify the same resource at nearly the same time.

Example: Banking Application

Imagine you have $1,000 in your bank account and submit two withdrawal requests simultaneously:

- Request A: Withdraw $800.
- Request B: Withdraw $800.

Normally, the bank should reject one request because you only have $1,000.

However, a race condition can occur:

1. Request A checks the account balance: $1,000.
2. Request B checks the account balance: $1,000.
3. Request A approves the withdrawal.
4. Request B also approves the withdrawal.
5. Both requests deduct $800.

Result: The account balance becomes -$600.

This happens because both requests checked the original balance before either request updated it.

## 3. Types of Race Conditions

| Type             | Explanation                                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------------------------- |
| TOCTOU           | A resource changes between checking it and using it.                                                           |
| Data Race        | Multiple threads access shared data concurrently without proper synchronization, including at least one write. |
| File System Race | An attacker exploits timing between file operations.                                                           |
| Database Race    | Multiple transactions modify shared database records in an unsafe way.                                         |

## 4. TOCTOU (Time-of-Check to Time-of-Use)

TOCTOU is a type of race condition that occurs when a resource changes between the time an application checks it and the time it uses it.

Example:

1. A Linux application checks whether a file is safe.
2. An attacker replaces the file with a symbolic link.
3. The application opens the file.
4. The application may access an unintended file.

The vulnerability exists because the resource changed between the security check and the actual use.

## 5. What Can Attackers Achieve Through Race Conditions?

- Privilege Escalation: Gain higher permissions than authorized.
- Authentication Bypass: Exploit timing issues in authentication checks.
- Unauthorized File Access: Access restricted files.
- Data Manipulation: Modify information unexpectedly.
- Financial Fraud: Exploit simultaneous financial transactions.
- Denial of Service: Cause applications to crash or behave incorrectly.

## 6. How to Prevent Race Conditions

| Prevention             | Explanation                                                      |
| ---------------------- | ---------------------------------------------------------------- |
| Mutex                  | Allows only one thread to access a protected resource at a time. |
| Semaphore              | Controls how many threads can access a resource simultaneously.  |
| Atomic Operations      | Perform operations as indivisible units.                         |
| Database Transactions  | Help maintain data consistency.                                  |
| Proper Synchronization | Controls the execution order of processes and threads.           |
| Secure File Handling   | Prevents unsafe file access and TOCTOU vulnerabilities.          |

## 7. Race Condition vs Buffer Overflow

| Feature       | Race Condition                        | Buffer Overflow                      |
| ------------- | ------------------------------------- | ------------------------------------ |
| Main issue    | Timing and execution order            | Memory boundaries                    |
| Cause         | Concurrent operations                 | Writing excessive data into a buffer |
| Common impact | Data corruption, privilege escalation | Memory corruption, code execution    |
| Prevention    | Synchronization                       | Bounds checking                      |

## 8. Important Terms

- Race Condition: A vulnerability caused by unexpected timing or execution order.
- TOCTOU: A resource changes between checking and using it.
- Concurrency: Multiple tasks make progress during overlapping periods.
- Mutex: Controls access to shared resources.
- Semaphore: Controls access to resources using a counter.
- Atomic Operation: An operation that cannot be observed partially completed by competing threads.

## 9. Key Takeaways

- Race conditions occur when operations execute in an unintended order.
- They commonly involve multiple processes or threads accessing shared resources.
- TOCTOU is an important type of race condition.
- Attackers may exploit race conditions to gain unauthorized access or privileges.
- Mutexes, semaphores, atomic operations, and database transactions help prevent race conditions.

**Remember:**

- Race Condition = Timing or execution-order problem.
- TOCTOU = Resource changes between checking and using.
- Mutex = Controls access to shared resources.
- Atomic Operation = Indivisible operation.
