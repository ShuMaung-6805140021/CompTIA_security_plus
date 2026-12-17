# Drift Remediation

**Drift Remediation** is closely related to Configuration Drift and Desired State Management (DSM).

## 1. What is Drift Remediation?

**Drift Remediation** is the process of identifying and correcting configuration drift to bring a system back to its desired state.

In simple words:

**Drift Remediation = Fixing the differences between the actual configuration and the desired configuration.**

Remember:

- **Configuration Drift** = Something is configured incorrectly.
- **Drift Remediation** = Fixing that incorrect configuration.

## 2. What Causes Configuration Drift?

There are three main causes:

### 1. Manual Changes

An administrator manually changes system settings, causing the actual configuration to become different from the desired configuration.

**Example:**

Your company requires Windows Firewall to always be enabled.

An administrator accidentally disables Windows Firewall while troubleshooting a network problem.

Now, the actual state does not match the desired state.

### 2. Failed Updates

Software updates or security patches fail to install correctly, leaving systems in an outdated or unexpected configuration.

**Example:**

Your company requires all Windows servers to have the latest security patches.

However, a Windows Update installation fails.

The server remains outdated and no longer meets the desired configuration.

### 3. Attackers Trying to Weaken Security Posture and Defenses

Attackers intentionally modify system configurations to weaken security defenses.

**Example:**

An attacker gains unauthorized administrative access to a Windows Server and:

- Disables Windows Firewall.
- Disables Windows Defender.
- Weakens password policies.
- Disables security monitoring.

These changes create configuration drift and make the system less secure.

## 3. How Does Drift Remediation Work?

Imagine your desired configuration is:

| Configuration    | Desired State | Actual State |
| ---------------- | ------------- | ------------ |
| Windows Firewall | Enabled       | Disabled     |
| Windows Defender | Enabled       | Disabled     |
| Guest Account    | Disabled      | Disabled     |
| Windows Updates  | Enabled       | Enabled      |

The management tool detects that two configurations do not match.

### Drift Remediation Process

**Step 1: Detect Configuration Drift**

The system identifies differences between desired and actual configurations.

**Step 2: Investigate the Changes**

Determine whether the changes were accidental, caused by failed updates, or malicious.

**Step 3: Remediate the Drift**

Restore the required configuration and address the underlying issue.

**Step 4: Verify the Desired State**

Check that actual configurations match the desired configurations again.

**Important Security Note:**

If an attacker caused the drift, simply re-enabling the firewall is not enough. Security teams must also investigate the compromise and remove the attacker's access.

## 4. Important Differences for Security+

| Term                     | Meaning                                                              |
| ------------------------ | -------------------------------------------------------------------- |
| Configuration Drift      | Actual configuration no longer matches desired configuration.        |
| Drift Remediation        | Correcting the configuration drift.                                  |
| Desired State Management | Defining and enforcing the desired configuration.                    |
| Configuration Monitoring | Checking whether actual configurations match desired configurations. |

## 5.

Remember these scenarios:

| Exam Scenario                                                 | Correct Concept               |
| ------------------------------------------------------------- | ----------------------------- |
| An administrator accidentally disables a firewall.            | Configuration Drift           |
| A security tool automatically re-enables the firewall.        | Drift Remediation             |
| An organization defines how all servers should be configured. | Desired State Management      |
| An attacker disables security controls.                       | Malicious Configuration Drift |
| A security tool checks whether configurations have changed.   | Configuration Monitoring      |

### Easy Way to Remember

- **Drift:** Something changed.
- **Detection:** Find what changed.
- **Remediation:** Fix what changed.
- **Desired State Management:** Make sure the system stays correctly configured.

###

Understand the difference between **Configuration Drift** and **Drift Remediation** particularly well.

Exam questions may describe a situation and ask whether the organization is detecting a configuration problem or actually correcting it.
