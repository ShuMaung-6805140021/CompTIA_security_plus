## How configuration Drift Happens

- Real-word configuration changes
- Developer disables a firewall rule for testing
- Patch installs a new service with default settings
- Administrator manually edits a configuration file
- Changes are not documented

# Configuration Drift

**Configuration drift** occurs when a system's actual configuration gradually becomes different from its originally defined or desired configuration.

In simple words:

**Configuration drift = When a system's settings change from how they are supposed to be configured.**

## 1. Practical Example

Imagine you are a system administrator managing a Windows Server.

Your desired configuration is:

| Configuration    | Desired State |
| ---------------- | ------------- |
| Windows Firewall | Enabled       |
| Windows Defender | Enabled       |
| Guest Account    | Disabled      |
| Windows Updates  | Enabled       |

One day, another administrator accidentally disables Windows Firewall.

Now your configurations look like this:

| Configuration    | Desired State | Actual State |
| ---------------- | ------------- | ------------ |
| Windows Firewall | Enabled       | **Disabled** |
| Windows Defender | Enabled       | Enabled      |
| Guest Account    | Disabled      | Disabled     |
| Windows Updates  | Enabled       | Enabled      |

**Configuration drift detected!**

The actual configuration no longer matches the desired configuration.

That difference is called **configuration drift**.

## 2. What Causes Configuration Drift?

Some common causes include:

1. **Human Error:** An administrator accidentally changes system settings.
2. **Unauthorized Changes:** Someone modifies configurations without approval.
3. **Software Updates:** Updates change certain system configurations.
4. **Manual Modifications:** Administrators make temporary changes but forget to restore the original settings.
5. **Inconsistent Configurations:** Different administrators configure servers differently.

## 3. How Can We Prevent Configuration Drift?

We can use **Desired State Management (DSM)**.

The process:

1. Define the desired configuration.
2. Monitor the actual configuration.
3. Detect configuration drift.
4. Automatically remediate the differences.

For example, if Windows Firewall is accidentally disabled, an automated management tool can detect the change and enable it again.

## 4. Important Differences for Security+

| Term                | Meaning                                                       |
| ------------------- | ------------------------------------------------------------- |
| Desired State       | How the system should be configured.                          |
| Actual State        | How the system is currently configured.                       |
| Configuration Drift | When actual configuration differs from desired configuration. |
| Remediation         | Fixing the configuration drift.                               |

## Easy Way to Remember

Imagine you set your phone to Dark Mode, but one day it changes to Light Mode without you intending it.

That change is similar to configuration drift.

**Security+ Takeaway:** Configuration drift is an unwanted or unexpected difference between a system's desired configuration and its actual configuration.

## desired state management tools

- Ansible
- Puppet
- Chef
- Terraform
