# Supply Chain Attack — CompTIA Security+

**Definition:** A supply chain attack occurs when an attacker compromises a trusted supplier, product, service, software component, or distribution process to attack another organization.

**Common types:**

- Software supply chain attack
- Hardware supply chain attack
- Third-party vendor compromise
- Open-source dependency attack
- Managed service provider (MSP) compromise

**Typical process:**

1. Attacker compromises a supplier or component.
2. Attacker inserts malicious code, modifies a product, or abuses trusted access.
3. The compromised product or service reaches the target organization.
4. The target organization may experience malware infection, data theft, or unauthorized access.

**Famous example:** SolarWinds (2020) — attackers compromised the software build process and distributed malicious code through Orion software updates.

**Mitigation:**

- Vendor risk assessment and due diligence
- Code signing and hash verification
- Software Bill of Materials (SBOM)
- Secure software development and build processes
- Patch management and software testing
- Least privilege
- Logging and continuous monitoring

**Exam tip:** When a question mentions a trusted vendor, compromised software update, malicious dependency, or supplier used as an entry point, consider a supply chain attack.

Remember: The attacker targets something the victim trusts to reach the victim indirectly.
