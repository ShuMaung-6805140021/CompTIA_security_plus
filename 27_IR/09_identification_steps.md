# Incident Identification Phase – Steps

During the **Incident Identification Phase**, the security team investigates a detected security event to determine whether it is a real security incident, how far it extends, and how serious it is.

Three important steps are:

1. Categorize the Event
2. Determine Scope
3. Assign Incident Severity

## 1. Categorize the Event

**Categorizing an event** means classifying a detected security event based on its nature or type.

The security team investigates what happened and determines what kind of event it is.

**Common event categories:**

| Category                | Description                                                         | Example                                            |
| ----------------------- | ------------------------------------------------------------------- | -------------------------------------------------- |
| Malware Infection       | A system is infected with malicious software.                       | An employee downloads a Trojan.                    |
| Phishing                | Attackers attempt to steal sensitive information.                   | An employee receives a fake Microsoft login email. |
| Unauthorized Access     | Someone accesses a system without permission.                       | An attacker logs into an employee's account.       |
| Data Breach             | Sensitive information is accessed or exposed without authorization. | Customer information is stolen.                    |
| Denial-of-Service (DoS) | Attackers attempt to make a service unavailable.                    | A website receives overwhelming traffic.           |
| Insider Threat          | An employee or trusted user misuses authorized access.              | An employee copies confidential company files.     |

**Real-world example:**

A SIEM system detects multiple failed login attempts followed by a successful login from an unusual location.

The security analyst investigates the activity and categorizes it as a potential **Unauthorized Access Incident**.

**Key point:** Categorizing an event helps the security team understand what type of security incident may have occurred.

## 2. Determine Scope

**Determining the scope** means identifying how far the security incident has spread and which systems, users, networks, or data have been affected.

The security team investigates the extent and impact of the incident.

**What should the security team investigate?**

| Area             | Questions to Investigate                                      |
| ---------------- | ------------------------------------------------------------- |
| Affected Systems | Which computers, servers, or devices are affected?            |
| Affected Users   | Which user accounts may be compromised?                       |
| Network          | Has the attack spread to other network segments?              |
| Data             | Has sensitive information been accessed, modified, or stolen? |
| Timeframe        | When did the incident start, and how long has it continued?   |
| Attack Path      | How did the attacker gain access?                             |

**Real-world example:**

An attacker compromises an employee's computer using malware.

The security team investigates and discovers:

- Three employee computers are infected.
- One user account has been compromised.
- The attacker attempted to access an internal file server.
- Some confidential files may have been accessed.

The security team now understands the scope of the incident.

**Key point:** Determining scope helps the organization understand the extent of the damage and identify everything that may be affected.

## 3. Assign Incident Severity

**Assigning incident severity** means determining how serious an incident is based on its potential or actual impact on the organization.

The security team evaluates factors such as:

- Business impact.
- Number of affected systems.
- Sensitivity of compromised data.
- Operational disruption.
- Financial damage.
- Potential legal or regulatory consequences.

Organizations commonly use severity levels such as:

| Severity | Description                                                | Example                                                        |
| -------- | ---------------------------------------------------------- | -------------------------------------------------------------- |
| Critical | Extremely serious incident requiring immediate attention.  | Ransomware encrypts critical production servers.               |
| High     | Significant security incident with major potential impact. | An attacker gains administrator access to an important server. |
| Medium   | Moderate impact that requires investigation and response.  | Malware infects one employee's workstation.                    |
| Low      | Limited impact with minimal disruption.                    | A suspicious email is reported but no one clicks its links.    |

**Real-world example:**

A company discovers that ransomware has encrypted its production database server.

The security team determines that:

- Critical business services are unavailable.
- Important business data is inaccessible.
- Multiple departments are affected.

The team assigns the incident a **Critical Severity** level because it significantly affects business operations.

**Key point:** Assigning severity helps the organization prioritize incidents and determine how urgently they must be handled.

## 4. Difference Between the Three Steps

| Step                     | Main Question           | Purpose                                               |
| ------------------------ | ----------------------- | ----------------------------------------------------- |
| Categorize the Event     | What happened?          | Identify the type of security event.                  |
| Determine Scope          | How far does it extend? | Identify affected systems, users, networks, and data. |
| Assign Incident Severity | How serious is it?      | Evaluate impact and prioritize the response.          |

## 5. Complete Real-World Example

Imagine a company detects suspicious activity on its network.

1. **Step 1: Categorize the Event**

   The SIEM detects suspicious login activity. The security analyst investigates and identifies a potential unauthorized access incident.

2. **Step 2: Determine Scope**

   The security team discovers that two employee accounts and one internal server may have been compromised.

3. **Step 3: Assign Incident Severity**

   The team discovers that the compromised server contains sensitive customer information. Based on the potential data exposure and business impact, the team assigns the incident High Severity.

## 6. Important Exam Points

| Step                     | Remember                                              |
| ------------------------ | ----------------------------------------------------- |
| Categorize the Event     | Identify what type of security event occurred.        |
| Determine Scope          | Identify affected systems, users, networks, and data. |
| Assign Incident Severity | Evaluate the seriousness and prioritize the incident. |

### Easy Way to Remember

- **Categorize** = What happened?
- **Scope** = How far did it spread?
- **Severity** = How serious is it?

**Exam tip:** If a question asks which step identifies affected systems and users, the answer is **Determine Scope**. If it asks which step evaluates the seriousness of an incident, the answer is **Assign Incident Severity**.
