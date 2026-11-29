# Log Archiving

**Log Archiving** is the process of storing log files for long-term retention so they can be accessed and reviewed in the future.

Organizations generate large amounts of logs from servers, firewalls, applications, endpoints, cloud platforms, and other systems.

Instead of keeping all logs in active monitoring systems forever, organizations archive older logs for future investigations, compliance requirements, auditing, and forensic analysis.

## 1. What Is Log Archiving?

Log archiving involves moving older log data from active storage to long-term storage.

For example, a company collects firewall logs every day.

- Recent logs are stored in active storage for security monitoring.
- Older logs are transferred to archival storage.
- Archived logs can be retrieved when needed for investigations or audits.

**Why do organizations archive logs?**

- To maintain historical records of system activities.
- To support security investigations.
- To meet legal and regulatory requirements.
- To reduce the amount of data stored in expensive active storage.
- To support digital forensics.
- To provide evidence during security incidents.

## 2. Common Log Archiving Methods

| Method                         | Description                                                                                           |
| ------------------------------ | ----------------------------------------------------------------------------------------------------- |
| Local Storage                  | Stores archived logs on local servers or storage devices.                                             |
| Network Attached Storage (NAS) | Stores logs on centralized network storage.                                                           |
| Cloud Storage                  | Stores archived logs using cloud services such as Amazon S3 or Azure Blob Storage.                    |
| Offline Storage                | Stores logs on disconnected storage devices to protect them from unauthorized access or cyberattacks. |
| Tape Storage                   | Uses magnetic tapes for long-term data retention and backup.                                          |

## 3. Example of Log Archiving

Suppose an organization generates firewall logs every day.

```text id="b6n2vx"
January 2026:
Firewall logs → Active Storage

February 2026:
Older January logs → Archive Storage

March 2026:
Older February logs → Archive Storage
```

The organization keeps recent logs available for immediate monitoring and moves older logs into long-term storage.

If a security incident occurs in March, analysts can retrieve January logs to investigate suspicious activities.

### Security Example

Suppose an attacker compromised a company's server two months ago, but the organization only discovered the incident today.

1. The security team identifies suspicious server activity.
2. Analysts need historical logs from two months ago.
3. The team retrieves archived server logs.
4. Analysts examine login activities, IP addresses, and timestamps.
5. They identify when the attacker first accessed the server.
6. They investigate the attacker's activities and determine the extent of the compromise.

Without log archiving, the organization might not have enough historical information to investigate the incident.

## 4. Important Log Archiving Concepts

| Concept           | Meaning                                                                                            |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| Log Retention     | The length of time an organization keeps log data.                                                 |
| Archiving         | Moving older logs into long-term storage.                                                          |
| Active Storage    | Storage used for frequently accessed and actively monitored logs.                                  |
| Cold Storage      | Lower-cost storage intended for data that is accessed infrequently.                                |
| Data Integrity    | Ensuring archived logs have not been modified or corrupted.                                        |
| Encryption        | Protecting archived logs by converting data into an unreadable format without the appropriate key. |
| Access Control    | Restricting who can view, modify, or delete archived logs.                                         |
| Immutable Storage | Storage designed to prevent data modification or deletion during a defined retention period.       |
| Compliance        | Following legal, regulatory, and organizational requirements for retaining records.                |

## 5. Security Best Practices for Log Archiving

Organizations should protect archived logs because attackers may try to delete or modify historical records to hide their activities.

Important practices include:

- Encrypt archived logs.
- Restrict access to authorized personnel.
- Use immutable storage when appropriate.
- Maintain backups of important archived logs.
- Verify log integrity using hashes or digital signatures.
- Define appropriate log retention policies.
- Monitor access to archived log storage.
- Test log retrieval procedures regularly.

## 6. Important Concepts for CompTIA Security+

**Remember for the exam:**

- Log archiving stores older logs for long-term retention.
- Archived logs are useful for security investigations, digital forensics, auditing, and compliance.
- Log retention defines how long an organization keeps logs.
- Immutable storage helps prevent unauthorized modification or deletion.
- Encryption protects archived logs from unauthorized access.
- Access controls restrict who can access archived logs.
- Cloud storage, NAS, and tape storage are common archiving options.

**Important distinction:**

| Term            | Meaning                                                            |
| --------------- | ------------------------------------------------------------------ |
| Log Aggregation | Collecting logs from multiple sources into a centralized location. |
| Log Monitoring  | Continuously reviewing logs to detect suspicious activities.       |
| Log Retention   | Keeping logs for a defined period.                                 |
| Log Archiving   | Moving older logs into long-term storage.                          |
| Log Analysis    | Examining logs to identify patterns, errors, and security threats. |

**Easy way to remember:**

- **Aggregation:** Collect logs.
- **Monitoring:** Watch logs.
- **Analysis:** Examine logs.
- **Retention:** Keep logs.
- **Archiving:** Store old logs for the future.
