# What Is Offboarding in Cybersecurity?

This image explains **Offboarding**, which is the third and final major stage of the user identity lifecycle in IGA (Identity Governance and Administration).

The main idea is:

**When an employee leaves an organization, the company must deactivate their accounts, revoke their access, and complete the necessary security cleanup to prevent unauthorized access.**

This is extremely important in cybersecurity because former employees should not retain access to company systems after leaving.

Let's understand it step by step.

## 1. What Is Offboarding?

**Offboarding** is the process of removing an employee's access to company systems and completing the necessary account and security cleanup when they leave an organization.

In simple terms:

- Onboarding = Give employees access.
- Changes = Modify employee access.
- Offboarding = Remove employee access.

For example, imagine John works as a SOC Analyst and decides to leave the company.

He previously had access to:

- Windows Active Directory
- Microsoft 365
- Splunk SIEM
- VPN
- ServiceNow
- Internal company applications

When John leaves, the company must ensure that his access is revoked.

## 2. What Happens During Offboarding?

There are several important activities.

### 1. Deactivate User Accounts

The first step is disabling the employee's accounts.

For example:

| System                | Offboarding action                |
| --------------------- | --------------------------------- |
| Active Directory      | Disable John's account            |
| Microsoft 365         | Revoke access and disable sign-in |
| Splunk SIEM           | Remove or disable his account     |
| VPN                   | Revoke remote access              |
| ServiceNow            | Disable his account               |
| Internal applications | Remove access                     |

**Why?**

Imagine John leaves the company but his VPN account remains active.

He might still be able to connect to the company's internal network using his old credentials.

This creates a security risk.

### 2. Revoke Access and Permissions

Deactivating accounts is important, but organizations must also revoke associated permissions, sessions, tokens, and access credentials where applicable.

For example:

- Revoke VPN access.
- Revoke active login sessions.
- Revoke application access tokens.
- Remove group memberships.
- Remove privileged access.
- Revoke access to shared resources.

**Important:** Disabling one account does not automatically guarantee that every other account, session, or credential has been disabled.

Organizations must check all connected systems.

### 3. Recover Company Assets

When an employee leaves, the company may need to recover company-owned equipment.

Examples:

- Laptop
- Smartphone
- Security access card
- Hardware security keys
- Company documents
- Other company equipment

This helps prevent unauthorized physical or digital access.

### 4. Complete Security Cleanup

Organizations may also need to:

- Transfer ownership of company files.
- Preserve business emails and records according to policy.
- Remove access to shared folders.
- Review privileged accounts.
- Document account deactivation.
- Maintain audit logs.

This ensures that the employee's departure does not create security or operational problems.

## 3. Real-World Example: John Leaves the Company

Imagine John works as a SOC Analyst.

He decides to resign, and his last working day is December 20.

Let's see how offboarding works.

### Offboarding Workflow

**Step 1: HR Records Employee Departure**

HR updates John's employment status and departure date.

**Step 2: IGA Receives Departure Event**

IGA identifies that John is leaving the organization.

**Step 3: Deprovisioning Begins**

Connected systems receive instructions to disable accounts and revoke access.

The systems include:

- Active Directory — Access revoked.
- Microsoft 365 — Access revoked.
- Splunk SIEM — Access revoked.
- VPN — Access revoked.
- ServiceNow — Access revoked.
- Other applications — Access revoked.

**Offboarding completed:**

John no longer has authorized access to company systems.

## 4. Why Should Accounts Be Deactivated Promptly?

Your image emphasizes this point:

"When an employee leaves, every account they had needs to be deactivated promptly, and ideally on the same day as their departure."

Let's understand why.

Imagine John leaves the company on December 20.

However, his accounts remain active until December 30.

During those 10 days:

- His VPN account may still work.
- His company email may still be accessible.
- His cloud applications may still accept his credentials.
- His old permissions may still be available.

This creates an opportunity for unauthorized access.

**Best practice:** Access should be revoked at the appropriate time according to the employee's departure and organizational security policy, usually no later than their effective departure time.

For sensitive departures, access may need to be disabled immediately.

## 5. What Is Deprovisioning?

This is an important term related to offboarding.

**Deprovisioning** is the process of disabling or removing user accounts, permissions, and access when they are no longer required.

For example:

- Provisioning = Create John's account.
- Modification = Update John's permissions.
- Deprovisioning = Disable John's account and revoke access.

| Activity       | Purpose       |
| -------------- | ------------- |
| Provisioning   | Grant access  |
| Modification   | Update access |
| Deprovisioning | Remove access |

**Important:** Offboarding is the overall employee departure process. Deprovisioning is the identity and access removal part of that process.

## 6. How Does IGA Help With Offboarding?

IGA can automate many offboarding activities.

For example:

1. HR marks John as a departing employee.
2. IGA receives the employee departure event.
3. IGA identifies John's accounts across connected systems.
4. Deprovisioning workflows are triggered.
5. Accounts are disabled and permissions revoked.
6. The system records the actions for auditing.

This reduces the chance that administrators forget to disable an account.

However, some activities, such as collecting laptops or transferring file ownership, may require separate IT or HR workflows.

## 7. What Happens If a Company Does Not Perform Offboarding Properly?

| Security risk       | Explanation                                                                |
| ------------------- | -------------------------------------------------------------------------- |
| Unauthorized access | Former employees may still access company systems.                         |
| Data theft          | Former employees may access or download sensitive information.             |
| Insider threats     | A former employee could intentionally misuse remaining access.             |
| Account compromise  | Attackers may exploit forgotten active accounts.                           |
| Compliance problems | The organization may violate security policies or regulatory requirements. |

## 8. Onboarding vs. Changes vs. Offboarding

These are the three major stages of identity lifecycle management.

| Stage       | What happens?                      | Example                |
| ----------- | ---------------------------------- | ---------------------- |
| Onboarding  | Create accounts and grant access   | New employee joins     |
| Changes     | Modify accounts and permissions    | Employee gets promoted |
| Offboarding | Disable accounts and revoke access | Employee leaves        |

### Identity Lifecycle Management

**Onboarding:** Create access.

**Changes:** Modify access.

**Offboarding:** Remove access.

## 9. CompTIA Security+ Exam Takeaway

Remember these important terms:

| Term                 | Meaning                                        |
| -------------------- | ---------------------------------------------- |
| Offboarding          | Process of handling an employee's departure    |
| Deprovisioning       | Disabling accounts and removing access         |
| Account deactivation | Preventing an account from being used          |
| Access revocation    | Removing permissions, sessions, or credentials |
| Audit trail          | Record of actions performed during offboarding |

### Remember This

**Offboarding = When an employee leaves an organization, their accounts must be deactivated, access revoked, and associated security cleanup completed.**

The most important security principle is to **remove access promptly to prevent unauthorized access by former employees.**
