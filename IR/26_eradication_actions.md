# Eradication Actions

During the **Eradication Phase** of Incident Response, security teams take specific actions to remove threats and eliminate the weaknesses that allowed attackers to compromise systems.

Four important eradication actions are:

## 1. Patch Specific Exploited Vulnerabilities

**Meaning:** Fix the exact vulnerability that an attacker used to gain unauthorized access to a system.

The security team identifies the exploited vulnerability and applies the appropriate security patch.

**Examples:**

- Patch a vulnerable web server.
- Fix an exploited Windows vulnerability.
- Update an outdated application.
- Install a security update for a vulnerable service.

**Example:**

An attacker exploits a vulnerability in an outdated Apache web server to gain access.

The security team installs the security patch that fixes the exploited vulnerability.

**Remember:** Fix the specific weakness that the attacker exploited.

## 2. Apply Broader Patches

**Meaning:** Apply additional security updates across systems to fix other known vulnerabilities, not just the vulnerability used in the current attack.

The goal is to reduce the overall attack surface and prevent future attacks.

**Examples:**

- Install pending operating system updates.
- Update outdated applications.
- Patch other vulnerable servers.
- Update firmware on network devices.
- Apply security updates across multiple endpoints.

**Example:**

After discovering an attack against one Windows server, the security team checks the entire organization's Windows environment and installs missing security updates on other vulnerable computers.

**Remember:** Fix other known weaknesses, not just the one exploited during the incident.

## 3. Harden Configuration

**Meaning:** Strengthen system and application configurations to make them more secure and reduce opportunities for attackers.

The security team removes unnecessary features, disables insecure settings, and applies security best practices.

**Examples:**

- Disable unnecessary services.
- Remove unused user accounts.
- Disable default accounts when appropriate.
- Enforce strong password policies.
- Enable Multi-Factor Authentication (MFA).
- Apply least privilege.
- Disable insecure protocols.
- Restrict unnecessary administrator privileges.

**Example:**

An attacker compromises a server because it has an unnecessary remote access service enabled.

The security team disables the unnecessary service and restricts administrative access.

**Remember:** Make systems more secure by removing unnecessary features and reducing security weaknesses.

## 4. Tighten Firewall and Eradication Rules

**Meaning:** Update firewall rules and security controls to block malicious traffic, prevent attacker communication, and stop the same attack from happening again.

The security team reviews and strengthens existing firewall and security rules.

**Examples:**

- Block malicious IP addresses.
- Block suspicious domains.
- Restrict unnecessary inbound connections.
- Restrict unnecessary outbound connections.
- Block unused ports.
- Update IDS/IPS detection and prevention rules.
- Add rules to block known malicious traffic patterns.

**Example:**

An infected computer communicates with an attacker's Command and Control (C2) server.

The security team updates firewall rules to block communication with the malicious IP address and domain.

**Remember:** Strengthen network security rules to block malicious communication.

## 5. Summary Table – Eradication Actions

| Eradication Action                       | Main Purpose                                        | Example                                   |
| ---------------------------------------- | --------------------------------------------------- | ----------------------------------------- |
| Patch specific exploited vulnerabilities | Fix the exact weakness exploited by the attacker.   | Patch a vulnerable web server.            |
| Apply broader patches                    | Fix other known vulnerabilities.                    | Update all outdated Windows systems.      |
| Harden configuration                     | Strengthen system security settings.                | Disable unnecessary services.             |
| Tighten firewall and eradication rules   | Block malicious traffic and attacker communication. | Block malicious IP addresses and domains. |

## 6. Real-World Scenario

Imagine an attacker compromises a company's web server through an outdated application.

The security team performs the following eradication actions:

1. **Patch specific exploited vulnerabilities:** Fix the exact vulnerability used by the attacker.
2. **Apply broader patches:** Update other outdated applications and operating systems.
3. **Harden configuration:** Disable unnecessary services and remove unused accounts.
4. **Tighten firewall rules:** Block malicious IP addresses and restrict unnecessary network connections.

## The goal is to eliminate the current threat and reduce the possibility of another attack.

**Exam Tip: Remember these four keywords!**

- **Specific patches** = Fix the vulnerability that was exploited.
- **Broader patches** = Fix other known vulnerabilities.
- **Configuration hardening** = Strengthen system settings.
- **Firewall rules** = Block malicious network traffic.
