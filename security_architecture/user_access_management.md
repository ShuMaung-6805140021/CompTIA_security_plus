# User Access Management in Security Architecture

## Definition

User Access Management is the process of controlling and managing who can access an organization's systems, applications, and data, and what actions they are allowed to perform.

Poor user access management can lead to unauthorized access to sensitive data and systems.

**Simple meaning:** User access management ensures that the right people have the right level of access to the right resources.

## How It Works

1. **User identification:** Identify the person requesting access.
2. **Authentication:** Verify the user's identity using a password, MFA, or another authentication method.
3. **Authorization:** Determine which resources and actions the user is permitted to access.
4. **Access monitoring:** Review user activity to identify suspicious behavior.
5. **Access removal:** Remove or update permissions when users change roles or leave the organization.

## Example

Imagine a company has three employees:

- **HR employee:** Can access employee records.
- **IT administrator:** Can manage computer systems.
- **Marketing employee:** Can access marketing files.

If the marketing employee is mistakenly given access to confidential HR records, poor access management may expose sensitive information.

The company should assign permissions according to each employee's job responsibilities.

## Common User Access Management Problems

- **Excessive permissions:** Users have more access than they need.
- **Weak passwords:** Attackers can guess or steal credentials.
- **Inactive accounts:** Former employees' accounts remain active.
- **Shared accounts:** Multiple people use the same account, making activity difficult to trace.
- **Poor access reviews:** Unnecessary permissions remain assigned for too long.
- **Missing MFA:** Accounts may be easier to compromise if passwords are stolen.

## Security Principles and Solutions

### 1. Principle of Least Privilege

Give users only the permissions required to perform their jobs.

**Example:** A receptionist can view appointment schedules but cannot access financial records.

### 2. Role-Based Access Control (RBAC)

Assign permissions according to job roles.

**Example:** HR employees receive HR permissions, while finance employees receive finance permissions.

### 3. Multifactor Authentication (MFA)

Require two or more different types of authentication factors.

**Example:** A password plus a one-time code or security key.

### 4. Account Lifecycle Management

Create, update, disable, and remove accounts as users join, change roles, or leave the organization.

### 5. Regular Access Reviews

Periodically check whether users still need their assigned permissions.

### 6. Logging and Monitoring

Record access activity and investigate unusual or unauthorized attempts.

## Advantages of Proper User Access Management

- Protects sensitive information.
- Reduces unauthorized access.
- Limits the damage caused by compromised accounts.
- Improves accountability.
- Supports security and compliance requirements.

## Security+ Exam Tips

- **User Access Management:** Controls who can access systems and what they can do.
- **Least privilege:** Give users only the access they need.
- **RBAC:** Assign permissions based on job roles.
- **MFA:** Uses multiple authentication factors to strengthen account security.
- **Access review:** Checks whether existing permissions remain necessary.
- **Main risk of poor management:** Unauthorized access, data breaches, and misuse of privileges.

**Remember:** Proper user access management ensures that users receive appropriate permissions and that unnecessary access is removed. It reduces the risk of sensitive data being exposed or misused.
