# Enforcing Baselines in Cybersecurity Automation

## 1. What does Enforcing Baselines mean?

**Enforcing Baselines** means using automation to ensure that computers, servers, networks, and applications consistently follow predefined security configurations and organizational security standards.

Let's break down the terminology.

- **Baseline:** A predefined set of minimum security requirements that systems should follow.
- **Enforcing:** Making sure systems follow those requirements and correcting violations when necessary.

In simple English:

> Enforcing baselines means automatically checking whether systems follow the organization's security rules and ensuring that they remain properly configured.

---

## 2. What is a Security Baseline?

Imagine you work as a system administrator in a company.

Your company has 100 Windows computers used by employees.

The IT department establishes security requirements that every computer must follow.

For example:

| Security Requirement | Expected Configuration  |
| -------------------- | ----------------------- |
| Windows Firewall     | Enabled                 |
| Windows Defender     | Enabled                 |
| Automatic Updates    | Enabled                 |
| Password Policy      | Minimum 14 characters   |
| Guest Account        | Disabled                |
| Unnecessary Services | Disabled                |
| Screen Lock          | Enabled after 5 minutes |

These requirements form the organization's **security baseline**.

The purpose is to ensure that every computer follows a consistent security configuration.

### Example: Company Windows Security Baseline

- Windows Firewall: Required ON
- Windows Defender: Required ON
- Automatic Updates: Required ON
- Guest Account: Required OFF
- Screen Lock: Required after 5 minutes

Every company computer should follow these requirements.

However, employees or administrators might accidentally change security settings.

For example:

- An employee disables Windows Firewall.
- An administrator forgets to enable automatic updates.
- Someone enables an unnecessary service.

These situations create security misconfigurations.

This is where automation becomes useful.

---

## 3. How Does Automation Enforce Security Baselines?

Imagine a company has 100 Windows computers.

Checking every computer manually would take considerable time.

Instead, the company uses automation to check and enforce its security baseline.

### Five-Step Process

1. **Define Security Baseline:** Establish required security configurations.
2. **Monitor Computer Configurations:** Automatically check computers against the baseline.
3. **Detect Misconfigurations:** Identify settings that violate security requirements.
4. **Automatically Correct Violations:** Restore required configurations when authorized.
5. **Verify Compliance:** Check that systems now follow the baseline.

Let's understand each step.

### Step 1: Define Security Baseline

The organization establishes security requirements.

For example:

```text
Windows Security Baseline

1. Windows Firewall = Enabled
2. Windows Defender = Enabled
3. Automatic Updates = Enabled
4. Guest Account = Disabled
5. Screen Lock = 5 minutes
```

These become the expected configurations.

### Step 2: Monitor Computer Configurations

An automated configuration management tool periodically checks the computers.

For example:

```text
FIN-LAPTOP-01
HR-LAPTOP-02
IT-LAPTOP-03
FIN-LAPTOP-04
```

It checks whether each computer follows the security baseline.

### Step 3: Detect Misconfigurations

Imagine the monitoring system discovers:

| Computer      | Firewall | Baseline Status |
| ------------- | -------- | --------------- |
| FIN-LAPTOP-01 | Enabled  | Compliant       |
| HR-LAPTOP-02  | Disabled | Non-compliant   |
| IT-LAPTOP-03  | Enabled  | Compliant       |
| FIN-LAPTOP-04 | Disabled | Non-compliant   |

The automation identifies two computers that violate the security baseline.

**What is the problem?**

A disabled firewall can expose a computer to unwanted network connections and increase its attack surface.

### Step 4: Automatically Correct Violations

The organization configures its automation to enable Windows Firewall whenever it detects that the firewall is disabled.

For example, a PowerShell command can enable Windows Firewall:

```powershell
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True
```

The automation executes the command on the non-compliant computers.

Now:

```text
HR-LAPTOP-02 → Firewall Enabled
FIN-LAPTOP-04 → Firewall Enabled
```

The computers return to the required configuration.

**Important:** Automatic correction should be authorized and tested. Some configuration changes require investigation or approval before enforcement.

### Step 5: Verify Compliance

Finally, the automation checks the computers again.

| Computer      | Firewall | Final Status |
| ------------- | -------- | ------------ |
| FIN-LAPTOP-01 | Enabled  | Compliant    |
| HR-LAPTOP-02  | Enabled  | Compliant    |
| IT-LAPTOP-03  | Enabled  | Compliant    |
| FIN-LAPTOP-04 | Enabled  | Compliant    |

**Result: All computers are compliant.**

The organization has successfully enforced its security baseline.

---

## 4. Real-World Tools Used to Enforce Security Baselines

Several tools help organizations automatically configure, monitor, and enforce security requirements.

### 1. Microsoft Intune

Used to manage devices and enforce security configurations.

Example: Automatically require device encryption, screen locks, and compliant security settings.

### 2. Group Policy (GPO)

Used in Windows domain environments to apply centralized security configurations.

Example: Enforce password policies and disable guest accounts across domain computers.

### 3. Ansible

Used to automate configuration management across multiple systems.

Example: Automatically configure firewall rules and install required security updates on Linux servers.

### 4. Microsoft Security Compliance Toolkit

Provides tools and recommended security configuration baselines for Windows.

Example: Apply Microsoft's recommended Windows security configurations.

### 5. Tenable

Helps identify vulnerabilities and assess configuration compliance.

Example: Identify systems that do not meet specified security configuration requirements.

---

## 5. Security Baselines vs. Compliance

These concepts are related but different.

| Security Baseline                             | Compliance                                                            |
| --------------------------------------------- | --------------------------------------------------------------------- |
| Defines the required security configurations. | Measures whether an organization follows required rules or standards. |
| Focuses on how systems should be configured.  | Focuses on whether requirements are being met.                        |
| Example: Windows Firewall must be enabled.    | Example: 98% of company computers have Windows Firewall enabled.      |

A security baseline can help an organization achieve compliance with frameworks and standards such as:

- CIS Benchmarks
- NIST security guidance
- ISO/IEC 27001 requirements

**Remember:** A baseline is a configuration reference; compliance is the assessment of whether applicable requirements are satisfied.

---

## 6. Why Is Enforcing Baselines Important?

There are five major benefits:

1. **Consistency:** All systems follow standardized security configurations.
2. **Reduced Misconfigurations:** Prevents insecure settings from remaining unnoticed.
3. **Improved Security:** Reduces the attack surface by enforcing secure configurations.
4. **Time Saving:** Administrators do not need to manually configure every computer.
5. **Compliance:** Helps organizations meet security requirements and demonstrate compliance.

---

## 7. Key Points for CompTIA Security+

Remember these points:

- A security baseline is a predefined set of minimum security configurations.
- Enforcing baselines ensures systems follow organizational security requirements.
- Automation can detect and correct configuration deviations.
- Group Policy, Microsoft Intune, and Ansible are examples of tools used for configuration enforcement.
- Common baseline requirements include firewall settings, password policies, encryption, updates, and account restrictions.

### Exam-Style Definition

> Enforcing baselines in cybersecurity automation means automatically applying, monitoring, and maintaining predefined security configurations across systems to ensure consistent security and compliance with organizational requirements.

---

## Study Tip

For CompTIA Security+, remember this simple distinction:

- **Baseline:** What security settings should a system have?
- **Enforcement:** How do we make sure the system follows those settings?
- **Compliance:** Does the system actually meet the required security standards?

This distinction is particularly important when studying security configuration management and automation.
