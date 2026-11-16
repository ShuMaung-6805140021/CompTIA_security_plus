# Remote File Inclusion (RFI) – CompTIA Security+

**Definition:**

Remote File Inclusion (RFI) is a web application vulnerability in which an attacker tricks a vulnerable application into including a file hosted on an external server.

If the application processes the included file as executable code, the attacker may execute malicious code on the target web server.

**Key Concept:**
An attacker makes a vulnerable web application load a malicious file from an external server.

## 1. How does RFI work?

1. A website accepts a file location from a user.
2. The application uses the supplied location to include an external file.
3. The attacker provides a URL pointing to a malicious script hosted on an external server.
4. The vulnerable application retrieves and includes the remote file.
5. If the file is interpreted as executable code, malicious code runs on the web server.
6. The attacker may gain unauthorized access or install a backdoor.

## 2. Example of Remote File Inclusion

Imagine a vulnerable PHP application:

<?php
$page = $_GET['page'];
include($page);
?>

Normally, the application might load a local page:

https://example.com/index.php?page=about.php

However, if remote file inclusion is enabled and the application does not validate the input, an attacker may supply an external file URL.

Illustrative example:

https://example.com/index.php?page=https://attacker.example/malicious.php

The application may attempt to include the external PHP file.

Important:
This example is illustrative. Modern PHP configurations commonly disable remote URL inclusion through allow_url_include by default.

## 3. What can an attacker achieve through RFI?

| Attack Result               | Explanation                                                   |
| --------------------------- | ------------------------------------------------------------- |
| Remote Code Execution (RCE) | Execute malicious code on the web server.                     |
| Backdoor Installation       | Create a hidden way to access the compromised server.         |
| Data Theft                  | Access sensitive information available to the application.    |
| Server Compromise           | Gain unauthorized control over the web application or server. |
| Malware Installation        | Introduce malicious software into the server.                 |

## 4. Important Terminology

| Term              | Meaning                                                           |
| ----------------- | ----------------------------------------------------------------- |
| RFI               | Remote File Inclusion; includes files from an external server.    |
| Remote Server     | A server located outside the target system.                       |
| Malicious Script  | A script designed to perform unauthorized activities.             |
| PHP Include       | A PHP function used to include and execute PHP files.             |
| RCE               | Remote Code Execution; executing code on a remote system.         |
| Backdoor          | A hidden method of accessing a compromised system.                |
| allow_url_include | PHP configuration directive controlling URL-based file inclusion. |

## 5. RFI vs LFI

| Feature        | RFI                                        | LFI                       |
| -------------- | ------------------------------------------ | ------------------------- |
| Full Name      | Remote File Inclusion                      | Local File Inclusion      |
| File Location  | External server                            | Local server              |
| Main Technique | Includes a remote file                     | Includes a local file     |
| Common Risk    | Remote code execution                      | Sensitive file disclosure |
| Example        | Including an external malicious PHP script | Reading /etc/passwd       |

## 6. How to prevent RFI

- Disable Remote Inclusion: Disable unnecessary URL-based file inclusion.
- Input Validation: Validate all user-supplied input.
- Allowlisting: Allow only predefined local files.
- Secure Coding: Never directly pass user input into file inclusion functions.
- Least Privilege: Restrict application permissions.
- Security Updates: Keep the web server and application software updated.
