# Containment Tactics

During incident response, **containment tactics** are actions security teams take to limit the impact of a security incident and prevent attackers from causing further damage.

Some important containment tactics focus on compromised accounts, authentication sessions, exposed API keys, and malicious network connections.

## 1. Disable Compromised User Accounts

**Disabling compromised user accounts** means temporarily preventing an account from authenticating and accessing organizational resources.

If an attacker steals an employee's username and password, they may use the compromised account to access company systems.

The security team can disable the account to prevent further unauthorized access.

### Example

Imagine an attacker steals an employee's Active Directory credentials.

The security team:

1. Identifies the compromised account.
2. Disables the account in Active Directory.
3. Investigates suspicious login activity.
4. Resets the account's password before safely re-enabling it.

**Purpose:** Prevent attackers from continuing to use compromised credentials.

## 2. Revoke Sessions and Refresh Tokens

Before understanding this technique, let's understand two important terms.

- **Session:** An authenticated connection that allows a user to access an application without entering their password every time.
- **Refresh token:** A credential that allows an application to obtain a new access token without requiring the user to log in again.

**Revoking sessions and refresh tokens** means invalidating existing authenticated sessions and preventing refresh tokens from being used to obtain new access tokens.

### Why Is This Important?

Imagine an attacker successfully logs into an employee's Microsoft 365 account and steals an authentication token.

Even if the employee changes their password, the attacker's existing session or token might remain valid, depending on the identity provider and token configuration.

The security team should:

1. Identify the compromised account.
2. Revoke its active sessions.
3. Revoke refresh tokens where supported.
4. Require the user to authenticate again.
5. Investigate suspicious account activity.

**Purpose:** Prevent attackers from continuing to access systems through previously authenticated sessions or stolen tokens.

## 3. Rotate Exposed API Keys

First, let's understand what an API key is.

An **API key** is a credential used to authenticate an application or service when communicating with an API.

For example, an application might use an API key to access a cloud service or database.

**Rotating exposed API keys** means replacing compromised or leaked API keys with new ones and disabling the old keys.

### Example

Imagine a developer accidentally uploads an API key to a public GitHub repository.

An attacker discovers the key and uses it to access a cloud service.

The security team should:

1. Identify the exposed API key.
2. Revoke or disable the compromised key.
3. Generate a new API key.
4. Update applications and services to use the new key.
5. Review logs for unauthorized API activity.

**Purpose:** Prevent attackers from continuing to use exposed API credentials.

## 4. Block Malicious IP Addresses and Domains at Firewall and DNS Layer

Security teams can block malicious IP addresses and domains to prevent compromised systems from communicating with attacker-controlled infrastructure.

This can be done at two important layers:

### 4.1 Firewall Layer

A **firewall** monitors and controls network traffic based on configured security rules.

Security teams can create firewall rules to block communication with known malicious IP addresses.

**Example:**

An infected computer communicates with a command-and-control (C2) server at `203.0.113.50`.

The security team creates a firewall rule to block traffic to that IP address.

**Purpose:** Prevent infected systems from communicating with known malicious IP addresses.

### 4.2 DNS Layer

**DNS (Domain Name System)** translates domain names into IP addresses.

Security teams can block malicious domains using DNS filtering or DNS sinkholing.

**Example:**

An infected computer attempts to connect to:

`malicious-example.com`

The DNS security system blocks the domain or redirects the request to a controlled destination.

As a result, the infected computer cannot resolve the malicious domain normally.

**Purpose:** Prevent systems from accessing known malicious domains.

## 5. Comparison of Containment Tactics

| Containment Tactic                 | Main Purpose                            | Example                                               |
| ---------------------------------- | --------------------------------------- | ----------------------------------------------------- |
| Disable compromised accounts       | Stop unauthorized account access        | Disable a stolen Active Directory account             |
| Revoke sessions and refresh tokens | Terminate existing authenticated access | Revoke an attacker's stolen Microsoft 365 session     |
| Rotate exposed API keys            | Replace compromised API credentials     | Revoke a leaked GitHub API key and generate a new one |
| Block malicious IP addresses       | Stop communication with malicious IPs   | Block a C2 server using firewall rules                |
| Block malicious domains            | Prevent access to malicious websites    | Block a phishing domain using DNS filtering           |

## 6. Important Security+ SY0-701 Exam Points

Remember these concepts:

1. **Disable compromised accounts:** Prevent attackers from continuing to authenticate using compromised accounts.
2. **Revoke sessions and refresh tokens:** Terminate existing authenticated access and prevent token renewal.
3. **Rotate exposed API keys:** Replace compromised API credentials with new ones.
4. **Firewall blocking:** Prevent network communication with known malicious IP addresses.
5. **DNS filtering:** Prevent systems from resolving or accessing known malicious domains.

## 7. Practice Questions

### Question 1

A security analyst discovers that an attacker has compromised an employee's Active Directory account. Which action would BEST prevent the attacker from continuing to authenticate using that account?

A. Update the firewall rules.

B. Disable the compromised account.

C. Rotate the company's API keys.

D. Update the antivirus software.

**Answer: B — Disable the compromised account.**

**Explanation:** Disabling the account prevents further authentication using that account.

### Question 2

An attacker steals an employee's authentication token and continues accessing Microsoft 365 even after the employee changes their password. What should the security team do?

A. Revoke active sessions and refresh tokens.

B. Block all company IP addresses.

C. Reinstall the employee's operating system.

D. Delete the employee's email account.

**Answer: A — Revoke active sessions and refresh tokens.**

**Explanation:** Existing sessions and tokens may remain valid after a password change. Revoking them helps terminate the attacker's authenticated access.

### Question 3

A developer accidentally publishes an API key in a public GitHub repository. What should the security team do FIRST?

A. Ignore the exposed key.

B. Revoke the compromised API key.

C. Disable the company's firewall.

D. Delete all GitHub repositories.

**Answer: B — Revoke the compromised API key.**

**Explanation:** The exposed key should be invalidated so attackers cannot continue using it.

### Question 4

An infected computer repeatedly communicates with a known malicious command-and-control server. Which security control can block traffic to the server's IP address?

A. DNS filtering

B. Firewall rules

C. Password expiration

D. File encryption

**Answer: B — Firewall rules.**

**Explanation:** Firewalls can block network traffic to known malicious IP addresses.

### Question 5

A security team wants to prevent employees' computers from accessing a known phishing domain. Which technique would be MOST appropriate?

A. DNS filtering

B. Password rotation

C. Disk encryption

D. Account creation

**Answer: A — DNS filtering.**

**Explanation:** DNS filtering can block the resolution of known malicious domains.

## Easy Way to Remember

- **Disable accounts** = Stop compromised users from logging in.
- **Revoke sessions and tokens** = Kick attackers out of existing sessions.
- **Rotate API keys** = Replace leaked credentials.
- **Block IP addresses** = Stop communication with malicious IPs.
- **Block domains** = Prevent access to malicious domains.
