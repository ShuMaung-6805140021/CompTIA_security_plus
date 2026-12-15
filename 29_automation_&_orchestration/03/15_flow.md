This image explains **how an organization manages employee identities and access across multiple applications using HR systems, IGA, Identity Providers, and Single Sign-On (SSO).**

The most important thing to understand is that these systems have different responsibilities, but they work together.

Let's follow the diagram from top to bottom.

# **1. Understand the Complete Workflow**

**1. HR System**

Official employee records

**2. IGA Tool**

Manages identities, roles, and permissions

**3. Identity Provider (IdP)**

Microsoft Entra ID / Okta

**4. Single Sign-On (SSO)**

One sign-in for multiple applications

**5. Downstream Applications**

Microsoft 365

Salesforce

Slack

ServiceNow

AWS Console

Atlassian

Workday

Other Apps

# **2. Step 1: HR System — Official System of Record**

At the top of the diagram, you can see:

**HR System — Official system of record**

An HR system stores official employee information.

For example, when a company hires John, HR enters his information into its HR system.

| Employee information | Example     |
| -------------------- | ----------- |
| Name                 | John        |
| Department           | SOC         |
| Job title            | SOC Analyst |
| Employee ID          | EMP-1025    |
| Start date           | January 5   |
| Employment status    | Active      |

HR systems can include platforms such as Workday.

**What is the responsibility of HR?**

HR maintains accurate employee information.

For example:

- A new employee joins.
- An employee gets promoted.
- An employee changes departments.
- An employee leaves the company.

When these changes happen, the HR system is updated.

**Important:** The HR system is the source of employee information. It is not necessarily responsible for creating all the employee's IT accounts.

# **3. Step 2: IGA Tool — Manages Identity and Access**

The next component is:

**IGA Tool — Identity Governance and Administration**

Remember, IGA helps organizations manage user identities, access permissions, and identity lifecycle processes.

It receives employee information from the HR system and uses organizational policies to determine what access employees should receive.

For example, John joins as a SOC Analyst.

IGA evaluates his department and job role.

It determines that John needs:

- Splunk SIEM access.
- ServiceNow access.
- Microsoft 365 access.
- VPN access.

IGA can then trigger automated provisioning workflows to create accounts and assign the appropriate entitlements in connected systems.

### **What happens when John changes departments?**

Imagine John moves from SOC to Finance.

IGA can:

1. Detect the department change.
2. Identify the new Finance role.
3. Determine which permissions John needs.
4. Remove unnecessary SOC permissions.
5. Grant appropriate Finance permissions.

This helps prevent privilege creep.

**Important:** IGA governs and coordinates access management. It does not necessarily create every account itself; it can communicate with connected systems to perform provisioning and deprovisioning.

# **4. Step 3: Identity Provider (IdP)**

The third component is:

**Identity Provider (IdP)**

An Identity Provider is a system that manages digital identities and handles authentication.

In simple terms:

**The IdP verifies who you are when you attempt to sign in to company applications.**

Examples shown in your image:

[File:Microsoft Entra ID color icon.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/Dlpi2-mzEzSJE_F6kXS3JV_T5Uf9HIRAYDdWk2P8RhGxiEXbmA5e3lzLkqMzCW1oUMOu2VOyoiaq39pz3I1z2-u8Z7SHxSAjKOheNvXIcD92FgyI0fv1aHQJVDipoDltGrva_FSgyK11wgUQZhgkAvvUdc7eHSW5W7J6n6Lkv4k?purpose=inline)

**Microsoft Entra ID**

Microsoft's cloud identity platform.

