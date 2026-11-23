# Adjust Thresholds

**Adjust Thresholds** means changing the minimum or maximum limit that must be reached before a system triggers an alert or performs an action.

In cybersecurity, it means configuring how much suspicious activity is required before a SIEM generates an alert.

### 1. Example: Failed Login Attempts

Imagine a SIEM monitors failed login attempts.

| Threshold         | SIEM Behavior                        |
| ----------------- | ------------------------------------ |
| 1 failed attempt  | Generates an alert after 1 failure.  |
| 3 failed attempts | Generates an alert after 3 failures. |
| 5 failed attempts | Generates an alert after 5 failures. |

If the administrator changes the threshold from **1 to 5 failed login attempts**, the SIEM will no longer generate an alert for every single failed login attempt.

Instead, it generates an alert when 5 failed attempts occur (assuming the rule's time window is also satisfied).

### 2. Why Adjust Thresholds?

- Reduce unnecessary alerts.
- Reduce false positives.
- Prevent alert fatigue.
- Identify suspicious activities more effectively.

### 3. Easy Way to Remember

**Adjust Thresholds = Change the limit that triggers an alert.**

**CompTIA Security+ Keyword:** Alert Tuning.
