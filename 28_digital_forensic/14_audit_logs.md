# Audit Logs

**Audit Logs** record sensitive or privileged actions that affect the security or compliance posture of a system.

They help investigators understand **who performed an important action, what they changed, when they performed it, and what the result was.**

## Examples of Audit Logs

| Role                             | Example of Activity           | What the Log Records                                                  |
| -------------------------------- | ----------------------------- | --------------------------------------------------------------------- |
| **Domain Admin**                 | Creates a new user account    | Who created the account, when it was created, and the account details |
| **DBA (Database Administrator)** | Performs a bulk data export   | Who exported the data, when it happened, and which data was exported  |
| **Cloud Engineer**               | Changes a security group rule | Who modified the rule, what was changed, and when                     |
| **Developer**                    | Pushes code into production   | Who deployed the code, what changes were deployed, and when           |

## Practical Examples

### 1. Domain Admin – Creates a New User

A domain administrator creates a new user account in Active Directory:

```plaintext id="k3q9we"
User: Administrator
Action: Created New User
New Account: john.smith
System: Active Directory
Time: 09:00 AM
Result: Success
```

### 2. DBA – Performs a Bulk Data Export

A database administrator exports customer records from a database:

```plaintext id="m7p2vx"
User: DBA_Admin
Action: Bulk Data Export
Database: CustomerDB
Records Exported: 50,000
Time: 10:30 AM
Result: Success
```

### 3. Cloud Engineer – Changes a Security Group Rule

A cloud engineer modifies a cloud security group rule:

```plaintext id="r5n8az"
User: Cloud_Engineer
Action: Modified Security Group Rule
Resource: WebServer-SG
Change: Allowed inbound traffic on port 22
Time: 11:00 AM
Result: Success
```

### 4. Developer – Pushes Code into Production

A developer deploys new code to a production environment:

```plaintext id="t4b6cy"
User: Developer01
Action: Production Deployment
Repository: Company-Web-App
Commit: a1b2c3d
Environment: Production
Time: 02:00 PM
Result: Success
```

## Why Are Audit Logs Important?

1. **Track privileged activities:** Monitor important actions performed by administrators and other privileged users.
2. **Detect unauthorized changes:** Identify suspicious modifications to accounts, databases, and security configurations.
3. **Investigate security incidents:** Determine who performed sensitive actions and when.
4. **Support compliance:** Provide records showing whether important system activities followed security policies and requirements.
5. **Maintain accountability:** Ensure that users can be held responsible for their actions.

## Remember for Exams

| Role               | Important Action              |
| ------------------ | ----------------------------- |
| **Domain Admin**   | Creates a new user account    |
| **DBA**            | Performs a bulk data export   |
| **Cloud Engineer** | Changes a security group rule |
| **Developer**      | Pushes code into production   |

**Easy way to remember:** Audit Logs answer:

- **WHO** performed the action?
- **WHAT** sensitive action did they perform?
- **WHEN** did they perform it?
- **WHAT CHANGED** in the system?
- **WAS** the action successful?

**Important distinction:**

- **Authentication Logs:** Record identity verification events, such as successful and failed logins.
- **Logical Access Logs:** Record access to digital resources, such as files, databases, and applications.
- **Physical Access Logs:** Record access to real-world locations, such as data centers and server rooms.
- **Audit Logs:** Record sensitive or privileged actions that affect system security or compliance.
