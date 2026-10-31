# Privilege Escalation (Privilege Elevation)

## Definition

Privilege Escalation occurs when an attacker gains permissions or privileges beyond what they are normally authorized to have.

For example, a normal user gains administrator or root-level privileges and can perform actions that are normally restricted.

## Types of Privilege Escalation

### 1. Vertical Privilege Escalation

Occurs when an attacker gains a higher level of privileges than they currently have.

**Example:**

1. Attacker starts with a normal user account.
2. Attacker exploits a system vulnerability.
3. Attacker gains administrator privileges.
4. Attacker can now access restricted files or modify system settings.

**Example:** Normal User → Administrator → Root

### 2. Horizontal Privilege Escalation

Occurs when an attacker gains unauthorized access to another user's account or resources at the same privilege level.

**Example:**

1. Attacker gains access to User A's account.
2. Attacker exploits an application vulnerability.
3. Attacker accesses User B's private information.
4. Both accounts have the same privilege level.

**Example:** User A → User B

## Vertical vs. Horizontal Privilege Escalation

| Feature         | Vertical                 | Horizontal                               |
| --------------- | ------------------------ | ---------------------------------------- |
| Meaning         | Gains higher privileges  | Gains access to another user's resources |
| Privilege level | Increases                | Remains the same                         |
| Example         | User → Administrator     | User A → User B                          |
| Main target     | Higher-level permissions | Other users' accounts or data            |

## Prevention Methods

1. **Principle of Least Privilege:** Give users only the permissions they need.
2. **Patch Management:** Regularly update operating systems and applications.
3. **Multi-Factor Authentication (MFA):** Add another layer of authentication.
4. **Access Control:** Properly configure user permissions.
5. **Security Monitoring:** Monitor unusual privilege changes.

## Important Exam Points (CompTIA Security+)

- **Privilege Escalation:** Gaining unauthorized privileges.
- **Vertical Escalation:** Moving from a lower privilege level to a higher one.
- **Horizontal Escalation:** Accessing another user's resources at the same privilege level.
- **Root:** The highest-privileged account in Unix/Linux.
- **Administrator:** A highly privileged account in Windows.

## Easy Way to Remember

- **Vertical = Going UP:** Normal User → Administrator.
- **Horizontal = Moving SIDEWAYS:** User A → User B.
