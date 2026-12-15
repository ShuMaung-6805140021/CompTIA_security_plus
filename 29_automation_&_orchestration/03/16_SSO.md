# What Is SSO (Single Sign-On) in Cybersecurity?

**SSO stands for Single Sign-On.**

SSO is an authentication method that allows a user to sign in once and access multiple connected applications without having to enter their username and password separately for every application.

In simple terms:

**One login gives you access to multiple authorized applications.**

For example, imagine you work as a SOC Analyst in a company. You need to use:

- Microsoft 365
- Salesforce
- Slack
- ServiceNow
- AWS Console

Without SSO, you might need to log in to each application separately.

With SSO, you sign in once using your company account, and you can access the connected applications without repeatedly entering your credentials.

## 1. Why Do Organizations Use SSO?

Imagine a company has 1,000 employees, and each employee uses 10 different applications.

Without SSO, employees may need to remember and enter credentials for many separate accounts.

This creates several problems:

1. **Too many passwords:** Employees must remember multiple passwords.
2. **Password fatigue:** Employees may reuse weak passwords across applications.
3. **Time-consuming:** Logging in separately to every application wastes time.
4. **Difficult account management:** IT teams must manage authentication across many applications.
5. **Security risks:** More separately managed credentials can create more opportunities for credential compromise.

SSO simplifies the sign-in experience and centralizes authentication through an Identity Provider.

## 2. How Does SSO Work?

SSO normally works together with an **Identity Provider (IdP)**.

Examples of Identity Providers include:

- Microsoft Entra ID
- Okta

The IdP authenticates the user and helps establish trusted access to connected applications.

Let's use John as an example.

John works as a SOC Analyst and needs access to Microsoft 365, Slack, and ServiceNow.

### Step-by-Step SSO Workflow

**1. John opens an application**

Example: Microsoft 365.

**2. Application redirects John to the IdP**

The application requests authentication.

**3. IdP authenticates John**

Checks credentials and MFA if required.

**4. IdP issues an authentication response**

A trusted token or assertion is provided to the application.

**5. Application validates the response**

It checks the authentication response and John's authorization.

**Access granted:**

John accesses Microsoft 365.

Now John wants to open Slack.

Because John already has an active authentication session with the Identity Provider, Slack can use that existing session to authenticate him.

John does not need to enter his password again, assuming the SSO session and application policies allow it.

The same idea applies to other connected applications.

## 3. What Is the Role of an Identity Provider (IdP)?

This is an important concept.

**An Identity Provider (IdP) is responsible for authenticating users and providing trusted authentication information to connected applications.**

For example, Microsoft Entra ID can act as an Identity Provider.

Imagine John opens ServiceNow.

1. ServiceNow needs to verify John's identity.
2. ServiceNow redirects him to Microsoft Entra ID.
3. Microsoft Entra ID checks whether John has already authenticated.
4. If his session is valid, it can provide an authentication response.
5. ServiceNow validates the response and allows access if John is authorized.

**Remember:**

- IdP = Verifies the user's identity.
- SSO = Allows the user to access multiple connected applications through one sign-in experience.

## 4. What Is a Token in SSO?

You may encounter the word **token** when studying SSO.

A token is a digital piece of information used to communicate authentication or authorization information between systems.

For example:

John successfully authenticates through Microsoft Entra ID.

The IdP can issue a token or assertion that the connected application can validate.

The application uses this trusted information to establish John's authenticated session.

Two important technologies used in SSO are:

| Technology            | Purpose                                                                                                                            |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| SAML 2.0              | Exchanges authentication and authorization information between an Identity Provider and an application using XML-based assertions. |
| OpenID Connect (OIDC) | An authentication protocol built on OAuth 2.0 that uses ID tokens, commonly in JWT format.                                         |

You do not need to understand every technical detail immediately. For now, remember:

- SAML = Commonly used for enterprise web SSO.
- OIDC = Modern authentication protocol commonly used by web and mobile applications.

## 5. SSO vs. Logging In Separately

Let's compare the two approaches.

### Without SSO

John signs in separately to each application.

- Microsoft 365 — Separate login.
- Salesforce — Separate login.
- Slack — Separate login.
- ServiceNow — Separate login.

### With SSO

John authenticates once through the IdP.

**One company sign-in → Identity Provider → Connected applications**

- Microsoft 365
- Salesforce
- Slack
- ServiceNow

