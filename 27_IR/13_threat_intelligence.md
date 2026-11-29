# Threat Intelligence

## 1. What Is Threat Intelligence?

**Threat Intelligence** is the process of collecting, analyzing, and using information about potential or existing cyber threats to help organizations understand attackers, identify risks, and improve their security defenses.

It helps security teams understand:

- Who might attack an organization.
- What tools and techniques attackers use.
- Which vulnerabilities attackers may exploit.
- What indicators can help identify an attack.
- How to prevent or respond to cyberattacks.

**Main idea:** Threat intelligence provides useful information about cyber threats so organizations can make better security decisions.

**Example:**

A security team receives information that a particular malicious IP address is being used by attackers to distribute malware.

The security team can:

1. Search its network logs for that IP address.
2. Check whether any internal systems communicated with it.
3. Block the malicious IP address if appropriate.
4. Update SIEM detection rules.
5. Investigate potentially compromised systems.

This information helps the organization detect and prevent potential attacks.

## 2. Types of Threat Intelligence

There are four major types of threat intelligence.

### 1. Strategic Threat Intelligence

Provides high-level information about cyber threats to help executives and management make security decisions.

**Focus:** Long-term security risks, business impact, and overall threat landscape.

**Examples:**

- Cybersecurity risks affecting the financial industry.
- Increasing ransomware attacks against organizations.
- Threats targeting critical infrastructure.

**Main audience:** Executives, managers, and decision-makers.

### 2. Tactical Threat Intelligence

Provides information about the tactics, techniques, and procedures (TTPs) used by attackers.

**Focus:** How attackers operate and conduct cyberattacks.

**Examples:**

- Phishing techniques.
- Credential theft methods.
- Lateral movement techniques.
- Living off the Land (LotL) techniques.

**Main audience:** Security analysts and cybersecurity teams.

### 3. Operational Threat Intelligence

Provides information about specific ongoing or planned cyberattacks.

**Focus:** Details about particular attacks, campaigns, and attacker activities.

**Examples:**

- A threat actor is planning to attack a particular organization.
- A ransomware campaign is targeting healthcare organizations.
- Attackers are exploiting a specific vulnerability.

**Main audience:** Incident responders and threat intelligence analysts.

### 4. Technical Threat Intelligence

Provides technical information that helps security tools identify malicious activities.

**Focus:** Indicators of Compromise (IOCs) and technical attack indicators.

**Examples:**

- Malicious IP addresses.
- Malicious domain names.
- Malware file hashes.
- Suspicious URLs.
- Email addresses associated with phishing campaigns.

**Main audience:** SOC analysts, security engineers, and security tools.

## 3. Threat Intelligence vs. Threat Hunting

These two concepts are related but have different purposes.

| Threat Intelligence                             | Threat Hunting                                      |
| ----------------------------------------------- | --------------------------------------------------- |
| Collects and analyzes information about threats | Actively searches for threats inside systems        |
| Helps understand attackers and their techniques | Helps discover hidden attackers                     |
| Provides information for security decisions     | Investigates suspicious activities                  |
| Example: Learning about a malicious IP address  | Example: Searching network logs for that IP address |

**Remember:**

- Threat Intelligence = Information about threats.
- Threat Hunting = Actively searching for threats.

## 4. Indicators of Compromise (IOCs)

**IOC (Indicator of Compromise)** is evidence or an observable indicator that suggests a system or network may have been compromised.

Threat intelligence often provides IOCs that security teams can use to identify malicious activities.

**Common examples:**

| IOC                  | Explanation                                             |
| -------------------- | ------------------------------------------------------- |
| Malicious IP Address | An IP address associated with malicious activities      |
| Malicious Domain     | A domain used for phishing or malware distribution      |
| File Hash            | A unique fingerprint used to identify a suspicious file |
| Suspicious URL       | A URL associated with malicious websites                |
| Email Address        | An email address associated with phishing campaigns     |

**Example:**

A threat intelligence report identifies `192.0.2.100` as a malicious IP address.

A security analyst searches the organization's firewall and SIEM logs to determine whether any internal computers communicated with that IP address.

_Note: This IP address is an example reserved for documentation, not a real malicious IP._

## 5. Threat Intelligence Lifecycle

The Threat Intelligence Lifecycle describes how organizations collect, analyze, and use threat information.

There are six main stages:

1. **Planning and Direction:** Identify what threat information the organization needs.
2. **Collection:** Gather information from different sources.
3. **Processing:** Organize and convert collected information into a usable format.
4. **Analysis:** Examine the information to identify threats, patterns, and risks.
5. **Dissemination:** Share useful intelligence with relevant security teams.
6. **Feedback:** Collect feedback and improve future intelligence activities.

### Example

A company wants to understand ransomware threats.

1. Planning: Determine which ransomware threats affect the company.
2. Collection: Gather reports about ransomware campaigns.
3. Processing: Organize the reports and extract useful information.
4. Analysis: Identify common attacker techniques and malicious indicators.
5. Dissemination: Share findings with the SOC team.
6. Feedback: Improve future threat intelligence collection.

