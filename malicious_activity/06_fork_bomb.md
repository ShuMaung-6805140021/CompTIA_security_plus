# Fork Bomb

A **Fork Bomb** is a type of DoS attack that creates an enormous number of processes repeatedly until the computer runs out of available system resources.

Its main goal is to exhaust the system's resources, such as CPU time, memory, and available process IDs, making the computer slow or unresponsive.

## 1. How does a Fork Bomb work?

1. An attacker executes a malicious program.
2. The program repeatedly creates new processes.
3. Each newly created process creates additional processes.
4. The number of processes grows exponentially.
5. The operating system runs out of available resources.
6. The computer becomes extremely slow or unresponsive.

## 2. What does Fork mean?

In operating systems, **fork()** is a system call used to create a new process from an existing process.

For example:

- Parent process creates Child Process 1.
- Child Process 1 creates another child process.
- The new processes continue creating more processes.

Eventually, the system becomes overwhelmed.

## 3. Important Terminology

| Term                | Meaning                                                             |
| ------------------- | ------------------------------------------------------------------- |
| Process             | A program currently being executed.                                 |
| Fork                | Creating a new process from an existing process.                    |
| Parent Process      | The original process that creates another process.                  |
| Child Process       | A new process created by a parent process.                          |
| Process Exhaustion  | Running out of available process resources.                         |
| Resource Exhaustion | Consuming available system resources until they become unavailable. |

## 4. Fork Bomb vs Other DoS Attacks

| Attack     | Main Technique                           |
| ---------- | ---------------------------------------- |
| Ping Flood | Sends excessive ICMP packets.            |
| SYN Flood  | Creates many incomplete TCP connections. |
| UDP Flood  | Sends excessive UDP packets.             |
| Fork Bomb  | Creates excessive processes.             |

## A fork bomb is not a worm because it doesn't infect programs
