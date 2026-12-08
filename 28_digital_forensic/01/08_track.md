# User Activity Logs in Digital Forensics

**User Activity Logs** are records that track activities performed by users on a computer, network, or system.

They help answer the most important questions in a forensic investigation:

1. **Who** did it?
2. **What** did they do?
3. **Where** did they do it?
4. **When** did they do it?

### In Simple English

User activity logs are records that show what users did on a system, which accounts they used, where the activities occurred, and when they happened.

---

## 1. Four Important Questions

| Question | Meaning                            | Example                   |
| -------- | ---------------------------------- | ------------------------- |
| Who?     | Which user performed the activity? | Username: `administrator` |
| What?    | What action did the user perform?  | Deleted a file            |
| Where?   | Where did the activity happen?     | Computer: `PC-01`         |
| When?    | When did the activity happen?      | 10:30 AM, December 8      |

---

## 2. Examples of User Activity Logs

- **Login Logs:** Record successful and failed login attempts.
- **File Access Logs:** Record when users access, modify, or delete files.
- **Application Logs:** Record activities performed inside applications.
- **Windows Event Logs:** Record operating system and security events.
- **Command History:** May show commands previously executed by a user.
- **Browser History:** Records websites visited by users.

---

## 3. Example: Investigating a Suspicious User

Imagine a company suspects that an employee accessed confidential files without permission.

Investigators examine the user activity logs:

| Time     | User | Activity                       | Computer |
| -------- | ---- | ------------------------------ | -------- |
| 09:00 AM | john | Successful login               | PC-01    |
| 09:15 AM | john | Opened confidential.pdf        | PC-01    |
| 09:30 AM | john | Copied confidential.pdf to USB | PC-01    |
| 09:45 AM | john | Logged out                     | PC-01    |

From these records, investigators can establish a timeline of the user's activities.

---

## 4. Important Windows Forensics Tools

| Tool                   | Purpose                                               |
| ---------------------- | ----------------------------------------------------- |
| Event Viewer           | Examine Windows Event Logs.                           |
| PowerShell             | Investigate system and user activity.                 |
| Autopsy                | Analyze digital evidence and user activity artifacts. |
| Eric Zimmerman's Tools | Examine Windows forensic artifacts.                   |

---

## 5. Important Exam Points

Remember these four questions:

- **WHO** = Which user performed the activity?
- **WHAT** = What action was performed?
- **WHERE** = Where did the activity occur?
- **WHEN** = When did the activity occur?

### Exam Tip

**Question: What is the purpose of User Activity Logs in digital forensics?**

**Answer:**

To reconstruct user activities and establish who performed an action, what they did, where it happened, and when it happened.

---

### Key Takeaway

User Activity Logs help forensic investigators reconstruct events, establish timelines, and understand suspicious user behavior during a security incident.
