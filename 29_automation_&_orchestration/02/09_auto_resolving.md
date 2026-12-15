# Auto-Resolving Tickets

## 1. What is Auto-Resolving Tickets?

**Auto-resolving tickets** is the process of automatically completing and resolving security tickets when predefined conditions have been satisfied.

In simple English:

Instead of a SOC analyst manually performing every routine action and updating every ticket, the automation system performs approved tasks, checks whether the problem has been fixed, and updates the ticket automatically.

Think of it this way:

- **Security system:** Detects a problem.
- **Automation system:** Performs an approved action to address it.
- **Verification process:** Checks whether the problem has been resolved.
- **Ticketing system:** Updates or closes the ticket.

The main purpose is to reduce repetitive manual work and allow SOC analysts to focus on more complicated security incidents.

**Important distinction:** Resolving a ticket does not always mean deleting evidence or removing the original security alert. The ticket should retain a record of what happened and what actions were taken.

## 2. Why Do Organizations Need Auto-Resolving Tickets?

Imagine a SOC receives hundreds of tickets every day.

Some tickets involve serious security incidents that require human investigation. Others involve routine problems that can be safely handled using predefined automation workflows.

For example:

- A monitoring alert reports that a service is temporarily unavailable.
- An approved workflow restarts the service.
- The monitoring system confirms that the service is running normally.
- The ticket is automatically resolved.

### Without Auto-Resolving

- Analysts spend time performing repetitive tasks.
- Tickets may remain open even after problems are fixed.
- SOC teams have more administrative work.
- Analysts have less time for complicated investigations.

### With Auto-Resolving

- Routine issues can be handled automatically.
- Tickets can be updated after successful recovery.
- Analysts spend less time on repetitive work.
- Open-ticket backlogs can be reduced.

## 3. How Does Auto-Resolving Tickets Work?

Let's understand this through a realistic SOC scenario.

**Scenario: A company server temporarily stops responding.**

### Step-by-Step Workflow

1. **Step 1: Monitoring system detects a problem**

   A monitoring system detects that a company server is not responding.

2. **Step 2: Ticket is created**

   SIEM or an integrated ticketing system creates a ticket containing information about the affected server.

3. **Step 3: SOAR starts an automation workflow**

   SOAR receives the alert and follows predefined rules to determine whether an approved recovery action can be performed.

4. **Step 4: Automation performs the recovery action**

   The workflow restarts the affected service, if the action is authorized and safe.

5. **Step 5: System verifies the result**

   The monitoring system checks whether the service is running normally again.

6. **Step 6: Ticket is automatically resolved**

   If the service has recovered and all required conditions are satisfied, the ticketing system updates the ticket to Resolved or Closed, depending on the organization's workflow.

### Example Ticket

**Ticket ID:** INC-2045

**Status:** Resolved

| Field            | Information                |
| ---------------- | -------------------------- |
| Title            | Server Service Unavailable |
| Affected system  | SERVER-01                  |
| Detected by      | Monitoring System          |
| Automated action | Service restarted          |
| Verification     | Service running normally   |
| Resolution       | Automatically resolved     |

_Illustrative example, not a real incident._

## 4. What Types of Tickets Can Be Automatically Resolved?

Some routine issues can be resolved through predefined workflows.

| Situation                 | Automated Action               | Resolution Condition                                            |
| ------------------------- | ------------------------------ | --------------------------------------------------------------- |
| Temporary service failure | Restart an approved service    | Service responds normally                                       |
| Expired temporary access  | Revoke temporary access        | Access is no longer active                                      |
| Quarantined malware       | Record the containment action  | Required checks confirm containment                             |
| Resolved monitoring alert | Update the ticket              | Monitoring confirms normal operation                            |
| Duplicate ticket          | Link it to the original ticket | Duplicate is documented and no separate investigation is needed |

**Important:** These are examples of possible workflows, not actions that should always be automated. Security teams must verify that each action is appropriate and authorized.

