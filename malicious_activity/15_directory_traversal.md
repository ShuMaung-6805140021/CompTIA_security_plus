# Directory Traversal – CompTIA Security+

**Definition:**

Directory Traversal (also called Path Traversal) is a type of web application attack in which an attacker manipulates file paths to access files and directories outside the intended directory.

The attacker may use special characters such as ../ to navigate through directories and access sensitive files that should not be accessible.

**Key Concept:**
An attacker manipulates file paths to access unauthorized files outside the intended web directory.

## 1. How does a Directory Traversal attack work?

1. A web application stores files inside /var/www/html/files/.
2. The application accepts a filename from the user.
3. An attacker modifies the filename using directory traversal sequences such as ../.
4. The attacker attempts to navigate outside the intended directory.
5. If the application does not properly validate the path, the attacker may access sensitive files.
6. The attacker could obtain configuration files, credentials, or other sensitive information.

## 2. What does ../ mean?

../ is a relative path notation that means move one directory up (parent directory).

Example:

Original directory:
/var/www/html/files/

Attacker's input:
../../../etc/passwd

The application may attempt to access:
/etc/passwd

Instead of accessing files inside the intended web directory.

## 3. Common Directory Traversal Examples

| Payload / Technique | Meaning                                                    |
| ------------------- | ---------------------------------------------------------- |
| ../                 | Moves one directory up.                                    |
| ../../              | Moves two directories up.                                  |
| ../../../           | Moves three directories up.                                |
| URL Encoding        | Encodes special characters to bypass weak input filters.   |
| Double Encoding     | Encodes already encoded characters to bypass some filters. |

Example of URL encoding:

../

Can be represented as:

%2e%2e%2f

## 4. What files can attackers access?

| File                    | Purpose                                                                       |
| ----------------------- | ----------------------------------------------------------------------------- |
| /etc/passwd             | Contains Linux user account information.                                      |
| /etc/shadow             | Stores password hashes and related account information (normally restricted). |
| Configuration Files     | May contain database credentials and application settings.                    |
| Application Source Code | May expose application logic and sensitive information.                       |
| Log Files               | May contain usernames, IP addresses, and other information.                   |

## 5. Directory Traversal vs Command Injection

| Feature     | Directory Traversal       | Command Injection                            |
| ----------- | ------------------------- | -------------------------------------------- |
| Main Target | Files and directories     | Operating system commands                    |
| Technique   | Manipulates file paths    | Injects malicious commands                   |
| Example     | ../../../etc/passwd       | Injecting shell commands into an application |
| Objective   | Access unauthorized files | Execute unauthorized commands                |

Important:
Directory Traversal primarily targets file paths. It does not automatically allow an attacker to execute operating system commands.

## 6. How to prevent Directory Traversal

- Input Validation: Validate user-supplied file paths.
- Path Normalization: Resolve paths before checking whether they are allowed.
- Allowlisting: Allow access only to predefined files or directories.
- Access Control: Restrict application permissions.
- Secure File Handling: Avoid directly using user input as a filesystem path.
- Web Application Firewall (WAF): Help detect and block suspicious traversal requests.

## Directory traversals may be used to access any file on a system with the right permission

## Attackers may hide directory traversal attempts by using %2e%2e%2f to represent ../
