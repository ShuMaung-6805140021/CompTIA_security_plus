# Add Context and Conditions

**Add Context and Conditions** means adding extra information and specific requirements to a security detection rule so the system can determine whether an activity is genuinely suspicious.

In cybersecurity, instead of generating an alert based on one event alone, a SIEM considers additional information before triggering an alert.

### 1. Example: Failed Login Attempts

Imagine a SIEM detects 5 failed login attempts.

Instead of immediately generating an alert, the SIEM checks additional context:

- **Source IP:** Are the login attempts coming from an unusual IP address?
- **Location:** Are the attempts coming from an unexpected country?
- **Time:** Are the attempts happening outside normal working hours?
- **User Account:** Is the targeted account an administrator account?

The SIEM uses this additional information to determine the potential risk.

### 2. Example of Adding Conditions

| Condition                                                                     | Possible SIEM Behavior             |
| ----------------------------------------------------------------------------- | ---------------------------------- |
| 5 failed login attempts                                                       | Generates a medium-priority alert. |
| 5 failed attempts from an unfamiliar IP                                       | Generates a high-priority alert.   |
| 5 failed attempts against an administrator account from an unfamiliar country | Generates a critical alert.        |

_These are illustrative detection rules; actual severity depends on the organization's configuration._

### 3. Why Add Context and Conditions?

- Reduce false positives.
- Improve detection accuracy.
- Identify suspicious activities more effectively.
- Prioritize high-risk security events.
- Help analysts investigate incidents faster.

### 4. Easy Way to Remember

**Add Context and Conditions = Give the SIEM more information and requirements before generating an alert.**

**CompTIA Security+ Keyword:** Alert Tuning.
