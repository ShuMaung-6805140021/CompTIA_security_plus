Restricted activities means temporarily limiting certain actions, operations, or access when making changes to an IT system to prevent errors, data loss, security problems, or service disruptions.

In CompTIA Security+, this concept is related to the technical implications of changes.

1. Simple example

- Imagine a company is upgrading its database server.
- Before the upgrade, employees can read, create, update, and delete customer records.
- During the upgrade, the administrator temporarily prevents employees from modifying records.

## Why restrict these activities?

If employees modify records during a database migration, their changes might not transfer correctly to the new database. Restricting modifications helps maintain data consistency.

2. Common examples of restricted activities

| Situation           | Restricted Activity             | Reason                                 |
| ------------------- | ------------------------------- | -------------------------------------- |
| Database migration  | Creating or modifying records   | Prevent data inconsistencies           |
| Firewall upgrade    | Changing firewall rules         | Avoid unexpected configuration changes |
| Server maintenance  | Logging in as a regular user    | Reduce interference with maintenance   |
| Security incident   | Accessing a compromised account | Prevent further damage                 |
| Software deployment | Installing additional software  | Avoid compatibility problems           |
| Network maintenance | Making configuration changes    | Prevent unexpected outages             |
