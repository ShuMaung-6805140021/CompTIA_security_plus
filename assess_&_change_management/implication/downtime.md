Downtime is a period when a system, application, network, or service is unavailable or cannot perform its intended function.

In CompTIA Security+, downtime is important when planning changes because updates, maintenance, and upgrades can temporarily interrupt services.

1. Simple example

- Imagine a company has a website that customers use to buy products.
- The time when customers cannot use the website is called downtime.

2. Common causes of downtime
   | Cause | Example |
   |---|---|
   | Software updates | Restarting a server after installing patches |
   | Hardware failure | A failed hard drive stops a server from working |
   | Network failure | A router failure disconnects users from the internet |
   | System upgrades | Taking a database offline to upgrade its version |
   | Cyberattacks | Ransomware makes business systems unavailable |
   | Misconfiguration | An incorrect firewall rule blocks access to a service |

3. Planned vs. unplanned downtime
   ## Planned downtime

- Downtime scheduled in advance for maintenance, updates, or upgrades.
- Example: An IT team schedules server maintenance from 1:00 AM to 2:00 AM when few employees are working.

## Unplanned downtime

- Unexpected service interruption caused by failures, attacks, or mistakes.
- Example: A power failure suddenly shuts down a company's server.

4. How can administrators reduce downtime?

- 1. Scheduled maintenance windows: Perform changes during periods of low activity.
- 2. Backups: Back up important data before making changes.
- 3. Testing: Test updates in a non-production environment before deploying them.
- 4. Redundancy: Use backup systems so another system can take over if one fails.
- 5. Rollback plan: Prepare a way to restore the previous working configuration if a change fails.
- 6. Monitoring: Monitor systems after changes to detect problems quickly.

These practices help maintain availability and reduce the impact on users.

## 5. Downtime vs. Restricted Activities

| Downtime                                   | Restricted Activities                                                                      |
| ------------------------------------------ | ------------------------------------------------------------------------------------------ |
| A system or service is unavailable.        | Specific actions are limited.                                                              |
| Users may be unable to access the service. | Users may still access some functions.                                                     |
| Example: A website is completely offline.  | Example: A website is online, but users cannot make purchases during a database migration. |

Security Importance:
Downtime affects availability and may interrupt business operations, reduce productivity, and cause financial losses.