## 6. Sources of Threat Intelligence

Organizations collect threat intelligence from internal and external sources.

| Source              | Explanation                                                                |
| ------------------- | -------------------------------------------------------------------------- |
| OSINT               | Publicly available information from the internet                           |
| Government Agencies | Cybersecurity alerts and threat reports                                    |
| ISACs               | Share threat information between organizations in the same industry        |
| Security Vendors    | Threat reports and malware research                                        |
| Internal Logs       | Security events collected from an organization's systems                   |
| Dark Web Monitoring | Information about stolen credentials, leaked data, and criminal activities |

### What Is OSINT?

**OSINT (Open-Source Intelligence)** is the process of collecting and analyzing publicly available information.

**Examples:**

- Public websites
- Social media
- Public threat reports
- Public databases
- Security research publications

### What Is ISAC?

**ISAC (Information Sharing and Analysis Center)** is an organization that allows businesses and organizations within a particular industry to share cybersecurity threat information.

**Example:**

A financial institution discovers a new phishing campaign targeting bank customers.

It shares information about the campaign with its industry ISAC so other financial institutions can prepare and defend against the same threat.

## 7. Tools and Platforms Used in Threat Intelligence

| Tool / Platform      | Purpose                                                   |
| -------------------- | --------------------------------------------------------- |
| VirusTotal           | Analyze suspicious files, URLs, domains, and IP addresses |
| MITRE ATT&CK         | Understand attacker tactics and techniques                |
| MISP                 | Share and manage threat intelligence                      |
| AlienVault OTX       | Share and discover threat intelligence                    |
| IBM X-Force Exchange | Research cyber threats and indicators                     |
| Recorded Future      | Collect and analyze threat intelligence                   |
| Splunk               | Search security logs using threat intelligence data       |

These tools have different purposes; some are threat intelligence platforms, while others support analysis, detection, or threat research.

## 8. Threat Intelligence in Incident Response

Threat intelligence helps security teams during different incident response activities.

| Incident Response Phase | How Threat Intelligence Helps                                         |
| ----------------------- | --------------------------------------------------------------------- |
| Preparation             | Understand potential threats and improve security defenses            |
| Detection and Analysis  | Identify malicious IPs, domains, file hashes, and attacker techniques |
| Containment             | Identify malicious infrastructure and block known indicators          |
| Eradication             | Identify malware and attacker tools                                   |
| Recovery                | Monitor for known indicators of renewed malicious activity            |
| Lessons Learned         | Update threat intelligence and improve detection capabilities         |

## 9. Important CompTIA Security+ Exam Notes

Remember these key points for SY0-701:

| Type        | Key Point                          | Remember              |
| ----------- | ---------------------------------- | --------------------- |
| Strategic   | High-level threat information      | Business decisions    |
| Tactical    | Attacker TTPs                      | How attackers operate |
| Operational | Information about specific attacks | Attack campaigns      |
| Technical   | IOCs and technical indicators      | IPs, hashes, domains  |

**Other important concepts:**

- **Threat Intelligence:** Collects and analyzes information about cyber threats.
- **IOC:** Evidence that a system may have been compromised.
- **OSINT:** Intelligence gathered from publicly available sources.
- **ISAC:** Organizations sharing cybersecurity information within an industry.
- **MITRE ATT&CK:** Knowledge base of real-world adversary tactics and techniques.
- **Threat Intelligence Lifecycle:** Planning, Collection, Processing, Analysis, Dissemination, and Feedback.

**Exam Tip:** Pay close attention to the four types of threat intelligence. CompTIA may describe a scenario and ask you to identify whether it is Strategic, Tactical, Operational, or Technical Threat Intelligence.

## 10. Test Your Knowledge

### Question 1

A company's executives receive a report about increasing ransomware attacks targeting the financial industry. The report helps management make long-term cybersecurity investment decisions.

Which type of threat intelligence is this?

A. Technical

B. Tactical

C. Strategic

D. Operational

**Answer: C. Strategic**

### Question 2

A security analyst receives information about the TTPs used by attackers, including phishing, credential theft, and lateral movement.

Which type of threat intelligence is this?

A. Tactical

B. Strategic

C. Technical

D. Operational

**Answer: A. Tactical**

### Question 3

A security team receives a list of malicious IP addresses, file hashes, and suspicious domains to update its security detection rules.

Which type of threat intelligence is this?

A. Strategic

B. Operational

C. Tactical

D. Technical

**Answer: D. Technical**

### Question 4

Which organization allows companies within the same industry to share cybersecurity threat information?

A. SIEM

B. ISAC

C. EDR

D. IDS

**Answer: B. ISAC**

### Question 5

Which of the following is the correct order of the Threat Intelligence Lifecycle?

A. Collection → Planning → Analysis → Processing → Feedback → Dissemination

B. Planning → Collection → Processing → Analysis → Dissemination → Feedback

C. Planning → Analysis → Collection → Dissemination → Processing → Feedback

D. Processing → Collection → Planning → Analysis → Feedback → Dissemination

**Answer: B. Planning → Collection → Processing → Analysis → Dissemination → Feedback**
