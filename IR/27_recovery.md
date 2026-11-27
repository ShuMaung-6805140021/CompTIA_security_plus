# Recovery Phase

**Recovery** is the phase of the Incident Response process that involves restoring affected systems, applications, networks, and services to their normal, secure operating condition after a security incident.

In simple words, **recovery means bringing affected systems back to normal operations safely after removing the threat.**

For example, after a ransomware attack, the security team restores clean files from backups and reconnects the affected computers to the network once they are verified as secure.

## 1. Main Activities in the Recovery Phase

### 1. Restore from Backups

The security team restores lost, damaged, or encrypted data using clean backups.

**Examples:**

- Restore files from secure backups.
- Recover databases.
- Restore server configurations.
- Recover business-critical applications.

**Example:**

An attacker encrypts a company's files using ransomware. The security team restores the affected files from clean backups created before the attack.

### 2. Rebuild or Reimage Systems

If a system is heavily compromised or its integrity cannot be trusted, the security team may rebuild it using a clean operating system image.

**Examples:**

- Reinstall the operating system.
- Rebuild compromised servers.
- Restore clean system configurations.
- Reinstall legitimate applications.

**Example:**

A company's server is deeply compromised by malware. The security team wipes the compromised server and installs a clean operating system.

### 3. Validate System Functionality

Before returning systems to normal operations, the security team verifies that everything works correctly and securely.

**Examples:**

- Test applications and services.
- Verify network connectivity.
- Check database functionality.
- Confirm user authentication.
- Perform vulnerability scans.
- Verify security configurations.

**Example:**

After restoring a database server, the security team checks whether employees can access the database and whether all important records are available.

### 4. Reconnect Systems to the Network

Once the security team confirms that affected systems are clean and secure, they can reconnect them to the organization's network.

**Examples:**

- Reconnect isolated computers.
- Restore network access.
- Enable necessary services.
- Restore access to shared resources.

**Example:**

After removing ransomware and verifying that the computer is clean, the security team reconnects it to the corporate network.

### 5. Monitor Systems for Further Attacks

The security team continuously monitors restored systems to ensure that attackers do not regain access.

**Examples:**

- Monitor suspicious network traffic.
- Review system and security logs.
- Monitor EDR alerts.
- Check for unusual login activities.
- Monitor application behavior.

**Example:**

After restoring a compromised server, the SOC team monitors its network traffic and login activities to detect any signs of another attack.

## 2. Recovery Methods

| Method                | Explanation                                          |
| --------------------- | ---------------------------------------------------- |
| Backup restoration    | Recover data from clean backups.                     |
| System reimaging      | Reinstall a clean operating system image.            |
| System rebuilding     | Rebuild compromised systems and services.            |
| Data recovery         | Recover lost or damaged information.                 |
| Functional testing    | Verify that systems and applications work correctly. |
| Continuous monitoring | Watch restored systems for suspicious activity.      |

## 3. Real-World Example: Ransomware Attack

Imagine an employee's computer is infected with ransomware.

The security team follows these steps:

1. **Identify:** Detect ransomware activity.
2. **Contain:** Disconnect the infected computer from the network.
3. **Eradicate:** Remove ransomware, persistence mechanisms, and exploited vulnerabilities.
4. **Recover:**
   - Restore clean files from backups.
   - Reinstall the operating system if necessary.
   - Verify system functionality.
   - Reconnect the computer to the network.
   - Monitor for further suspicious activity.

The goal is to return the affected computer to normal, secure operation.

## 4. Eradication vs. Recovery

These two phases are easy to confuse in the Security+ exam.

| Eradication                        | Recovery                                     |
| ---------------------------------- | -------------------------------------------- |
| Removes the threat.                | Restores normal operations.                  |
| Deletes malware.                   | Restores clean files from backups.           |
| Removes backdoors.                 | Rebuilds compromised systems.                |
| Patches exploited vulnerabilities. | Tests system functionality.                  |
| Removes persistence mechanisms.    | Reconnects systems to the network when safe. |

**Remember:**

- Containment = Stop the spread.
- Eradication = Remove the threat.
- Recovery = Restore normal operations.

## 5.

Pay attention to these keywords:

| Exam Keyword                     | Related Phase |
| -------------------------------- | ------------- |
| Restore from backups             | Recovery      |
| Rebuild compromised systems      | Recovery      |
| Reimage systems                  | Recovery      |
| Restore databases                | Recovery      |
| Validate system functionality    | Recovery      |
| Reconnect systems to the network | Recovery      |
| Monitor restored systems         | Recovery      |
| Remove malware                   | Eradication   |
| Patch exploited vulnerabilities  | Eradication   |
| Isolate infected systems         | Containment   |