[Okta - Credly](https://images.openai.com/static-rsc-4/sL4Y0l-C6YZ58Z_odTL8v_-snGgA5JoSy_UabB7z2HGvjT3fucPHoeEgqzboRGL7cqAkiOl-HHzUEG97q-5LVkDpyr8KanmUSQT_wcs4GTUpnCg3hDJqrAnxxGp1ss8aHJj25JAJc0e-2D4URWm-Eq2GoI-DZlP1L6RkAu2IIBU?purpose=inline)

**Okta**

An identity and access management platform.

### **Real-world example**

John wants to access Microsoft 365.

He enters his company email and password.

The Identity Provider:

1. Receives the authentication request.
2. Verifies John's identity.
3. Checks the applicable authentication requirements, such as MFA.
4. Issues an authentication token or assertion if authentication succeeds.

John can then access the application if he is authorized.

**Remember the difference:**

- IGA determines what access John should have.
- IdP authenticates John when he signs in.

# **5. Step 4: SSO — Single Sign-On**

The next component is:

**SSO stands for Single Sign-On.**

SSO allows users to authenticate once and access multiple connected applications without entering their credentials separately into each application.

Imagine John needs to use:

- Microsoft 365
- Salesforce
- Slack
- ServiceNow
- AWS Console

Without SSO, John might need to sign in separately to each application.

With SSO, John signs in through the company's Identity Provider and can access multiple connected applications.

### **Example**

**John's SSO experience**

**John signs in once**

Company credentials + MFA if required

**Identity Provider authenticates John**

**SSO provides access to connected applications**

Microsoft 365

Salesforce

Slack

ServiceNow

John can access these applications without separately signing in to each one.

**Important:** SSO does not automatically give John permission to use every application. Each application must still enforce its authorization rules.

For example, John may be allowed to access Salesforce but not its administrator functions.

# **6. Step 5: Downstream Applications**

At the bottom of the diagram, you can see several applications.

These are called **Downstream Applications**.

They are the applications that employees use to perform their daily jobs.

Your image shows:

| Application   | Purpose                                |
| ------------- | -------------------------------------- |
| Microsoft 365 | Email, Word, Excel, and collaboration  |
| Salesforce    | Customer relationship management (CRM) |
| Slack         | Team communication                     |
| ServiceNow    | IT service management and ticketing    |
| AWS Console   | Manage AWS cloud resources             |
| Atlassian     | Tools such as Jira and Confluence      |
| Workday       | HR and employee management             |
| Other Apps    | Additional business applications       |

The Identity Provider and SSO help employees authenticate to these connected applications.

IGA helps govern which employees should have accounts and what permissions they should receive.

# **7. Complete Real-World Example: John Joins the SOC Team**

Let's connect everything.

Imagine a company hires John as a SOC Analyst.

- **Step 1: HR System**

  HR creates John's employee record.

  John — SOC Analyst — Active employee.

- **Step 2: IGA Tool**

  IGA receives John's employee information and determines which access is appropriate for his SOC role.

  Selects approved entitlements and starts provisioning workflows.

- **Step 3: Identity Provider**

  The connected identity platform manages John's digital identity and authentication.

  For example, a Microsoft Entra ID account is created or updated.

- **Step 4: SSO**

  John signs in once through the company identity platform.

  He can access applications connected to SSO, subject to their authorization rules.

- **Step 5: Downstream Applications**

  John uses the applications required for his job.

  For example, Microsoft 365, Splunk, ServiceNow, and other authorized applications.

# **8. What Happens When John Leaves the Company?**

This connects to the offboarding topic you studied earlier.

Imagine John resigns.

1. HR updates his employment status to inactive.
2. IGA receives the departure event.
3. IGA triggers deprovisioning workflows.
4. The Identity Provider account is disabled or access is blocked.
5. SSO access is no longer available.
6. Access to connected applications is revoked or accounts are disabled.
7. The organization records the offboarding actions.

This prevents John from retaining unauthorized access after leaving the company.

# **9. Understand the Difference Between These Five Components**

This is the most important table to remember.

| Component               | Main responsibility                           | Simple question                                 |
| ----------------------- | --------------------------------------------- | ----------------------------------------------- |
| HR System               | Stores employee information                   | Who works here?                                 |
| IGA                     | Governs identities and permissions            | What access should they have?                   |
| Identity Provider       | Authenticates users                           | Who are you?                                    |
| SSO                     | Enables one sign-in for multiple applications | Can you sign in once and access connected apps? |
| Downstream Applications | Provide business services                     | What applications do you use?                   |

**A useful way to remember the workflow:**

- HR = Employee information.
- IGA = Access governance.
- IdP = Authentication.
- SSO = One sign-in.
- Applications = Where employees work.

# **10. CompTIA Security+ Exam Takeaway**

Remember these important concepts:

| Term                    | Meaning                                                                     |
| ----------------------- | --------------------------------------------------------------------------- |
| HR System               | Official source of employee records                                         |
| IGA                     | Manages identity governance and access lifecycle                            |
| IdP                     | Authenticates users                                                         |
| SSO                     | Allows one authentication session to access multiple connected applications |
| Downstream Applications | Applications connected to the identity environment                          |
| Provisioning            | Creates accounts and grants access                                          |
| Deprovisioning          | Disables accounts and revokes access                                        |

**Remember this complete workflow:**

HR System → IGA Tool → Identity Provider → SSO → Downstream Applications.

One important clarification: this is a simplified architecture. In real organizations, IGA may provision accounts directly into applications as well as work with the Identity Provider. SSO and provisioning are related but separate processes.

**The key idea:** HR tells the organization who the employee is, IGA helps determine and manage their access, the Identity Provider authenticates them, SSO simplifies sign-in, and downstream applications provide the tools they use to work.
