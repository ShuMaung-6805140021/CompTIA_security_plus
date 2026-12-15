# What Is User Provisioning in Cybersecurity?

**User provisioning** is the process of creating, modifying, and deactivating user accounts across all the systems an employee needs to do their job.

In simple terms, it means **giving employees the correct access to company systems when they join, changing their access when their job changes, and removing their access when they leave.**

For example, when a new employee joins a company, the IT department may need to create accounts for them in:

- Windows Active Directory
- Company email (Microsoft 365)
- HR management system
- VPN
- File-sharing systems
- Internal business applications

Instead of manually creating every account, an organization can use automated user provisioning.

## 1. Three Main Activities of User Provisioning

### 1. Creating User Accounts (Provisioning)

When a new employee joins, the system creates the necessary accounts and grants appropriate permissions.

**Example:** A new SOC analyst receives a company email, Windows account, SIEM account, and VPN access.

### 2. Modifying User Accounts

When an employee changes departments or responsibilities, their access permissions are updated.

**Example:** An employee moves from the IT Help Desk to the SOC team. They may need SIEM access, while unnecessary help desk permissions are removed.

### 3. Deactivating User Accounts (Deprovisioning)

When an employee leaves the company, their accounts are disabled or removed to prevent unauthorized access.

**Example:** The employee's Windows account, VPN access, email access, and other company accounts are disabled according to company policy.

## 2. Real-World Example: A New SOC Analyst Joins a Company

Imagine a company hires a new SOC analyst named John.

**Step 1: Employee joins**

HR adds John's information to the company's HR system.

**Step 2: User provisioning starts**

An automated workflow detects that a new employee has joined.

**Step 3: Accounts are created**

The system automatically creates:

- Windows Active Directory account
- Microsoft 365 email account
- SIEM account (Splunk)
- VPN account
- Ticketing system account (ServiceNow)

**Step 4: Permissions are assigned**

John receives the permissions required for his SOC analyst role.

**Step 5: John starts working**

He can log in to the systems needed to perform his job.

### User Provisioning Workflow

1. HR registers a new employee.
2. Automation detects the new employee.
3. Creates accounts across required systems.
4. Assigns appropriate permissions.
5. Employee can access required systems.

## 3. User Provisioning vs. Deprovisioning

| Feature       | User Provisioning              | User Deprovisioning         |
| ------------- | ------------------------------ | --------------------------- |
| Purpose       | Give users access              | Remove users' access        |
| When?         | Employee joins or changes role | Employee leaves             |
| Main action   | Create or update accounts      | Disable or remove accounts  |
| Security goal | Provide appropriate access     | Prevent unauthorized access |

## 4. Why Is User Provisioning Important in Cybersecurity?

1. **Access control:** Employees receive only the permissions needed for their jobs.
2. **Security:** Reduces the risk of unauthorized access.
3. **Efficiency:** Automates repetitive account creation and modification.
4. **Consistency:** Ensures access follows organizational policies.
5. **Compliance:** Helps organizations maintain records of who has access to company systems.

### Important Cybersecurity Concept: Principle of Least Privilege (PoLP)

Users should receive only the minimum permissions necessary to perform their jobs.

**Example:** A SOC analyst may need permission to view security alerts but should not automatically receive domain administrator privileges.

## 5. User Provisioning and Automation

Organizations often integrate several systems to automate user provisioning.

| System                               | Purpose                                          |
| ------------------------------------ | ------------------------------------------------ |
| HR system                            | Stores employee information                      |
| Active Directory                     | Manages Windows user accounts and access         |
| Identity and Access Management (IAM) | Manages digital identities and permissions       |
| Automation platform                  | Executes provisioning workflows                  |
| Cloud applications                   | Provide employee access to business applications |

Examples of identity management solutions include **Microsoft Entra ID** and **Okta**.

## 6.

Remember these three terms:

| Term           | Meaning                                    |
| -------------- | ------------------------------------------ |
| Provisioning   | Creating user accounts and granting access |
| Modification   | Updating user accounts and permissions     |
| Deprovisioning | Disabling or removing user access          |

### Remember This

**User provisioning = Create, modify, and deactivate user accounts throughout the employee lifecycle.**
