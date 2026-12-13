# Guardrails in Cybersecurity Automation – Step-by-Step Explanation

## 1. What are Guardrails?

**Guardrails** are rules, restrictions, and safety controls that prevent automated systems from performing dangerous, incorrect, or unauthorized actions.

In cybersecurity automation, tools such as SIEM, EDR, and SOAR can automatically investigate security alerts and respond to threats.

However, automation can sometimes make mistakes.

For example:

- It might incorrectly identify a legitimate login as malicious.
- It might disable the wrong employee account.
- It might isolate an important production server.
- It might delete a legitimate file.

**Guardrails help prevent these unwanted actions by defining what automation is allowed and not allowed to do.**

Think of guardrails as safety boundaries around an automated system.

Just like road guardrails help prevent vehicles from leaving the road, cybersecurity guardrails help prevent automated workflows from taking unsafe actions.

---

## 2. Real-World SOC Example: Suspicious Login

Imagine you work as a SOC analyst in a company.

An employee's account suddenly logs in from an unusual country.

For example:

- Employee's normal location: Bangkok, Thailand.
- New login location: London, United Kingdom.
- The login occurs at an unusual time.

The SIEM detects this activity and generates a security alert.

The organization uses SOAR to automatically investigate and respond.

Let's understand how guardrails work step by step.

---

## 3. Step-by-Step: How Guardrails Work

### Suspicious Login Response Workflow

### Step 1: Detect Suspicious Activity

SIEM detects a login from an unusual location and generates an alert.

**Purpose:** Identify potentially suspicious activity.

### Step 2: SOAR Receives the Alert

SOAR receives the alert and starts an automated investigation playbook.

It collects:

- Username.
- Login location.
- Login timestamp.
- Source IP address.
- Previous login history.

### Step 3: Check the Security Conditions

SOAR checks whether the login is suspicious.

For example:

- Is the IP address associated with malicious activity?
- Is the location unusual for this employee?
- Was there an unusual number of failed login attempts?
- Does the login match other suspicious activity?

### Step 4: Apply Guardrails

Before taking action, the automation checks its predefined restrictions.

Example guardrails:

- Do not disable an account based on location alone.
- Do not disable privileged administrator accounts automatically.
- Require SOC analyst approval before disabling an account.
- Do not perform actions outside the approved response policy.

**Purpose:** Prevent unsafe or unauthorized automated actions.

### Step 5: Decide What Action Is Allowed

Depending on the investigation results, SOAR can:

- Generate a security alert.
- Notify the SOC analyst.
- Create an incident ticket.
- Request additional authentication.
- Recommend temporarily disabling the account.

Actions requiring approval must wait for an authorized analyst.

### Step 6: Human Approval (If Required)

The SOC analyst reviews the evidence.

- If the login is confirmed as malicious, the analyst approves the account restriction.
- If the login is legitimate, the analyst can reject the proposed action.

### Step 7: Execute and Record the Action

SOAR performs the approved action and records:

- What action was performed.
- When it happened.
- Which account was affected.
- Which analyst approved it.
- Why the action was taken.

This creates an **audit trail**.

**Important:** Automation can investigate suspicious activity, but guardrails control which actions it can perform independently and which actions require human approval.

---

## 4. Examples of Common Guardrails

| Guardrail             | Purpose                                      | Example                                                                             |
| --------------------- | -------------------------------------------- | ----------------------------------------------------------------------------------- |
| Approval Requirements | Prevent risky actions without authorization. | Require analyst approval before disabling an account.                               |
| Access Restrictions   | Limit what automation can access.            | SOAR can isolate endpoints but cannot modify payroll records.                       |
| Action Restrictions   | Prevent dangerous automated actions.         | Do not automatically delete files from production servers.                          |
| Confidence Thresholds | Prevent actions based on weak evidence.      | Isolate an endpoint only when multiple indicators support a high-confidence threat. |
| Rate Limits           | Prevent excessive automated actions.         | Limit how many accounts can be disabled in a short period.                          |
| Logging and Auditing  | Record automated activities.                 | Record every action performed by a SOAR playbook.                                   |
| Emergency Stop        | Allow automation to be stopped.              | Disable a malfunctioning playbook immediately.                                      |

---

## 5. What Happens Without Guardrails?

Imagine an organization has an automated security response system.

A mistake in its detection logic causes legitimate employee logins to be classified as malicious.

### Without Guardrails

1. SIEM detects an unusual login.
2. SOAR incorrectly classifies it as malicious.
3. SOAR automatically disables the employee's account.
4. The employee cannot access company systems.
5. Business operations are interrupted.

### With Guardrails

1. SIEM detects an unusual login.
2. SOAR investigates the login.
3. Guardrails prevent automatic account disabling based on location alone.
4. SOAR sends the investigation to a SOC analyst.
5. The analyst verifies the activity before approving any account restriction.

**Result:** Guardrails reduce the risk of incorrect automated actions and unnecessary business disruption.

---

## 6. Guardrails vs. Automation Logic

These two concepts are related, but they are different.

| Automation Logic                                      | Guardrails                                           |
| ----------------------------------------------------- | ---------------------------------------------------- |
| Defines how automation makes decisions.               | Defines the safety boundaries for those decisions.   |
| Determines what should happen.                        | Determines what is allowed to happen.                |
| Example: If a login is suspicious, generate an alert. | Example: Do not disable an account without approval. |

Think of it this way:

- **Automation Logic:** What should the system do?
- **Guardrails:** What must the system avoid doing, and what restrictions must it follow?

---

## 7. Key Points for CompTIA Security+

Remember these points:

- Guardrails are rules, restrictions, and safety controls for automation.
- They prevent unauthorized or dangerous automated actions.
- They can require human approval before sensitive actions.
- They limit the permissions and actions available to automated systems.
- They help reduce false-positive impact and accidental disruption.
- Logging and auditing help organizations review automated actions.
- Guardrails are especially important when SOAR performs automated incident response.

### Exam-Style Definition

> Guardrails are predefined rules, restrictions, and safety controls that limit automated systems to authorized and appropriate actions, reducing the risk of incorrect, dangerous, or unauthorized outcomes.

---

**Guardrails = Safety boundaries for cybersecurity automation.**
