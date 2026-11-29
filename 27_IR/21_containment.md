# Containment

## 1. What Is Containment?

**Containment** is the process of limiting the damage caused by a security incident by preventing it from spreading to other systems, networks, or users.

The main goal is to **stop the incident from getting worse** while the security team investigates and prepares to remove the threat.

In simple words:

> Containment means isolating the problem so it cannot spread.

### Example

Imagine an employee opens a malicious email attachment. The attachment installs ransomware on their computer.

The security team discovers the infection.

They might:

1. Disconnect the infected computer from the network.
2. Disable the compromised user account.
3. Block the malicious IP address.
4. Prevent other computers from accessing the infected system.

These actions help prevent the ransomware from spreading across the company network.

## 2. Why Is Containment Important?

Containment is important because it helps organizations:

- Prevent malware from spreading to other computers.
- Stop attackers from accessing additional systems.
- Limit data loss and information theft.
- Reduce business disruption.
- Protect critical systems and services.
- Give the security team time to investigate the incident.

**Remember:** The goal of containment is not necessarily to remove the threat. It is to limit its impact.

## 3. Types of Containment

There are two major types of containment:

### 3.1 Short-Term Containment

**Short-term containment** involves taking immediate actions to stop an incident from spreading.

It focuses on quickly controlling the situation.

Examples:

- Disconnect an infected computer from the network.
- Disable a compromised user account.
- Block a malicious IP address.
- Stop a suspicious process.
- Isolate an infected server.

**Example:**

A computer is infected with ransomware.

The security team immediately disconnects it from the network to prevent the ransomware from infecting other computers.

This is short-term containment.

### 3.2 Long-Term Containment

**Long-term containment** involves implementing more stable security measures to keep the threat under control while the organization prepares for eradication and recovery.

Examples:

- Move affected systems into an isolated network segment.
- Apply temporary firewall rules.
- Deploy additional security monitoring.
- Restrict access to affected systems.
- Implement temporary security configurations.

**Example:**

After isolating an infected server, the security team creates a separate network segment for affected systems. They allow only authorized administrators to access it.

This is long-term containment.

### Short-Term vs. Long-Term Containment

| Short-Term Containment       | Long-Term Containment                 |
| ---------------------------- | ------------------------------------- |
| Immediate response           | More stable response                  |
| Quickly limits damage        | Keeps the threat controlled           |
| Often temporary              | May remain in place longer            |
| Disconnect infected devices  | Move systems into an isolated network |
| Disable compromised accounts | Apply temporary access restrictions   |

## 4. Common Containment Techniques

### 4.1 Network Isolation

Network isolation means disconnecting an infected or compromised system from the network.

Example:

- Disconnect an infected laptop from Wi-Fi.
- Unplug its Ethernet cable.
- Move an infected server into an isolated VLAN.

Purpose: Prevent malware or attackers from spreading to other systems.

### 4.2 Disable Compromised Accounts

If an attacker compromises an employee's account, the security team can disable the account.

Example:

- Disable the compromised Active Directory account.
- Revoke active sessions.
- Reset credentials when appropriate.

Purpose: Prevent attackers from continuing to use stolen credentials.

### 4.3 Block Malicious IP Addresses

Security teams can use firewalls to block communication with known malicious IP addresses.

Example:

An infected computer communicates with a command-and-control (C2) server.

The security team blocks the C2 server's IP address using firewall rules.

Purpose: Prevent communication between compromised systems and malicious infrastructure.

### 4.4 Endpoint Isolation

Endpoint isolation is a feature available in many Endpoint Detection and Response (EDR) solutions.

It allows security teams to isolate a computer remotely while maintaining a limited management connection for security investigation.

Examples of EDR solutions:

- Microsoft Defender for Endpoint
- CrowdStrike Falcon
- SentinelOne

Purpose: Stop an infected endpoint from communicating with other systems while allowing security teams to investigate it.

### 4.5 Firewall Rule Changes

Security teams can temporarily modify firewall rules to restrict suspicious network traffic.

Example:

- Block suspicious ports.
- Restrict access to a compromised server.
- Allow connections only from trusted IP addresses.

Purpose: Reduce unauthorized access and limit the spread of an attack.

## 5. Real-World Scenario

Imagine a company has 100 computers connected to the same network.

An employee downloads a malicious file, and ransomware infects their computer.

**Before containment**

**Company Network**

100 connected computers

Ransomware infection detected

**Containment actions**

1. Isolate the infected computer.
2. Disable the compromised account.
3. Block malicious network connections.

**After containment**

**Infected computer**

Isolated

**Other computers**

Protected from this spread path

The security team has limited the incident's impact. They can now continue investigating and prepare to remove the ransomware.

## 6. Containment vs. Eradication vs. Recovery

These are important stages in the incident response process.

| Phase       | Meaning                          | Example                                     |
| ----------- | -------------------------------- | ------------------------------------------- |
| Containment | Stop the incident from spreading | Isolate infected computer                   |
| Eradication | Remove the threat                | Delete ransomware and remove persistence    |
| Recovery    | Restore normal operations        | Restore clean backups and reconnect systems |

**Easy way to remember:**

- Containment = Stop the spread.
- Eradication = Remove the threat.
- Recovery = Restore normal operations.

## 7. Important Security+ SY0-701 Exam Points

Remember these concepts:

1. **Network isolation** is a common containment technique.
2. **Disabling compromised accounts** prevents attackers from continuing to use stolen credentials.
3. **Short-term containment** focuses on immediate actions.
4. **Long-term containment** maintains control while the organization prepares for eradication and recovery.
5. Containment does not necessarily remove malware.
6. EDR solutions can remotely isolate compromised endpoints.

## 8. Practice Questions

### Question 1

A security analyst discovers that a computer is infected with ransomware. What should the analyst do first to prevent the ransomware from spreading across the network?

A. Restore the computer from backup.

B. Disconnect the infected computer from the network.

C. Reinstall the operating system.

D. Update the antivirus software.

**Answer: B — Disconnect the infected computer from the network.**

**Explanation:** This is network isolation, a short-term containment technique.

### Question 2

A company discovers that an attacker has compromised an employee's Active Directory account. Which action would BEST prevent the attacker from continuing to use that account?

A. Disable the compromised account.

B. Update the firewall firmware.

C. Reinstall the employee's computer.

D. Restore the company database.

**Answer: A — Disable the compromised account.**

**Explanation:** Disabling the account prevents further authentication using that account.

### Question 3

What is the main difference between short-term and long-term containment?

A. Short-term containment removes malware, while long-term containment restores backups.

B. Short-term containment immediately limits damage, while long-term containment maintains control over the incident.

C. Short-term containment investigates evidence, while long-term containment deletes evidence.

D. There is no difference.

**Answer: B**

### Question 4

A security analyst uses an EDR solution to isolate an infected laptop remotely while maintaining a limited connection for investigation. What is this an example of?

A. Eradication

B. Recovery

C. Containment

D. Lessons learned

**Answer: C — Containment.**

## Easy Way to Remember the Incident Response Sequence

1. **Preparation**

   Get ready to handle security incidents.

2. **Detection and Analysis**

   Identify and investigate the incident.

3. **Containment**

   Stop the incident from spreading.

4. **Eradication**

   Remove the threat.

5. **Recovery**

   Restore normal operations.

6. **Lessons Learned**

   Review the incident and improve security.
