# UEBA (User and Entity Behavior Analytics)

**UEBA (User and Entity Behavior Analytics)** is a cybersecurity technology that analyzes the behavior of users and devices to identify unusual activities that may indicate security threats.

In simple words:

**UEBA = Monitoring how users and devices normally behave and identifying suspicious changes in their behavior.**

UEBA doesn't just monitor human users. It also monitors entities such as:

- Computers
- Servers
- Applications
- Network devices
- Service accounts

## 1. How Does UEBA Work?

UEBA platforms build behavioral profiles of every user and device in an environment and continuously score their activities for risk.

Let's understand this step by step.

### Step 1: Build Behavioral Profiles

UEBA collects historical information about users and devices to understand their normal behavior.

**Example:**

An employee normally:

- Logs in between 8 AM and 9 AM.
- Accesses files related to their department.
- Connects from Bangkok.
- Downloads around 200 MB of data daily.

UEBA learns these normal patterns and creates a behavioral profile.

### Step 2: Monitor Activities

UEBA continuously monitors user and device activities.

For example:

- Login locations
- Login times
- File access
- Data transfers
- Network connections

### Step 3: Detect Unusual Behavior

UEBA compares current activities against established behavioral profiles.

Imagine the employee suddenly:

- Logs in at 3 AM.
- Connects from another country.
- Downloads 20 GB of confidential company data.
- Accesses files from other departments.

These activities are significantly different from the employee's normal behavior.

**Potential security threat detected!**

### Step 4: Assign a Risk Score

UEBA evaluates suspicious activities and assigns a risk score.

For example:

| Activity                               | Risk Level |
| -------------------------------------- | ---------- |
| Normal login during working hours      | Low        |
| Login at an unusual time               | Medium     |
| Login from an unfamiliar country       | High       |
| Downloading 20 GB of confidential data | High       |

The more suspicious the behavior, the higher the potential risk score.

_Note: Actual scoring methods depend on the UEBA platform._

### Step 5: Trigger Automated Responses

UEBA can trigger several response options when suspicious activities are detected.

## 2. Automated Response Options

### 1. Require Additional Authentication

The system asks the user to verify their identity again, such as through MFA (Multi-Factor Authentication).

**Example:** An employee logs in from an unfamiliar country. The system requests an additional authentication step.

### 2. Alert an Analyst

The system sends an alert to the SOC team so a security analyst can investigate.

**Example:** UEBA detects an employee downloading an unusually large amount of confidential data.

### 3. Temporarily Disable the Account

The system temporarily disables an account when suspicious behavior presents a significant risk.

**Example:** UEBA detects that an employee's account may have been compromised and temporarily disables it to prevent further unauthorized access.

## 3. UEBA vs. Traditional Anomaly Detection

| Comparison          | Traditional Anomaly Detection             | UEBA                                           |
| ------------------- | ----------------------------------------- | ---------------------------------------------- |
| Focus               | Identifies unusual activities.            | Analyzes user and entity behavior.             |
| Monitoring          | Systems, networks, and other activities.  | Users, devices, and other entities.            |
| Behavioral Profiles | May or may not use them.                  | Builds behavioral profiles.                    |
| Risk Scoring        | Depends on the solution.                  | Commonly scores activities for risk.           |
| Example             | Detecting unusually high network traffic. | Detecting an employee accessing unusual files. |

## 4. Relationship Between UEBA, Machine Learning, and SIEM

These technologies often work together.

### Data Sources

User activity, login records, network traffic, and system logs.

↓

### UEBA

Builds behavioral profiles and analyzes risk.

↓

### Machine Learning

Can identify patterns and unusual behavior.

↓

### SIEM

Correlates security events and generates alerts.

↓

### SOC Analyst

Investigates and responds to suspicious activities.

**Important:** This is a simplified conceptual relationship. UEBA is often integrated directly into modern SIEM platforms rather than operating as a completely separate system.

## 5. UEBA in Modern SIEM Platforms

UEBA is built into many modern SIEMs and identity platforms.

Examples include:

- **Microsoft Sentinel:** Provides behavioral analytics capabilities for identifying suspicious user and entity activities.
- **Splunk Enterprise Security:** Supports risk-based alerting and behavioral analytics through its security analytics capabilities.
- **Exabeam:** Provides UEBA and user behavior analytics capabilities.

## 6. CompTIA Security+ Exam Tips

Remember these important concepts:

| Term               | Meaning                                                             |
| ------------------ | ------------------------------------------------------------------- |
| UEBA               | User and Entity Behavior Analytics.                                 |
| Behavioral Profile | A representation of normal user or device behavior.                 |
| Risk Score         | A score representing the potential risk of an activity or entity.   |
| Anomaly            | An activity that deviates from normal behavior.                     |
| Automated Response | An action taken automatically when suspicious activity is detected. |
| Insider Threat     | A threat originating from someone with authorized access.           |

### Example Exam Question

A company implements a security platform that creates behavioral profiles for employees and devices. It continuously analyzes their activities and assigns risk scores. When suspicious behavior is detected, the platform can require additional authentication or temporarily disable an account.

Which technology is being used?

A. Firewall

B. UEBA

C. Data Loss Prevention

D. Network Segmentation

**Correct Answer: B. UEBA**

## 7. Easy Way to Remember

**UEBA = Profile → Monitor → Detect → Score → Respond**

- **Profile:** Learn normal user and device behavior.
- **Monitor:** Continuously observe activities.
- **Detect:** Identify unusual behavior.
- **Score:** Assign risk scores.
- **Respond:** Require MFA, alert analysts, or disable accounts.

### Security+ Takeaway

UEBA focuses on understanding normal user and entity behavior to identify suspicious activities that may indicate compromised accounts, insider threats, or other security incidents.

For a future SOC Analyst, UEBA is especially useful for detecting compromised accounts and insider threats that traditional rule-based detection might miss.
