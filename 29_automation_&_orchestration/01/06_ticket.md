# What Is a Ticket in Cybersecurity?

In cybersecurity, a **ticket** is a digital record of an issue, security alert, or task that needs investigation or action.

Think of it as a **task or incident report assigned to someone in an organization.**

## Example: A SOC Analyst Receives a Security Ticket

Imagine an employee downloads a suspicious file, and the EDR detects malware.

The security system automatically creates a ticket in a ticketing system such as **Jira Service Management** or **ServiceNow**.

The ticket might contain:

| Field       | Example                           |
| ----------- | --------------------------------- |
| Ticket ID   | INC-1025                          |
| Title       | Malware detected                  |
| Severity    | High                              |
| Description | Suspicious file detected on PC-05 |
| Assigned to | SOC Analyst                       |
| Status      | Open                              |
| Priority    | Urgent                            |

## How Does a SOC Analyst Use a Ticket?

1. **Ticket created:** SIEM detects suspicious activity and creates a ticket.
2. **Ticket assigned:** The ticket is assigned to a SOC analyst.
3. **Investigation:** The analyst investigates the suspicious activity.
4. **Response:** The analyst takes appropriate security actions.
5. **Resolution:** The analyst documents the findings and closes the ticket.

## Common Ticket Statuses

| Status      | Meaning                                 |
| ----------- | --------------------------------------- |
| Open        | A new issue needs attention.            |
| In Progress | Someone is investigating it.            |
| Pending     | Waiting for more information or action. |
| Resolved    | The issue has been addressed.           |
| Closed      | The ticket is completed.                |

## Ticket vs Alert vs Incident

These three terms are important for SOC analysts.

| Term         | Meaning                                                              |
| ------------ | -------------------------------------------------------------------- |
| **Alert**    | A notification that something suspicious happened.                   |
| **Incident** | A security event that requires investigation or response.            |
| **Ticket**   | A record used to track the investigation and resolution of an issue. |

### Easy Way to Remember

- **Alert** = Something suspicious happened!
- **Incident** = We need to investigate this!
- **Ticket** = Record and track the work until it is resolved.

## Common Ticketing Platforms

- **ServiceNow:** IT service management and security incident tracking.
- **Jira Service Management:** Ticket management and IT service management.

For a SOC analyst, understanding ticketing systems is important because they help organize investigations, assign responsibilities, track incidents, and document security responses.

Clarify alert, incident, and ticket relationshipsAdd a realistic ticket investigation example
