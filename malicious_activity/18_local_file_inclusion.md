# Local File Inclusion (LFI) – CompTIA Security+

**Definition:**

Local File Inclusion (LFI) is a web application vulnerability in which an attacker manipulates a vulnerable application into loading files that already exist on the local server.

The attacker may use this vulnerability to read sensitive files, such as configuration files, password information, or application source code.

In some situations, LFI can also lead to Remote Code Execution (RCE) when combined with other vulnerabilities or unsafe server configurations.

**Key Concept:**
An attacker tricks a web application into accessing or including unauthorized files from its own server.

## 1. How does LFI work?

1. A website accepts a filename from a user.
2. The application uses the filename to load a local file.
3. An attacker manipulates the filename or file path.
4. The application includes an unintended file from its local server.
5. If the application has permission to access the file, its contents may be exposed.
6. The attacker may obtain sensitive information.

## 2. Example of Local File Inclusion

Imagine a vulnerable PHP application:

<?php
$page = $_GET['page'];
include($page);
?>

Normally, the website loads a local page:

https://example.com/index.php?page=about.php

However, an attacker may manipulate the parameter to request a sensitive local file.

Example:

https://example.com/index.php?page=/etc/passwd

If the application is vulnerable and has sufficient permissions, it may display the contents of /etc/passwd.

Important:
LFI does not automatically mean Remote Code Execution. Reading a file and executing code are different outcomes.

## 3. What files can attackers access?

| File                    | Purpose                                                                       |
| ----------------------- | ----------------------------------------------------------------------------- |
| /etc/passwd             | Contains Linux user account information.                                      |
| /etc/shadow             | Stores password hashes and related account information (normally restricted). |
| Configuration Files     | May contain database credentials and application settings.                    |
| Application Source Code | May expose application logic and sensitive information.                       |
| Log Files               | May contain usernames, IP addresses, and other information.                   |

## 4. Common LFI Techniques

| Technique           | Explanation                                                                                            |
| ------------------- | ------------------------------------------------------------------------------------------------------ |
| Path Manipulation   | Changes file paths to access unintended local files.                                                   |
| Directory Traversal | Uses ../ to navigate outside the intended directory.                                                   |
| Log Poisoning       | Attempts to insert malicious content into log files and include them through a vulnerable application. |
| PHP Wrapper Abuse   | Abuses PHP stream wrappers to access or manipulate local resources.                                    |

## 5. Important Terminology

| Term                | Meaning                                                           |
| ------------------- | ----------------------------------------------------------------- |
| LFI                 | Local File Inclusion; includes files from the local server.       |
| File Inclusion      | Manipulating how an application loads or includes files.          |
| Directory Traversal | Navigating outside an intended directory using path manipulation. |
| /etc/passwd         | Linux file containing user account information.                   |
| Log Poisoning       | Injecting malicious content into log files.                       |
| PHP Wrapper         | A PHP mechanism that provides access to different data streams.   |
| RCE                 | Remote Code Execution; executing code on a remote system.         |

## 6. LFI vs RFI

| Feature        | LFI                       | RFI                                        |
| -------------- | ------------------------- | ------------------------------------------ |
| Full Name      | Local File Inclusion      | Remote File Inclusion                      |
| File Location  | Local server              | External server                            |
| Main Technique | Includes local files      | Includes remote files                      |
| Common Risk    | Sensitive file disclosure | Remote code execution                      |
| Example        | Accessing /etc/passwd     | Including an external malicious PHP script |

## 7. How to prevent LFI

- Input Validation: Validate all user-supplied file paths.
- Allowlisting: Allow only predefined files to be included.
- Path Normalization: Resolve file paths before checking access permissions.
- Access Control: Restrict application access to sensitive files.
- Secure Coding: Avoid directly passing user input into file inclusion functions.
- Least Privilege: Give web applications only the permissions they need.
