# Authentication Logs

**Authentication Logs** record events related to verifying a user's identity when they try to access a system, application, or network.

They help investigators understand **who attempted to log in, whether authentication was successful, and what authentication-related activities occurred.**

## Examples of Authentication Logs

| Event                     | Example of Activity                                                          | What the Log Records                                           |
| ------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **Successful Login**      | A user enters the correct username and password                              | Username, login time, IP address, and login result             |
| **Failed Login Attempts** | A user enters an incorrect password                                          | Username, time, source IP address, and failure reason          |
| **Password Changes**      | A user changes their account password                                        | Account name, time of change, and whether it succeeded         |
| **MFA Prompts**           | A user receives a one-time password (OTP) or authentication approval request | MFA method, time, and whether verification succeeded or failed |
| **Privilege Elevations**  | A user requests administrator or elevated permissions                        | User account, requested privilege, time, and result            |

## Practical Examples

### 1. Successful Login

A user successfully logs into a system:

```plaintext
User: John
Event: Successful Login
Source IP: 192.168.1.10
Time: 09:00 AM
Result: Success
```

### 2. Failed Login Attempts

An attacker repeatedly tries to guess an account password:

```plaintext
User: admin
Event: Failed Login
Source IP: 192.168.1.50
Attempt 1: 09:01 AM
Attempt 2: 09:02 AM
Attempt 3: 09:03 AM
Result: Authentication Failed
```

This pattern may indicate a **brute-force attack**.

### 3. Password Changes

An employee changes their account password:

```plaintext
User: Sarah
Event: Password Changed
Time: 10:00 AM
Result: Success
```

### 4. MFA Prompts

A user receives a multi-factor authentication request:

```plaintext
User: David
Event: MFA Challenge
Method: Authenticator App
Time: 10:15 AM
Result: Approved
```

### 5. Privilege Elevations

A standard user requests administrator privileges:

```plaintext
User: John
Event: Privilege Elevation
Requested Privilege: Administrator
Time: 11:00 AM
Result: Granted
```

## Why Are Authentication Logs Important?

1. **Detect brute-force attacks:** Identify repeated failed login attempts.
2. **Identify suspicious logins:** Detect unusual login locations, times, or IP addresses.
3. **Investigate compromised accounts:** Find evidence of unauthorized account access.
4. **Monitor privilege changes:** Identify suspicious attempts to obtain administrator permissions.
5. **Support security investigations:** Build a timeline of authentication-related activities.

## Remember for Exams

| Term                    | Meaning                                                               |
| ----------------------- | --------------------------------------------------------------------- |
| **Successful Login**    | A user successfully verifies their identity                           |
| **Failed Login**        | A user fails to authenticate                                          |
| **Password Changes**    | Records when an account password is changed                           |
| **MFA Prompts**         | Records multi-factor authentication requests and results              |
| **Privilege Elevation** | A user obtains higher-level permissions, such as administrator access |

**Easy way to remember:** Authentication Logs answer:

- **WHO** tried to authenticate?
- **WHEN** did they try?
- **WAS** authentication successful or unsuccessful?
- **HOW** did they authenticate?

**Important distinction:** Authentication Logs record identity verification events, while Logical Access Logs record access to digital resources. A successful login does not necessarily mean the user accessed a particular file or database.
