# What Are Changes (User Modification) in IGA?

**Changes (User Modification)** are the second major stage of the user identity lifecycle in IGA.

The main idea is that employees do not always stay in the same job or department. When their responsibilities change, their user accounts and access permissions may also need to change.

## 1. What Are Changes in User Provisioning?

**Changes** refer to modifications made to a user's account, role, department, permissions, or access rights during their employment.

In simple terms:

When an employee changes jobs, gets promoted, moves departments, or takes on new responsibilities, the organization must update their access permissions.

This is also called **User Modification**.

## 2. Three Real-World Examples

### 1. Employee Gets Promoted

Imagine John works as a SOC Analyst.

Initially, he has:

- Standard Active Directory account.
- Splunk SIEM access.
- VPN access.
- Permission to investigate security alerts.

Later, John gets promoted to SOC Team Leader.

His responsibilities increase, so he may need additional permissions.

| Before promotion         | After promotion                 |
| ------------------------ | ------------------------------- |
| SOC Analyst              | SOC Team Leader                 |
| Investigate alerts       | Manage SOC investigations       |
| View security dashboards | Access additional SOC reports   |
| Standard SOC permissions | Additional approved permissions |

IGA can help update John's access based on his new role.

**Important:** A promotion does not automatically mean the employee should receive administrator privileges. Access must still follow security policies and least privilege.

### 2. Employee Changes Departments

Imagine John moves from the SOC department to the HR department.

His old SOC permissions may no longer be necessary.

| Before department change           | After department change     |
| ---------------------------------- | --------------------------- |
| SOC department                     | HR department               |
| Splunk SIEM access                 | HR system access            |
| Security investigation permissions | Employee record permissions |
| SOC resources                      | HR resources                |

IGA can help:

1. Identify John's new department.
2. Remove unnecessary SOC permissions.
3. Assign appropriate HR permissions.
4. Update his user account and access records.

This is important because employees should not retain unnecessary access from their previous jobs.

### 3. Employee Takes on New Projects

Imagine Sarah works in the Finance department.

Her normal responsibilities require access to:

- Financial applications.
- Microsoft 365.
- Accounting databases.

However, she is temporarily assigned to a cybersecurity project.

She now needs temporary access to a project management application and a shared project folder.

IGA can help grant the additional permissions.

When the project finishes, the temporary permissions should be removed.

This prevents employees from keeping access they no longer need.

## 3. How Does IGA Handle User Changes?

Let's use a practical example.

John changes from SOC Analyst to SOC Team Leader.

### User Modification Workflow

**Step 1: HR Updates Employee Information**

John is promoted to SOC Team Leader.

**Step 2: IGA Receives the Change Event**

IGA detects John's new job role.

**Step 3: IGA Evaluates Access Policies**

Determines which permissions should be added or removed.

**Step 4: User Permissions Are Updated**

Connected systems receive the necessary changes.

**Completed:** John receives access appropriate for his new role.

## 4. Why Are User Changes Important in Cybersecurity?

There are several security reasons.

| Security concern      | Explanation                                                                         |
| --------------------- | ----------------------------------------------------------------------------------- |
| Excessive permissions | Employees may retain permissions from previous jobs.                                |
| Unauthorized access   | Employees may access systems unrelated to their current responsibilities.           |
| Privilege creep       | Users gradually accumulate unnecessary permissions over time.                       |
| Insider threats       | Excessive access can increase the damage caused by malicious or careless employees. |
| Compliance            | Organizations must ensure that access follows security policies.                    |

### Important Concept: Privilege Creep

**Privilege creep** happens when employees accumulate unnecessary permissions as their roles and responsibilities change over time.

**Example:**

1. John joins the SOC team and receives Splunk access.
2. John moves to Finance but keeps his Splunk permissions.
3. John joins another project and receives additional database access.
4. He now has access to systems that he no longer needs.

This creates a security risk.

IGA helps reduce privilege creep by reviewing and updating user permissions.

## 5. Onboarding vs. Changes vs. Offboarding

These are three important stages of identity lifecycle management.

| Stage       | What happens?                      | Example                 |
| ----------- | ---------------------------------- | ----------------------- |
| Onboarding  | Create accounts and grant access   | New employee joins      |
| Changes     | Modify accounts and permissions    | Employee gets promoted  |
| Offboarding | Disable accounts and revoke access | Employee leaves company |

### Identity Lifecycle

- **Onboarding:** Create access.
- **Changes:** Modify access.
- **Offboarding:** Remove access.

## 6. CompTIA Security+ Exam Takeaway

Remember these points:

- **Onboarding:** A new employee joins, so accounts are created.
- **Changes:** An employee's job or responsibilities change, so permissions are modified.
- **Offboarding:** An employee leaves, so accounts are disabled and access is revoked.
- **Privilege creep:** Employees accumulate unnecessary permissions over time.

### Remember This

**Changes = Updating user accounts and access permissions when an employee's role, department, or responsibilities change.**

The most important security principle is **Least Privilege**: employees should have only the permissions necessary for their current responsibilities.
