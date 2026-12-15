# What Is User Onboarding in Cybersecurity?

This image illustrates **User Onboarding**, which is the first stage of the user provisioning process.

It shows how a company automatically creates a new employee's accounts and assigns the necessary access permissions when they join the organization.

## 1. What Is Onboarding?

**Onboarding** is the process of introducing a new employee to an organization and preparing the accounts, systems, and permissions they need to start working.

In cybersecurity and Identity and Access Management (IAM), onboarding focuses on creating user accounts and granting appropriate access.

## 2. Understanding the Three Steps

### Step 1: HR Records New Hire

HR enters the new employee's information into the company's HR system.

**Example:**

- Name: John
- Department: SOC
- Job title: SOC Analyst
- Start date: January 5

### Step 2: IGA Platform Receives Event

The IGA platform receives a notification that a new employee has joined.

**IGA = Identity Governance and Administration.**

It helps organizations manage user identities, access permissions, and access policies.

### Step 3: Automatically Provisions Accounts and Entitlements

The IGA platform triggers workflows to create accounts and grant the employee the appropriate permissions.

For example, John receives:

- Active Directory account
- Microsoft 365 account
- Splunk SIEM account
- VPN access
- ServiceNow account

## 3. What Are Entitlements?

This is an important term in the image.

**Entitlements** are the specific access rights or permissions assigned to a user that allow them to access particular resources or perform certain actions.

**Example:**

| System           | John's entitlement                   |
| ---------------- | ------------------------------------ |
| Active Directory | Standard domain user                 |
| Splunk SIEM      | View and investigate security alerts |
| VPN              | Remote network access                |
| ServiceNow       | Create and update security tickets   |

### Difference Between an Account and an Entitlement

- **Account:** John's digital identity in a system.
- **Entitlement:** What John is allowed to access or do within that system.

## 4. Complete Real-World Workflow

Imagine John joins a company as a SOC analyst.

**Step 1: HR System**

Registers John as a new employee.

**Step 2: IGA Platform**

Receives the new-hire event.

**Step 3: User Provisioning**

Creates accounts and assigns entitlements.

**Step 4: Required Systems**

- Active Directory
- Microsoft 365
- Splunk SIEM
- VPN

**Step 5: Onboarding Completed**

John can access the systems required for his job.

### User Onboarding Workflow

HR records new employee → IGA receives event → Accounts are provisioned → Entitlements are assigned → Employee starts working.

## 5.

| Term           | Meaning                                           |
| -------------- | ------------------------------------------------- |
| Onboarding     | Preparing a new employee's accounts and access    |
| IGA            | Manages identities, access rights, and governance |
| Provisioning   | Creating accounts and granting access             |
| Entitlements   | Specific access rights and permissions            |
| Deprovisioning | Removing or disabling access when someone leaves  |

### Remember This

**The system administrator does not necessarily need to create every account manually. The IGA platform can automate account creation and permission assignment based on predefined policies.**

## Role Based Access

- a new finance analyst is going to get accounts in the finance applications.
- a new software developer get accounts in the development
- a new sale representative gets accounts in the customer relationship management system
