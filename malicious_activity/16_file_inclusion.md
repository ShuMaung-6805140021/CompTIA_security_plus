# File Inclusion – CompTIA Security+

**Definition:**

File Inclusion is a web application vulnerability that allows an attacker to manipulate how an application loads or includes files.

Depending on the vulnerability, an attacker may access sensitive files, include malicious files, or execute malicious code on the server.

There are two major types:

1. Local File Inclusion (LFI)
2. Remote File Inclusion (RFI)

**Key Concept:**
An attacker tricks a web application into including an unintended file, potentially exposing sensitive information or executing malicious code.

## 1. How does File Inclusion work?

1. A website accepts a filename from a user.
2. The application uses that filename to include another file.
3. An attacker manipulates the filename or file location.
4. The application loads an unintended file.
5. Depending on the vulnerability, the attacker may read sensitive files or execute malicious code.

## 2. Local File Inclusion (LFI)

Local File Inclusion (LFI) occurs when an attacker tricks a web application into including files that already exist on the local server.

Example:
An attacker may attempt to access:
/etc/passwd

If the application is vulnerable and has sufficient permissions, it may expose the contents of that file.

Possible Consequences:

- Reading sensitive system files.
- Accessing application configuration files.
- Exposing credentials.
- Potentially achieving code execution when combined with other vulnerabilities.

## 3. Remote File Inclusion (RFI)

Remote File Inclusion (RFI) occurs when an attacker tricks a vulnerable application into including a file hosted on an external server.

For example, a vulnerable application might accept a remote file URL and load it without proper validation.

Possible Consequences:

- Loading malicious scripts.
- Executing attacker-controlled code on the server.
- Installing a backdoor.
- Compromising the web server.

## 4. LFI vs RFI

| Feature        | LFI                                  | RFI                                 |
| -------------- | ------------------------------------ | ----------------------------------- |
| Full Name      | Local File Inclusion                 | Remote File Inclusion               |
| File Location  | Local server                         | External server                     |
| Main Technique | Includes files already on the server | Includes files from a remote server |
| Common Risk    | Sensitive file disclosure            | Remote code execution               |
| Example        | Accessing /etc/passwd                | Including a malicious remote script |

## 5. Important Terminology

| Term                        | Meaning                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------- |
| File Inclusion              | A vulnerability that allows an attacker to manipulate how an application loads files. |
| LFI                         | Local File Inclusion; includes files from the local server.                           |
| RFI                         | Remote File Inclusion; includes files from an external server.                        |
| Arbitrary File              | A file selected without proper restrictions.                                          |
| Backdoor                    | A hidden method of accessing or controlling a compromised system.                     |
| Remote Code Execution (RCE) | Executing code on a remote system.                                                    |
| File Upload                 | Transferring a file from a client to a server.                                        |

## 6. File Inclusion vs Directory Traversal

| Feature      | File Inclusion                             | Directory Traversal                          |
| ------------ | ------------------------------------------ | -------------------------------------------- |
| Main Purpose | Manipulates how an application loads files | Accesses files outside an intended directory |
| Technique    | Includes unintended local or remote files  | Manipulates file paths using ../             |
| Common Risk  | File disclosure or code execution          | Unauthorized file access                     |
| Example      | Including a malicious external script      | Accessing /etc/passwd using path traversal   |

Important:
Directory Traversal and File Inclusion are different vulnerabilities, but they can sometimes be combined. For example, path traversal can be used to access an unintended file through a vulnerable file inclusion function.

## 7. How to prevent File Inclusion

- Input Validation: Validate filenames and file paths provided by users.
- Allowlisting: Allow only predefined files to be included.
- Disable Remote Inclusion: Disable unnecessary remote file inclusion functionality.
- Access Control: Restrict access to sensitive files.
- Secure Coding: Avoid directly passing user input into file inclusion functions.
- Least Privilege: Give web applications only the file permissions they need.
