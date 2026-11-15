# Malicious Updates

## Definition

Malicious updates occur when an attacker creates or compromises a software update for a trusted application or program to distribute malware or malicious code to its users.

Instead of directly attacking individual users, attackers exploit the trust users have in legitimate software updates.

## Example

Imagine an attacker compromises the update server of a trusted software company.

1. The attacker gains unauthorized access to the software company's update server.
2. The attacker modifies a legitimate software update by inserting malicious code.
3. The software company distributes the compromised update to its users.
4. Users download and install the update, believing it is legitimate.
5. The malicious code infects their systems.

## Common Types of Malicious Updates

1. **Compromised Software Updates:** Attackers modify legitimate updates to include malicious code.
2. **Fake Updates:** Attackers create fake update notifications that trick users into downloading malware.
3. **Compromised Update Servers:** Attackers gain control of update servers and distribute malicious software.
4. **Supply Chain Attacks:** Attackers compromise a trusted software vendor or supplier to reach its customers.

## Security Risks

- Malware infections.
- Ransomware attacks.
- Unauthorized system access.
- Data theft and exfiltration.
- Remote Code Execution (RCE).
- Compromise of multiple organizations.

## Prevention

- Download updates only from official sources.
- Verify digital signatures and software integrity.
- Use trusted software repositories.
- Monitor software update activities.
- Implement Endpoint Detection and Response (EDR).
- Apply application allowlisting.
- Use security monitoring to detect suspicious update behavior.

## Important Terms

| Term                | Meaning                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------- |
| Malicious Update    | A software update containing malicious code.                                                |
| Supply Chain Attack | An attack that compromises a trusted supplier or software provider to target its customers. |
| Digital Signature   | A cryptographic mechanism used to verify software authenticity and integrity.               |
| Update Server       | A server that distributes software updates to users.                                        |
| Software Integrity  | Assurance that software has not been improperly modified or tampered with.                  |

## Real-World Example: SolarWinds Orion Attack (2020)

The SolarWinds attack was a major software supply chain attack.

- Attackers compromised the software build process.
- They inserted malicious code into a legitimate software update.
- SolarWinds distributed the compromised update to its customers.
- Organizations that installed the update unknowingly became compromised.

## CompTIA Security+ Exam Tip

**Remember:** Malicious updates exploit the trust users place in legitimate software and its update mechanisms.

Key concept: A trusted software update can become a method of distributing malware if the update process or software vendor is compromised.
