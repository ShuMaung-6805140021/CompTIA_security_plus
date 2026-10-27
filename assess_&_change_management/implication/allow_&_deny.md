In cybersecurity, allow lists and deny lists are security controls that determine what is permitted and what is blocked in a system or network.

The easiest way to understand them is to imagine a security guard at a university entrance.

- Allow list: Only people on the approved list can enter.
- Deny list: Everyone can enter except people on the blocked list, assuming they meet other entry requirements.

1. Allow list (whitelist)
   An allow list contains the applications, IP addresses, devices, users, or activities that are explicitly permitted.

Anything not on the list is blocked by default, when the system is configured to enforce a default-deny policy.

Why is it useful?

- Reduces the risk of unauthorized software running.
- Helps prevent malware from executing.
- Gives administrators more control over which applications are used.

## Security+ exam tip: Allow listing is often associated with a default-deny approach: allow what is approved and block everything else.

2. Deny list (blocklist)

- A deny list contains specific applications, IP addresses, users, devices, or activities that are explicitly prohibited.
- Other items may be permitted, depending on the system's other security rules.
- Note: The IP addresses above are documentation examples, not real-world threat indicators.

## Why is it useful?

- Blocks known malicious IP addresses.
- Prevents specific unauthorized applications or devices from accessing resources.
- Helps security teams respond to known threats quickly.

## Security+ exam tip: Deny listing is often associated with a default-allow approach, where specific prohibited items are blocked and other items may be permitted. This does not mean every item not listed is automatically authorized under all security policies.
