# What Is IGA (Identity Governance and Administration) in Cybersecurity?

**IGA stands for Identity Governance and Administration.**

IGA is a cybersecurity solution or set of processes used by organizations to manage digital identities, control user access, assign permissions, and ensure that users have appropriate access to company resources.

In simple terms:

**IGA helps an organization control who can access what, what they are allowed to do, and whether they should still have that access.**

Imagine a company has 1,000 employees. Each employee may need access to different systems:

- Windows Active Directory
- Microsoft 365
- VPN
- Database servers
- SIEM platforms
- HR applications
- Financial applications

Managing all these accounts and permissions manually would be difficult.

IGA helps automate and govern this process.

## 1. Why Do Organizations Need IGA?

Imagine a company with three employees:

| Employee | Department | Job         |
| -------- | ---------- | ----------- |
| John     | SOC        | SOC Analyst |
| Sarah    | HR         | HR Manager  |
| David    | Finance    | Accountant  |

Each employee needs different access permissions.

For example:

- John needs access to Splunk SIEM to investigate security alerts.
- Sarah needs access to the HR management system.
- David needs access to financial applications.

Should John have access to the company's financial database?

Probably not.

Should Sarah have access to Splunk's security administration functions?

Not necessarily.

**IGA ensures that employees receive appropriate access based on their job responsibilities and organizational policies.**

This helps prevent unauthorized access and excessive permissions.

## 2. Five Important Functions of IGA

IGA typically supports several important functions.

### 1. Identity Lifecycle Management

IGA manages user identities throughout their employment lifecycle.

There are three main stages:

**Onboarding**

When an employee joins, IGA helps create their accounts and grant appropriate permissions.

**Role Changes (Modification)**

When an employee changes departments or responsibilities, IGA helps update their permissions.

**Offboarding**

When an employee leaves, IGA helps disable accounts and revoke access.

**Example:**

- John joins the SOC team → receives Splunk access.
- John transfers to the HR department → his SOC access is removed and HR access is granted.
- John leaves the company → his company accounts are disabled.

This is called **Identity Lifecycle Management**.

### 2. Access Provisioning

Provisioning means creating user accounts and granting the necessary permissions.

IGA can automate this process.

For example, when John joins the SOC team:

| System           | Access assigned              |
| ---------------- | ---------------------------- |
| Active Directory | Standard domain user         |
| Microsoft 365    | Company email                |
| Splunk SIEM      | Security alert investigation |
| VPN              | Remote access                |
| ServiceNow       | Create and update tickets    |

The IGA platform can trigger workflows to create these accounts and assign permissions.

**Important:** IGA does not necessarily create every account itself. It can communicate with other systems and instruct them to create or update accounts.

### 3. Access Reviews (Access Certification)

This is one of the most important IGA functions.

**Access reviews** are periodic checks to determine whether employees still need the permissions they currently have.

Imagine John works in the SOC department.

He has access to:

- Splunk SIEM
- VPN
- Active Directory
- Financial database

However, John does not need access to the financial database for his SOC responsibilities.

During an access review, a manager or designated reviewer examines John's permissions.

**Example: John's Access Review**

| System             | Current access   | Decision |
| ------------------ | ---------------- | -------- |
| Splunk SIEM        | Security analyst | Keep     |
| VPN                | Remote access    | Keep     |
| Active Directory   | Standard user    | Keep     |
| Financial database | Read/write       | Revoke   |

_Illustrative example: the reviewer decides whether each permission is still justified._

This helps organizations identify and remove unnecessary permissions.

### 4. Role-Based Access Control (RBAC)

IGA can support **Role-Based Access Control (RBAC)**.

RBAC means assigning permissions based on a user's job role rather than manually assigning every permission individually.

For example:

| Job role             | Permissions                                 |
| -------------------- | ------------------------------------------- |
| SOC Analyst          | View security alerts, investigate incidents |
| HR Manager           | Access employee records                     |
| Accountant           | Access financial applications               |
| System Administrator | Manage servers and user accounts            |

When John joins the SOC team, he can receive the predefined SOC Analyst role.

The system then assigns the permissions associated with that role.

This makes access management easier and more consistent.

