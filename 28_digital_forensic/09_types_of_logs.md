# Types of User Authentication Logs

User authentication logs are records that help investigators understand how users access a computer, network, or system.

There are three important types:

1. **Access & Accounting Logs**
2. **Authentication Logs**
3. **Audit Logs**

Each type provides different information about user activities.

---

## 1. Access & Accounting Logs

**Access & Accounting Logs** record information about users' access to systems and track how system resources are used.

### In Simple English

They help answer:

- Who accessed the system?
- When did they access it?
- How long did they use it?
- What resources did they use?

### Examples

- User login and logout times
- Session duration
- Network usage
- Data transferred
- Resources accessed
- Remote access records

### Example

An employee accesses a company's VPN.

The access and accounting logs might record:

| Information      | Example      |
| ---------------- | ------------ |
| Username         | john         |
| IP Address       | 192.168.1.10 |
| Login Time       | 09:00 AM     |
| Logout Time      | 05:00 PM     |
| Session Duration | 8 hours      |
| Data Transferred | 500 MB       |

### Why Is It Important?

Investigators can use these records to understand when users accessed systems and how they used system resources.

---

## 2. Authentication Logs

**Authentication Logs** record attempts to verify a user's identity when accessing a system.

### In Simple English

They help answer:

- Who tried to log in?
- Was the login successful or unsuccessful?
- When did the login attempt happen?
- Which authentication method was used?

### Examples

- Successful login attempts
- Failed login attempts
- Incorrect passwords
- Multi-factor authentication (MFA) attempts
- Account lockouts
- SSH authentication attempts

### Example

An attacker attempts to access a Windows computer using an incorrect password several times.

The authentication logs might show:

| Time     | Username | Event         | Result     |
| -------- | -------- | ------------- | ---------- |
| 09:00 AM | admin    | Login attempt | Failed     |
| 09:01 AM | admin    | Login attempt | Failed     |
| 09:02 AM | admin    | Login attempt | Failed     |
| 09:05 AM | admin    | Login attempt | Successful |

### Why Is It Important?

Investigators can identify:

- Brute-force attacks
- Unauthorized login attempts
- Suspicious login activity
- Compromised accounts

### Useful Windows Event IDs

| Event ID | Meaning                                    |
| -------- | ------------------------------------------ |
| 4624     | Successful account logon                   |
| 4625     | Failed account logon                       |
| 4634     | Account logged off                         |
| 4648     | Logon attempted using explicit credentials |
| 4740     | User account locked out                    |

---

## 3. Audit Logs

**Audit Logs** record activities performed by users and systems to provide accountability and support security investigations.

### In Simple English

They help answer:

- What actions did the user perform?
- What files did they access?
- What settings did they change?
- What security-related activities occurred?

### Examples

- File access and modification
- File deletion
- Changes to user permissions
- Account creation or deletion
- Security policy changes
- Changes to system configuration

### Example

An employee accesses a confidential company folder and deletes an important document.

The audit logs might record:

| Time     | User | Activity      | Object           |
| -------- | ---- | ------------- | ---------------- |
| 10:00 AM | john | Accessed file | confidential.pdf |
| 10:05 AM | john | Modified file | confidential.pdf |
| 10:10 AM | john | Deleted file  | confidential.pdf |

### Why Is It Important?

Investigators can determine what actions users performed and identify suspicious or unauthorized activities.

### Useful Windows Event IDs

| Event ID | Meaning                                 |
| -------- | --------------------------------------- |
| 4663     | An attempt was made to access an object |
| 4660     | An object was deleted                   |
| 4670     | Permissions on an object were changed   |
| 4720     | User account created                    |
| 4726     | User account deleted                    |

---

## 4. Comparison of the Three Types

| Type                     | Main Purpose                          | Key Question                                 |
| ------------------------ | ------------------------------------- | -------------------------------------------- |
| Access & Accounting Logs | Track access and resource usage       | Who accessed the system and how was it used? |
| Authentication Logs      | Record identity verification attempts | Was the login successful or failed?          |
| Audit Logs               | Track user and system activities      | What actions were performed?                 |

---

## 5. Easy Way to Remember for Exams

### 1. Access & Accounting Logs

**WHO accessed the system, and HOW did they use it?**

Tracks sessions, access times, and resource usage.

### 2. Authentication Logs

**WAS the user successfully authenticated?**

Tracks successful and failed login attempts.

### 3. Audit Logs

**WHAT did the user do?**

Tracks file access, deletion, permission changes, and other activities.

---

## 6. Important Exam Scenario

Imagine an employee logs into a company computer, accesses confidential documents, and deletes a file.

- **Access & Accounting Logs:** Show when the employee accessed the system and how long the session lasted.
- **Authentication Logs:** Show whether the employee successfully logged in.
- **Audit Logs:** Show which files the employee accessed or deleted.

### Key Takeaway

All three log types work together to help digital forensic investigators reconstruct user activities and investigate suspicious behavior.
