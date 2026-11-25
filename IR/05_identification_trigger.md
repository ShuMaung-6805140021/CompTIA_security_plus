# Identification Trigger Input Sources

During the **Identification Phase** of incident response, organizations receive information from different sources that may indicate a security incident.

These sources help security teams recognize suspicious activities, investigate potential threats, and determine whether an incident has occurred.

There are three important identification trigger input sources:

1. Detection
2. Internal Advisory
3. External Advisory

## 1. Detection

**Detection** refers to identifying suspicious activities or potential security incidents through security monitoring tools, systems, and security controls.

Organizations use automated security tools to monitor networks, endpoints, applications, and user activities.

**Common detection sources:**

- SIEM alerts.
- IDS/IPS alerts.
- EDR alerts.
- Firewall alerts.
- Network monitoring systems.
- Antivirus alerts.
- Suspicious system logs.

**Real-world example:**

A company's SIEM detects multiple failed login attempts followed by a successful login from an unusual IP address.

The security team receives an alert and investigates whether an attacker has compromised the account.

**Key point:** Detection identifies potential security incidents through monitoring tools and security systems.

## 2. Internal Advisory

An **Internal Advisory** is a warning or notification originating from within an organization about a potential security threat or incident.

It may come from employees, IT administrators, security analysts, or other internal departments.

**Common internal advisory sources:**

- Employees reporting suspicious emails.
- IT administrators reporting unusual system behavior.
- Security analysts identifying suspicious activities.
- Help desk tickets reporting security problems.
- Internal security audits.
- Employees reporting lost or stolen devices.

**Real-world example:**

An employee receives an email asking them to reset their company password through a suspicious link.

The employee reports the email to the IT security team.

The security team investigates the email and determines whether it is a phishing attempt.

**Key point:** Internal advisories provide security-related warnings and information from people or departments within the organization.

## 3. External Advisory

An **External Advisory** is a warning or notification originating from outside an organization about potential security threats, vulnerabilities, or attacks.

Organizations use external advisories to learn about threats that may affect their systems and infrastructure.

**Common external advisory sources:**

- Government cybersecurity agencies.
- Cybersecurity organizations.
- Security vendors.
- Threat intelligence providers.
- Software vendors.
- Computer Emergency Response Teams (CERTs).
- Information Sharing and Analysis Centers (ISACs).

**Examples of external advisory sources:**

| Source                        | Purpose                                                                                      |
| ----------------------------- | -------------------------------------------------------------------------------------------- |
| CISA                          | Publishes cybersecurity alerts, advisories, and vulnerability information.                   |
| CERT                          | Shares information about cybersecurity incidents and threats.                                |
| Vendor Security Advisories    | Notify organizations about vulnerabilities and security updates in their products.           |
| Threat Intelligence Providers | Provide information about emerging threats, malicious IP addresses, and attacker techniques. |
| ISAC                          | Shares threat intelligence among organizations within specific industries.                   |

**Real-world example:**

CISA publishes an advisory warning organizations about a critical vulnerability affecting a widely used Windows server component.

A company's security team reviews the advisory and discovers that its own servers may be vulnerable.

The team investigates the affected systems and determines whether action is required.

**Key point:** External advisories provide threat and vulnerability information from outside the organization.

## 4. Comparison –

| Input Source      | Origin                                         | Example                                 |
| ----------------- | ---------------------------------------------- | --------------------------------------- |
| Detection         | Security monitoring tools and systems.         | SIEM detects suspicious login activity. |
| Internal Advisory | People or departments inside the organization. | Employee reports a phishing email.      |
| External Advisory | Organizations or sources outside the company.  | CISA publishes a vulnerability warning. |

## 5. Real-World Example: Identifying a Potential Cybersecurity Incident

Imagine a company discovers that one of its servers may be vulnerable to a cyberattack.

Different identification input sources provide information:

**1. Detection**

- SIEM detects suspicious network traffic involving the server.

**2. Internal Advisory**

- An IT administrator reports unusual server behavior.

**3. External Advisory**

- CISA publishes an alert about a vulnerability affecting the server's software.

**Result:**

The security team combines information from these sources, investigates the potential threat, and determines whether a security incident has occurred.

## 6. Quick Exam Memory Tricks

### Identification Trigger Input Sources

**Detection**

- Security tools identify suspicious activities.
- Example: SIEM alert.

**Internal Advisory**

- People inside the organization report threats.
- Example: Employee reports phishing.

**External Advisory**

- Outside organizations provide threat warnings.
- Example: CISA vulnerability alert.

**Important Security+ exam tips:**

- SIEM detects suspicious login activity → **Detection**.
- An employee reports a suspicious email → **Internal Advisory**.
- An IT administrator reports unusual server behavior → **Internal Advisory**.
- CISA publishes a critical vulnerability warning → **External Advisory**.
- A software vendor publishes a security bulletin → **External Advisory**.
- A threat intelligence provider shares malicious IP addresses → **External Advisory**.

**Remember:**

- **Detection:** Security tools find something suspicious.
- **Internal Advisory:** Someone inside the organization reports something suspicious.
- **External Advisory:** Someone outside the organization warns about a potential threat.
