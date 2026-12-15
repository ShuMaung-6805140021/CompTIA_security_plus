# What Is RBAC (Role-Based Access Control) in Cybersecurity?

**RBAC stands for Role-Based Access Control.**

RBAC is an access control model that assigns permissions to users based on their job roles within an organization.

In simple terms:

**Instead of assigning permissions to every employee individually, an organization assigns permissions to predefined roles. Employees receive access based on the roles assigned to them.**

For example, a SOC Analyst, HR Manager, and Accountant need access to different company systems.

RBAC makes it easier to manage these permissions.

## 1. Why Do Organizations Need RBAC?

Imagine a company has 1,000 employees.

Without RBAC, system administrators might need to assign permissions individually to every employee.

For example:

- John needs Splunk SIEM access.
- Sarah needs HR system access.
- David needs financial database access.
- Another SOC analyst needs Splunk SIEM access.
- Another HR employee needs HR system access.

Managing permissions individually for hundreds or thousands of employees would be time-consuming.

**RBAC solves this problem by grouping permissions into roles.**

Instead of assigning permissions individually, administrators create roles such as:

- SOC Analyst
- HR Manager
- Accountant
- System Administrator

Then, employees receive the appropriate role.

## 2. How Does RBAC Work?

Let's imagine a company has four different job roles.

| Role                 | Permissions                                 |
| -------------------- | ------------------------------------------- |
| SOC Analyst          | View security alerts, investigate incidents |
| HR Manager           | View and manage employee records            |
| Accountant           | Access financial applications               |
| System Administrator | Manage servers and user accounts            |

Now imagine three employees:

| Employee | Department | Assigned role |
| -------- | ---------- | ------------- |
| John     | SOC        | SOC Analyst   |
| Sarah    | HR         | HR Manager    |
| David    | Finance    | Accountant    |

The system automatically determines which permissions each employee receives based on their assigned role.

## 3. Real-World Example: John Joins the SOC Team

Imagine John joins a company as a SOC Analyst.

The company has already created a predefined **SOC Analyst role**.

That role includes:

- Active Directory: Standard domain user.
- Splunk SIEM: View and investigate security alerts.
- ServiceNow: Create and update security tickets.
- VPN: Remote access.

### How RBAC Works

**Step 1: John Joins the Company**

Job title: SOC Analyst.

**Step 2: Administrator Assigns SOC Analyst Role**

**Step 3: Role Contains Predefined Permissions**

- Active Directory
- Splunk SIEM
- ServiceNow
- VPN

**Step 4: Access Granted**

John receives the permissions associated with the SOC Analyst role.

Notice that the administrator does not need to manually assign every permission individually if the role is already configured.

## 4. What Happens When an Employee Changes Roles?

This connects directly to the IGA concept you learned earlier.

Imagine John gets promoted from SOC Analyst to SOC Team Leader.

Initially, John has the SOC Analyst role.

After promotion, the organization assigns him the SOC Team Leader role.

| SOC Analyst                 | SOC Team Leader                      |
| --------------------------- | ------------------------------------ |
| Investigate security alerts | Manage SOC investigations            |
| View security dashboards    | Access additional SOC reports        |
| Create incident tickets     | Oversee incident response activities |

The organization updates John's role, and the associated permissions are adjusted according to the new role.

This is one way IGA and RBAC work together:

- **IGA:** Helps manage and govern John's identity and access throughout his employment.
- **RBAC:** Determines which permissions are associated with John's assigned role.

## 5. How Does RBAC Improve Cybersecurity?

### 1. Principle of Least Privilege

Users receive only the permissions necessary for their jobs.

For example, an accountant does not automatically need administrator access to company servers.

### 2. Easier Permission Management

Administrators manage roles instead of assigning every permission individually.

### 3. Reduced Unauthorized Access

Employees are less likely to receive permissions unrelated to their responsibilities.

### 4. Consistency

Employees with the same role can receive consistent permissions.

### 5. Easier Employee Management

When employees join, leave, or change departments, administrators can update their roles and associated permissions.

## 6. RBAC vs. Individual Permission Assignment

| Feature               | Individual Assignment            | RBAC                             |
| --------------------- | -------------------------------- | -------------------------------- |
| Permission management | Assigned to each user            | Assigned through roles           |
| Administration        | More manual work                 | Easier to manage at scale        |
| Consistency           | Can vary between users           | Standardized by role             |
| Example               | Give John Splunk access manually | Assign John the SOC Analyst role |

## 7. RBAC vs. ABAC

You may also encounter another access control model called ABAC.

**ABAC stands for Attribute-Based Access Control.**

| Feature         | RBAC                          | ABAC                                                             |
| --------------- | ----------------------------- | ---------------------------------------------------------------- |
| Access based on | User's role                   | Attributes and conditions                                        |
| Example         | SOC Analyst can access Splunk | SOC Analyst can access Splunk only from a company-managed device |
| Main idea       | What is your job role?        | What attributes and conditions are satisfied?                    |

An attribute could include:

- Department
- Job title
- Device type
- Location
- Time of access
- Security clearance

**Simple difference:**

- RBAC = Access based on roles.
- ABAC = Access based on attributes and conditions.

## 8. RBAC and IGA: What Is the Difference?

| Concept | Main responsibility                                       |
| ------- | --------------------------------------------------------- |
| IGA     | Governs identities, access rights, and identity lifecycle |
| RBAC    | Assigns permissions based on predefined job roles         |

For example:

1. HR registers John as a new SOC Analyst.
2. IGA receives John's employee information.
3. RBAC determines the permissions associated with the SOC Analyst role.
4. IGA can trigger provisioning workflows to grant those permissions.
5. John receives access to the required systems.

## 9. CompTIA Security+ Exam Takeaway

Remember these important points:

| Term            | Meaning                                                 |
| --------------- | ------------------------------------------------------- |
| RBAC            | Access based on job roles                               |
| Role            | A predefined collection of permissions                  |
| Permission      | Authorization to perform an action or access a resource |
| Least Privilege | Give users only the access they need                    |
| ABAC            | Access based on attributes and conditions               |
