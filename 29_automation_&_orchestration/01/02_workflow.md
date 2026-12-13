## Without Automation

- Manual execution is slow, inconsistent, and error-prone

## Without Automation and Orchestration

- Steps execute in seconds, 24/7, with consistent precision

## Automation

- refers to a rule-based response to an event
- The pattern is always going to be the same
- When this trigger happen, I want you to perform this action.
- If user fails to login successfully five times in a row within one minute, and notify the help desk.
- That trigger is a failed login event and the action is the account lockout with a notification being sent.
- Automation is going to work best when the rules are clear.
- The inputs are predictable and the outcome you want is well-defined.
- Eg. tools => Tines, Torq, Splunk SOAR, Microsoft Sentinel

## Integration

- The connection that lets two tools or systems talk to each other on their own
- Integrations are typically going to be built using application programming interfaces known as APIs or buying webhooks or some kind of pre-built connectors that the vendor is usually going to ship with their product.
- Integrations are wiring behind the scenes that lets your SIEM tell your endpoint detection response platform to isolate a given host.
- It lets your firewall tell your ticketing system to open a ticket, and it lets your identity provider tell your human resource system.
- Without integration, automation only act inside a single tool.

##

- Automation handles rule-based decisions at each step, integrations carry data and commands between systems in workflow

## Workflow Building Best Practices

- Every step needs clear trigger and clear action
- Desing workflows for visibility(log every action that the automation is going to take so that you can audit it later on)
- Test workflows in safe environment befor deployment
