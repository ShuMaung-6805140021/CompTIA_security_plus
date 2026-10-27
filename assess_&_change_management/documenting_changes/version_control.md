## Version Control in Documenting Changes

**Definition:**

Version control is a process of tracking and managing changes to files, configurations, code, or documents over time. It allows administrators to see what changed, who changed it, when it changed, and sometimes why the change was made.

In CompTIA Security+, version control helps organizations document changes, track configuration history, and restore an earlier version when a change causes problems.

1. Simple example

- Imagine a network administrator changes a firewall configuration.
- Version 1: The original firewall configuration.
- Version 2: A new rule is added to allow HTTPS traffic.
- Version 3: Another rule is added to restrict access to an internal server.

### If Version 3 causes a problem, the administrator can compare it with earlier versions and restore a known-good configuration if appropriate

### Benefits of Version Control

| Benefit         | Explanation                                       | Example                                                   |
| --------------- | ------------------------------------------------- | --------------------------------------------------------- |
| Change tracking | Records how a file changes over time.             | Identify when a firewall rule was added.                  |
| Accountability  | Helps identify who made a change.                 | Find which administrator modified a configuration.        |
| Comparison      | Shows differences between versions.               | Compare old and new configuration files.                  |
| Rollback        | Helps restore an earlier version.                 | Restore a known-good configuration after a failed update. |
| Collaboration   | Helps multiple administrators coordinate changes. | Team members review changes before deployment.            |
| Audit support   | Provides a history that can support reviews.      | Auditors review configuration changes.                    |

### Common Version Control Tools

- **Git:** Tracks changes to files and configurations.
- **GitHub:** Hosts Git repositories and supports collaboration.
- **GitLab:** Provides Git-based version control and collaboration features.
- **Ansible:** Manages system configurations and can work with version-controlled files.

### Version Control vs. Backup

- **Version control:** Tracks changes and helps compare or restore earlier versions.
- **Backup:** Creates copies of data for recovery after loss, corruption, or failure.

**Security+ Exam Tip:**

Version control helps document changes, maintain a history, compare configurations, support accountability, and roll back problematic changes. It should be used alongside appropriate backups and access controls.