| Feature             | Without SSO                                    | With SSO                                        |
| ------------------- | ---------------------------------------------- | ----------------------------------------------- |
| Authentication      | Separate sign-ins                              | Centralized sign-in                             |
| Password management | Multiple application credentials may be needed | Central company identity                        |
| User experience     | More repetitive                                | More convenient                                 |
| Account management  | More distributed                               | More centralized                                |
| Security management | Policies may vary across applications          | Central authentication policies can be enforced |

## 6. Benefits of SSO in Cybersecurity

### 1. Centralized Authentication

Organizations can manage authentication through a central Identity Provider.

For example, IT can enforce MFA through Microsoft Entra ID.

### 2. Improved User Experience

Employees do not need to enter their credentials separately for every connected application.

### 3. Easier Account Management

IT teams can manage the central identity and connected application access more efficiently.

### 4. Improved Security Policy Enforcement

Organizations can apply authentication policies such as:

- Multi-Factor Authentication (MFA).
- Conditional Access.
- Sign-in restrictions.
- Risk-based authentication.

### 5. Easier Offboarding

When an employee leaves, the organization can disable their identity at the IdP and revoke their access to connected applications.

However, IT must also verify that application accounts, active sessions, tokens, and other access methods are properly revoked.

## 7. What Are the Risks of SSO?

SSO improves convenience, but it also creates security considerations.

### 1. Single Point of Failure

If the central Identity Provider becomes unavailable, employees may be unable to access multiple connected applications.

### 2. Compromised Credentials

Imagine an attacker steals John's company credentials.

If the attacker successfully authenticates to the IdP, they may be able to access multiple connected applications that John is authorized to use.

### 3. Account Compromise Has a Wider Impact

Because one identity can provide access to multiple applications, compromising that identity can have a significant impact.

**How Can Organizations Reduce These Risks?**

- Enforce MFA.
- Use strong authentication policies.
- Monitor suspicious sign-in activity.
- Apply least privilege.
- Protect privileged accounts.
- Revoke sessions when accounts are compromised.

## 8. SSO vs. IAM vs. IGA vs. IdP

These terms are related, but they have different responsibilities.

| Concept | Main responsibility                                     |
| ------- | ------------------------------------------------------- |
| IAM     | Broad management of digital identities and access       |
| IGA     | Governs identities, permissions, and access lifecycle   |
| IdP     | Authenticates users                                     |
| SSO     | Enables one sign-in for multiple connected applications |

### Real-World Example

John joins the SOC team.

1. **IGA:** Determines that John should receive SOC Analyst access.
2. **IAM:** Provides the broader identity and access management capabilities.
3. **IdP:** Authenticates John when he signs in.
4. **SSO:** Allows John to access multiple connected applications without repeatedly signing in.

## 9. CompTIA Security+ Exam Takeaway

Remember these important terms:

| Term           | Meaning                                                               |
| -------------- | --------------------------------------------------------------------- |
| SSO            | Single Sign-On                                                        |
| IdP            | Identity Provider                                                     |
| Authentication | Verifying who a user is                                               |
| Authorization  | Determining what a user can access                                    |
| Token          | Digital information used in authentication or authorization processes |
| SAML           | XML-based standard commonly used for enterprise SSO                   |
| OIDC           | Authentication protocol built on OAuth 2.0                            |
| MFA            | Requires multiple authentication factors                              |

### Remember This

**SSO = Authenticate once through a trusted Identity Provider and access multiple connected applications without repeatedly entering credentials.**

**Important distinction: Authentication does not automatically mean authorization.** Even after SSO authenticates John, each application must still determine what John is allowed to access.

## 10. Test Your Understanding

### Question 1

What does SSO stand for?

- A. Single Sign-On
- B. System Security Operation
- C. Secure Session Organization

### Question 2

What is the main purpose of an Identity Provider?

- A. Store company financial records
- B. Authenticate users
- C. Manage employee salaries

### Question 3

John signs in once and then accesses Slack and Microsoft 365 without entering his password again. What is this?

- A. Privilege escalation
- B. Deprovisioning
- C. Single Sign-On

### Question 4

Does SSO automatically give John administrator permissions in every application?

- A. Yes
- B. No

### Question 5

Which technology is commonly used for enterprise SSO and uses XML-based assertions?

- A. SAML
- B. FTP
- C. DHCP
