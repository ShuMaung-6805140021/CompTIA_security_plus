# Desired State Management (DSM)

**Desired State Management** is the practice of declaring how a system should be configured and then continuously enforcing that configuration by automatically correcting any differences (**configuration drift**) that occur over time.

In simple words:

**You define how a system SHOULD look, and an automated tool makes sure the system ALWAYS stays that way.**

## 1. How Does It Work?

There are four main steps:

1. **Define the Desired State:** An administrator specifies the correct system configuration.
2. **Monitor the Actual State:** The management tool checks the system's current configuration.
3. **Detect Configuration Drift:** The tool identifies differences between the desired state and actual state.
4. **Remediate Automatically:** The tool automatically fixes the differences to restore the desired configuration.

## 2. Practical Example

Imagine you are a system administrator managing a Windows Server.

You want your server to have the following configuration:

| Configuration    | Desired State         |
| ---------------- | --------------------- |
| Windows Firewall | Enabled               |
| Windows Defender | Enabled               |
| Guest Account    | Disabled              |
| Password Policy  | Minimum 12 characters |
| Windows Updates  | Enabled               |

Now, imagine another administrator accidentally disables Windows Firewall.

The actual state is now different from the desired state.

### Before Automatic Remediation

- **Desired State:** Firewall ON
- **Actual State:** Firewall OFF

**Configuration drift detected!**

### Automated Remediation

The management tool detects the difference and automatically corrects the configuration.

### After Automatic Remediation

- **Desired State:** Firewall ON
- **Actual State:** Firewall ON

**Configuration restored!**

The management tool automatically enables Windows Firewall again without requiring the administrator to fix it manually.

## 3. Important Terminology

| Term                | Meaning                                                             |
| ------------------- | ------------------------------------------------------------------- |
| Desired State       | How the system should be configured.                                |
| Actual State        | How the system is currently configured.                             |
| Configuration Drift | Differences between desired and actual configurations.              |
| Remediation         | Correcting the configuration to restore the desired state.          |
| Enforcement         | Continuously ensuring the system follows the desired configuration. |

## 4. Tools That Support Desired State Management

Some examples include:

| Tool           | Purpose                                                                    |
| -------------- | -------------------------------------------------------------------------- |
| Ansible        | Automates system configuration and enforcement.                            |
| Puppet         | Manages and enforces system configurations.                                |
| Chef           | Automates infrastructure configuration.                                    |
| PowerShell DSC | Defines and enforces Windows system configurations.                        |
| Kubernetes     | Uses declarative desired-state reconciliation to manage cluster resources. |

For example, **PowerShell Desired State Configuration (DSC)** allows administrators to define how Windows servers should be configured and maintain that configuration automatically.

## 5. Desired State Management vs. Traditional Manual Configuration

| Traditional Configuration                       | Desired State Management                                   |
| ----------------------------------------------- | ---------------------------------------------------------- |
| Administrator manually configures systems.      | Administrator defines the desired configuration.           |
| Changes must be checked manually.               | Tools continuously or periodically monitor configurations. |
| Configuration differences may remain unnoticed. | Configuration drift can be detected.                       |
| Administrator manually fixes problems.          | Automated remediation can fix problems.                    |

## 6.

Remember these key points:

- **Desired State:** How a system should look.
- **Actual State:** How a system currently looks.
- **Configuration Drift:** When actual configuration differs from desired configuration.
- **Automated Remediation:** Automatically correcting configuration drift.

### Example Exam Question

A company wants to ensure that all its servers maintain the same security configurations. If an administrator accidentally disables the firewall, an automated tool should detect the change and re-enable it automatically.

### Easy Way to Remember

**Desired State Management = Define → Monitor → Detect Drift → Automatically Remediate**

The main goal is to maintain **configuration consistency, security, and compliance** across systems.

Add a brief key takeaway sectionClarify continuous versus periodic enforcement