## 5. Understanding Resolved vs. Closed Tickets

These two statuses are related but may have different meanings.

| Status   | Meaning                                                           |
| -------- | ----------------------------------------------------------------- |
| Resolved | The issue has been addressed, and a resolution has been recorded. |
| Closed   | The ticket has completed the organization's closure process.      |

For example:

1. SOAR restarts a service successfully.
2. The ticket is marked **Resolved**.
3. The team reviews the resolution or waits for a defined period.
4. The ticket is marked **Closed**.

Some ticketing platforms use these statuses differently. Always follow the organization's ticket lifecycle.

## 6. How Does Automation Logic Resolve Tickets?

Automation systems use predefined conditions to determine when a ticket can be resolved.

For example:

```python
service_running = True
recovery_verified = True

if service_running and recovery_verified:
    ticket_status = "Resolved"
else:
    ticket_status = "In Progress"

print("Ticket Status:", ticket_status)
```

### Understanding the Logic

| Condition                                   | Ticket Status |
| ------------------------------------------- | ------------- |
| Service is running AND recovery is verified | Resolved      |
| Service is not running                      | In Progress   |
| Recovery has not been verified              | In Progress   |

This is a simplified educational example, not a production ticketing integration.

The important idea is:

**IF the required resolution conditions are satisfied, THEN automatically update the ticket to Resolved.**

## 7. Real-World Example: Without vs. With Automation

| Without Auto-Resolving                            | With Auto-Resolving                                        |
| ------------------------------------------------- | ---------------------------------------------------------- |
| Analyst manually performs routine recovery tasks. | Automation performs approved recovery actions.             |
| Analyst checks whether the issue is fixed.        | System verifies recovery automatically.                    |
| Analyst manually updates ticket status.           | Ticket status is updated automatically.                    |
| Tickets may remain open after recovery.           | Successfully resolved tickets can be closed automatically. |
| Analysts spend time on repetitive tasks.          | Analysts have more time for complex investigations.        |

## 8. Important Considerations

Auto-resolving tickets is useful, but it can introduce risks if implemented incorrectly.

### A. Incorrect Resolution

The system might close a ticket even though the underlying problem still exists.

Example:

A server responds after restarting, but the malware that caused the problem is still present.

If the ticket is closed too early, the organization may overlook an ongoing security threat.

### B. Insufficient Verification

An automation system should not assume that an action succeeded just because it was executed.

For example:

- Restarting a service does not guarantee that it is working properly.
- Quarantining a file does not necessarily mean the entire malware infection has been contained.

### C. Over-Automation

Some security incidents require human investigation and judgment.

For example, a confirmed ransomware incident should not automatically be closed simply because one infected file was quarantined.

### D. Missing Documentation

The ticket should retain important information, including:

- What problem was detected.
- What automated actions were performed.
- When the actions occurred.
- Whether recovery was verified.
- Why the ticket was resolved.

### E. Human Approval

Sensitive actions may require approval from a SOC analyst or incident response team before execution or closure.

**Important:** Auto-resolving should only happen when the system has sufficient evidence that the issue has been addressed and the organization's closure conditions have been met.

## 9.

Remember:

**Auto-Resolving Tickets = Automatically updating or closing tickets after predefined resolution conditions have been successfully satisfied.**

### Key Benefits

1. Reduces repetitive manual work.
2. Saves SOC analysts' time.
3. Reduces unnecessary open tickets.
4. Improves ticket management efficiency.
5. Allows analysts to focus on complex security incidents.

### Memory Trick

| Automation Action | Remember                                             |
| ----------------- | ---------------------------------------------------- |
| Auto-creating     | Create the ticket.                                   |
| Auto-prioritizing | Decide how urgent it is.                             |
| Auto-assigning    | Decide who handles it.                               |
| Auto-resolving    | Confirm the problem is fixed and resolve the ticket. |

---