### 5. Separation of Duties (SoD)

**Separation of Duties (SoD)** means dividing sensitive responsibilities between different employees so that one person cannot independently perform every step of a potentially risky process.

For example:

Imagine an employee can:

1. Create a new supplier.
2. Approve payments to that supplier.

This creates a risk because the same person could potentially create a fraudulent supplier and approve payments to it.

An SoD policy could require:

- Employee A: Create suppliers.
- Employee B: Approve payments.

IGA can help identify and enforce these conflicting access combinations.

This reduces the risk of fraud, misuse of privileges, and unauthorized activities.

## 3. How Does IGA Work in a Real Company?

Let's use a practical example.

A company hires John as a SOC analyst.

### IGA Workflow

**Step 1: HR System**

HR registers John as a new employee.

**Step 2: IGA Platform**

Receives employee information and evaluates access policies.

**Step 3: Role Assignment**

Assigns the SOC Analyst role and its approved permissions.

**Step 4: Provisioning**

Creates accounts and grants access in connected systems.

**Connected systems:**

- Active Directory
- Microsoft 365
- Splunk SIEM
- ServiceNow

**Access provisioned**

John can now access the systems required for his job.

Later, IGA can also help review John's permissions and remove access that is no longer needed.

## 4. IGA vs IAM vs PAM

These three terms are related, but they have different focuses.

| Technology | Main purpose                                          | Example                                 |
| ---------- | ----------------------------------------------------- | --------------------------------------- |
| IAM        | Manages identities and controls access to systems     | Authentication and access management    |
| IGA        | Governs identities, permissions, and access lifecycle | Access reviews and user provisioning    |
| PAM        | Protects and manages privileged accounts              | Controlling Domain Administrator access |

Let's understand them with a simple example:

- **IAM:** Verifies John's identity and helps control whether he can access Splunk.
- **IGA:** Determines whether John should have Splunk access based on his role and policies.
- **PAM:** Controls highly privileged accounts, such as Domain Administrator accounts.

Think of it this way:

- IAM = Identity and access management.
- IGA = Identity and access governance.
- PAM = Privileged access protection.

## 5. Who Manages IGA in an Organization?

IGA is generally managed by the IAM or Identity Governance team. In smaller organizations, system administrators may manage it.

| Department            | Responsibility                                           |
| --------------------- | -------------------------------------------------------- |
| HR                    | Provides employee information                            |
| IAM / IGA team        | Manages identity governance and access policies          |
| System administrators | Maintain technical systems and provisioning integrations |
| IT security / GRC     | Defines security and compliance requirements             |
| SOC                   | Monitors and investigates suspicious account activities  |

**Does the SOC team manage IGA?**

Usually, no.

For example:

1. SOC detects suspicious activity involving John's account.
2. SOC investigates and determines that the account may be compromised.
3. SOC escalates the issue to IAM or IT.
4. IAM or IT disables the account or revokes its access.
5. SOC monitors for further suspicious activity.

## 6. Examples of IGA Solutions

Some well-known IGA products include:

### SailPoint

Identity governance, access reviews, provisioning, and access lifecycle management.

Official website: https://www.sailpoint.com/

### Saviynt

Identity governance, access controls, and application access management.

Official website: https://saviynt.com/

### Microsoft Entra ID

Cloud identity and access management, with identity governance capabilities available through Microsoft Entra ID Governance.

Official website: https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id

### Okta

Identity management, authentication, and access governance capabilities.

Official website: https://www.okta.com/

## 7. CompTIA Security+ Exam Takeaway

Remember these five important IGA concepts:

| Concept                       | What it does                                                      |
| ----------------------------- | ----------------------------------------------------------------- |
| Identity lifecycle management | Manages users from onboarding to offboarding                      |
| Provisioning                  | Creates accounts and grants access                                |
| Access reviews                | Checks whether users still need their permissions                 |
| RBAC                          | Assigns permissions according to job roles                        |
| Separation of Duties          | Prevents one person from controlling conflicting responsibilities |

### Remember This

**IGA = Managing and governing user identities and their access throughout the identity lifecycle.**

Its goal is to ensure that the right people have the right access to the right resources at the right time.
