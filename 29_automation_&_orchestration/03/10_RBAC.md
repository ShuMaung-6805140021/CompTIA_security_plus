# How RBAC and IGA Work Together to Prevent Privilege Creep

This image explains how **RBAC (Role-Based Access Control) works together with IGA (Identity Governance and Administration)** to manage employee permissions when their job roles change.

There are three important concepts in the image:

1. IGA automatically updates entitlements to match the new role.
2. Role-based provisioning removes access that the user no longer needs.
3. This prevents privilege creep.

Let's understand each one with a practical SOC example.

## 1. RBAC Ties Access to Job Roles

First, remember:

**RBAC assigns permissions to users based on their job roles.**

For example, imagine a company has these roles:

| Job role        | Permissions                                          |
| --------------- | ---------------------------------------------------- |
| SOC Analyst     | Investigate security alerts, access Splunk           |
| SOC Team Leader | Manage investigations, access additional SOC reports |
| HR Manager      | Manage employee records                              |
| Accountant      | Access financial applications                        |

Each role has predefined permissions.

When an employee receives a particular role, they receive the permissions associated with that role.

## 2. IGA Automatically Updates Entitlements to Match the New Role

This is the first statement in your image.

Let's understand it step by step.

Imagine John works as a SOC Analyst.

Initially, John has these permissions:

### John's Original Role

**SOC Analyst**

| System           | Entitlement                 |
| ---------------- | --------------------------- |
| Active Directory | Standard domain user        |
| Splunk SIEM      | Investigate security alerts |
| ServiceNow       | Create incident tickets     |
| VPN              | Remote access               |

Later, John gets promoted to SOC Team Leader.

His responsibilities change, so he needs different permissions.

### John's New Role

**SOC Team Leader**

| System           | New entitlement                            |
| ---------------- | ------------------------------------------ |
| Active Directory | Standard domain user                       |
| Splunk SIEM      | Additional investigation management access |
| ServiceNow       | Manage and assign incident tickets         |
| SOC Reporting    | Access additional reports                  |

### What Happens?

1. HR updates John's job title.
2. IGA receives the employee information.
3. IGA identifies his new role.
4. RBAC determines the permissions associated with that role.
5. IGA triggers workflows to update his entitlements in connected systems.

### Important Terminology

- **Role:** John's job responsibility, such as SOC Team Leader.
- **Entitlement:** The specific access rights or permissions John receives.
- **IGA:** Helps manage and update those entitlements.
- **RBAC:** Determines which permissions belong to each role.

The key idea is that John's access changes to match his new job responsibilities.

## 3. Role-Based Provisioning Removes Access That the User No Longer Needs

This is the second statement in your image.

**Role-based provisioning** means granting or updating access according to a user's assigned role.

An important part of this process is removing permissions associated with the user's previous role when they are no longer needed.

Let's use another example.

Imagine John moves from the SOC department to the HR department.

### Before the Department Change

| System        | John's old access       |
| ------------- | ----------------------- |
| Splunk SIEM   | Security investigation  |
| ServiceNow    | SOC incident management |
| VPN           | Remote access           |
| SOC dashboard | View security reports   |

### After Moving to HR

| System         | What happens?                      |
| -------------- | ---------------------------------- |
| Splunk SIEM    | Remove unnecessary SOC permissions |
| ServiceNow     | Remove SOC-specific permissions    |
| HR system      | Grant employee record access       |
| HR application | Grant HR management permissions    |

The IGA platform can trigger automated workflows to make these changes.

### Why Is This Important?

Imagine John moves to HR but still has access to investigate security incidents and view sensitive SOC reports.

He may have access to information that is no longer relevant to his responsibilities.

Removing unnecessary permissions reduces this security risk.

## 4. Prevents Privilege Creep

This is the third statement in your image.

**Privilege creep** happens when employees gradually accumulate unnecessary permissions over time.

This often occurs when organizations grant additional permissions but forget to remove old ones.

Let's understand with an example.

### John's Access Over Time

**Stage 1: John Joins the SOC Team**

Role: SOC Analyst

- Splunk access
- SOC dashboard access

**Stage 2: John Moves to Finance**

Role: Finance Employee

- Splunk access (old permission)
- SOC dashboard access (old permission)
- Financial database access (new permission)

**Stage 3: John Joins Another Project**

Multiple permissions accumulated:

- Splunk access
- SOC dashboard access
- Financial database access
- Project management access

### Security Problem

John now has permissions from multiple previous responsibilities, even though he no longer needs some of them.

This is privilege creep.

### How Does IGA Help Prevent It?

- Identifies changes in employee roles.
- Determines which permissions are appropriate for the new role.
- Removes unnecessary old permissions.
- Supports periodic access reviews.
- Helps enforce the Principle of Least Privilege.

## 5. How Do IGA and RBAC Work Together?

This is the most important part to understand.

IGA and RBAC have different responsibilities, but they work together.

| Component             | Responsibility                                   |
| --------------------- | ------------------------------------------------ |
| HR system             | Provides updated employee information            |
| IGA                   | Manages identity lifecycle and access governance |
| RBAC                  | Determines permissions associated with job roles |
| Provisioning workflow | Applies access changes to connected systems      |
| Connected systems     | Enforce the updated permissions                  |

### Example: John Gets Promoted from SOC Analyst to SOC Team Leader

**Step 1: HR Updates John's Job Title**

SOC Analyst → SOC Team Leader

**Step 2: IGA Receives the Change**

Detects the new employee role.

**Step 3: RBAC Evaluates the New Role**

Determines which permissions belong to SOC Team Leader.

**Step 4: IGA Triggers Provisioning Workflows**

Adds new permissions and removes unnecessary old ones.

**Completed:**

John receives access appropriate for his new role.

**Note:** Actual workflows depend on organizational policies. Some sensitive permissions may require manager approval before being granted.

## 6. CompTIA Security+ Exam Takeaway

Remember these important terms:

| Term                    | Meaning                                                         |
| ----------------------- | --------------------------------------------------------------- |
| RBAC                    | Assigns permissions based on job roles                          |
| IGA                     | Governs identities and access throughout their lifecycle        |
| Entitlements            | Specific access rights and permissions                          |
| Role-based provisioning | Grants or updates access according to assigned roles            |
| Privilege creep         | Accumulation of unnecessary permissions                         |
| Least Privilege         | Users receive only the access needed for their responsibilities |

### Remember This

**RBAC determines what permissions belong to each job role. IGA helps manage and update employee access when their roles change. Role-based provisioning removes unnecessary permissions to prevent privilege creep.**
