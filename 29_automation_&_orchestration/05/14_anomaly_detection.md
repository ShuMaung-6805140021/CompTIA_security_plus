# Anomaly Detection

**Anomaly Detection** is the practice of identifying unusual activities or deviations from normal behavior in a system, network, or environment.

In simple words:

**Anomaly Detection = Identifying something unusual that does not follow the normal pattern of behavior.**

It is one of the most important capabilities in modern Security Operations (SecOps) because unusual activities may indicate cyberattacks, security threats, or system problems.

## 1. How Does Anomaly Detection Work?

Anomaly detection works by:

1. **Establishing a Baseline:** Learning what normal behavior looks like.
2. **Monitoring Activities:** Continuously observing system, network, and user activities.
3. **Identifying Deviations:** Detecting activities that differ from normal behavior.
4. **Generating Alerts:** Notifying security teams about suspicious activities.
5. **Investigating Anomalies:** Determining whether the activity is malicious or legitimate.

## 2. Practical Examples

### Example 1: Unusual Login Activity

Imagine an employee normally logs into their company account from Bangkok during working hours.

One day, the account suddenly logs in from another country at 3 AM.

This unusual activity may indicate a compromised account.

**Potential Anomaly Detected!**

### Example 2: Unusual Network Traffic

A company server normally sends and receives around 100 MB of network traffic per hour.

Suddenly, it starts sending 10 GB of data to an unfamiliar external IP address.

This unusual behavior could indicate **data exfiltration**.

### Example 3: Unusual User Behavior

An employee normally accesses documents related to their department.

Suddenly, the employee starts downloading thousands of confidential files from different departments.

This could indicate insider threats or a compromised account.

## 3. Anomaly Detection vs. Normal Behavior

| Normal Behavior                             | Anomalous Behavior                                       |
| ------------------------------------------- | -------------------------------------------------------- |
| Employee logs in during working hours.      | Employee logs in at an unusual time.                     |
| Server sends normal amounts of traffic.     | Server suddenly sends unusually large amounts of data.   |
| User accesses files required for their job. | User accesses thousands of unrelated confidential files. |
| Normal number of login attempts.            | Hundreds of failed login attempts.                       |

## 4. Tools Used for Anomaly Detection

| Tool | Purpose                                                                |
| ---- | ---------------------------------------------------------------------- |
| SIEM | Collects and analyzes security logs to identify suspicious activities. |
| EDR  | Detects unusual behavior on endpoints.                                 |
| IDS  | Monitors network traffic for suspicious activities.                    |
| UEBA | Analyzes user and entity behavior to identify unusual patterns.        |
| NDR  | Detects suspicious behavior and anomalies in network traffic.          |

**UEBA (User and Entity Behavior Analytics)** is particularly important because it analyzes normal user and device behavior to identify deviations that may indicate security threats.

## 5.

Remember these key points:

- **Baseline:** A reference point representing normal behavior.
- **Anomaly:** Something unusual that deviates from normal behavior.
- **Anomaly Detection:** Identifying unusual activities.
- **False Positive:** Normal activity incorrectly identified as suspicious.
- **False Negative:** Malicious activity that goes undetected.

### Example Exam Question

A company's security team notices that an employee who normally accesses company resources during business hours suddenly logs in at midnight from an unfamiliar country.

Which security capability would help identify this unusual behavior?

A. Data encryption

B. Anomaly Detection

C. Load balancing

D. Data backup

**Correct Answer: B. Anomaly Detection**

## Easy Way to Remember

**Anomaly Detection = Establish Normal Behavior → Monitor Activities → Identify Unusual Behavior → Investigate.**

**Important Security+ Takeaway:** An anomaly does not automatically mean an attack is happening. It is an unusual event that requires investigation.
