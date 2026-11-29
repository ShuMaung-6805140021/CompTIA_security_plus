# Eradication Phase

**Eradication** is the phase of the Incident Response process where the security team completely removes the threat, malicious software, and attacker access from the affected systems.

In simple words, **eradication means getting rid of the attacker's presence and eliminating the root cause of the security incident.**

For example, if a computer is infected with ransomware, the security team must remove the ransomware and eliminate the vulnerability or access method that allowed the attacker to enter.

## 1. Main Activities in the Eradication Phase

There are several important activities:

### 1. Remove Malware

The security team identifies and removes malicious software from compromised systems.

**Examples:**

- Delete ransomware and spyware.
- Remove malicious scripts.
- Remove trojans and backdoors.
- Remove unauthorized programs.

**Example:**

An employee downloads a malicious file that installs a trojan. The security team scans the computer and removes the trojan.

### 2. Remove Unauthorized Accounts

Attackers sometimes create their own accounts to maintain access to a compromised system.

The security team should:

- Identify suspicious user accounts.
- Delete unauthorized accounts.
- Disable compromised accounts.
- Remove unauthorized administrator privileges.

**Example:**

An attacker creates a hidden administrator account on a Windows server.

The security team discovers the account and removes it.

### 3. Remove Persistence Mechanisms

**Persistence** means techniques attackers use to maintain access to a compromised system, even after a reboot or password change.

Common persistence mechanisms include:

- Malicious scheduled tasks.
- Unauthorized startup programs.
- Registry Run keys in Windows.
- Backdoors.
- Unauthorized services.
- Malicious scripts.

**Example:**

An attacker installs a malicious scheduled task that automatically runs malware every time the computer starts.

The security team removes the scheduled task and its associated malware.

### 4. Patch Vulnerabilities

The security team fixes the vulnerabilities that allowed attackers to compromise the system.

**Examples:**

- Install security patches.
- Update outdated software.
- Fix misconfigurations.
- Disable unnecessary services.
- Close unnecessary network ports.

**Example:**

An attacker exploits an outdated web server.

The security team updates the web server to a secure version to prevent the same vulnerability from being exploited again.

### 5. Reset Compromised Credentials

If attackers steal usernames and passwords, the security team should reset compromised credentials.

**Examples:**

- Force password resets.
- Revoke compromised authentication tokens.
- Reset administrator passwords.
- Rotate API keys and access tokens.
- Revoke unauthorized sessions.

**Example:**

An attacker steals an administrator's password.

The security team resets the password and revokes existing login sessions to prevent further unauthorized access.

## 2. Real-World Example

Imagine an employee's computer is infected with malware.

**Incident: Malware infection**

1. **Identify the threat**

   The security team discovers malware on the employee's computer.

2. **Contain the incident**

   The infected computer is disconnected from the network to prevent malware from spreading.

3. **Eradicate the threat**
   - Remove malware.
   - Delete malicious scheduled tasks.
   - Remove unauthorized accounts.
   - Patch the exploited vulnerability.
   - Reset compromised credentials.
4. **Recover the system**

   Restore clean files, reinstall systems if necessary, and reconnect the computer to the network.

## 3. Eradication vs. Containment vs. Recovery

These three phases are easy to confuse in the Security+ exam.

| Phase       | Main Purpose                   | Example                               |
| ----------- | ------------------------------ | ------------------------------------- |
| Containment | Stop the threat from spreading | Disconnect infected computer          |
| Eradication | Completely remove the threat   | Delete malware and backdoors          |
| Recovery    | Restore normal operations      | Restore backups and reconnect systems |

**Remember:**

- Containment = Stop the spread.
- Eradication = Remove the threat.
- Recovery = Restore normal operations.

## 4.

Pay attention to these keywords:

| Exam Keyword                    | Related Phase |
| ------------------------------- | ------------- |
| Remove malware                  | Eradication   |
| Remove backdoors                | Eradication   |
| Delete unauthorized accounts    | Eradication   |
| Remove persistence mechanisms   | Eradication   |
| Patch exploited vulnerabilities | Eradication   |
| Reset compromised credentials   | Eradication   |
| Restore from backups            | Recovery      |
| Isolate infected systems        | Containment   |

## 5. Practice Questions

Test your understanding.

### Question 1

A security analyst discovers a backdoor installed by an attacker. What should the analyst do during eradication?

A. Disconnect the computer from the network

B. Remove the backdoor

C. Restore files from backups

D. Monitor network traffic

### Question 2

An attacker exploits an outdated web server. Which action is most appropriate during eradication?

A. Create a firewall alert

B. Install the necessary security patches

C. Disconnect every employee's computer

D. Restore the server from backup

### Question 3

A security team discovers an unauthorized administrator account created by an attacker. What should they do?

A. Create another administrator account

B. Ignore the account

C. Remove the unauthorized account

D. Monitor the account

### Question 4

Which incident response phase focuses on restoring systems and normal business operations?

A. Preparation

B. Identification

C. Eradication

D. Recovery

---

**Exam Tip:** If a Security+ question mentions removing malware, deleting backdoors, removing persistence, or fixing the exploited vulnerability, think about **Eradication**.

Add the practice answer keyClarify the eradication workflow
