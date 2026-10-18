# SBOM — Software Bill of Materials

**Definition:** An SBOM is a structured inventory of the software components, libraries, packages, and dependencies used in a software application.

**Analogy:** An SBOM is like an ingredient list on a food package.

**Common information:**

- Component name
- Component version
- Supplier or author
- Dependency relationships
- Unique identifiers
- Hashes and license information, when available

**Why SBOM is important:**

- Improves software supply chain visibility.
- Helps identify vulnerable software components.
- Helps organizations assess the impact of newly discovered vulnerabilities.
- Supports vulnerability management and software risk assessment.
- Helps track third-party and open-source dependencies.

**How it works:**

1. Generate or obtain an SBOM for an application.
2. Identify a newly vulnerable software component.
3. Search SBOMs for affected components and versions.
4. Assess actual exposure and prioritize remediation.
5. Update, replace, or mitigate the affected component.

**Common formats:**

- SPDX
- CycloneDX
- SWID tags

**SBOM vs. vulnerability scanner:**

- SBOM = identifies what software components are present.
- Vulnerability scanner = identifies known vulnerabilities using its detection capabilities.

**Exam tip:** If a question asks how to identify which applications contain a vulnerable third-party library, think of an SBOM.

**Limitation:** An SBOM does not guarantee that software is secure and does not automatically prevent or remediate attacks.
