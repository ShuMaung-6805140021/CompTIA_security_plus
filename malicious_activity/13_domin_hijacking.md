# Domain Hijacking

**Definition:**

Domain Hijacking is an attack in which an attacker gains unauthorized control over a domain name by changing its registration information or domain management settings without the original owner's consent.

The attacker may transfer the domain to another registrar, change its ownership information, or modify its DNS settings.

**Key Concept:**
An attacker takes control of someone else's registered domain name without permission.

## 1. How does Domain Hijacking work?

1. An attacker targets a registered domain name.
2. The attacker obtains unauthorized access to the domain owner's registrar account.
3. The attacker changes the domain registration details or DNS settings.
4. The domain may be transferred to another registrar or controlled by the attacker.
5. Visitors may be redirected to malicious websites.
6. The legitimate domain owner may lose control of the domain.

## 2. What can attackers do after hijacking a domain?

| Malicious Activity  | Explanation                                                       |
| ------------------- | ----------------------------------------------------------------- |
| Website Redirection | Redirect visitors to malicious websites.                          |
| Phishing            | Create fake websites to steal usernames and passwords.            |
| Email Interception  | Manipulate DNS or mail-related records to redirect email traffic. |
| Reputation Abuse    | Use the legitimate domain's reputation to deceive users.          |
| Website Disruption  | Make the legitimate website unavailable.                          |

## 3. Domain Hijacking vs DNS Cache Poisoning

| Feature     | Domain Hijacking                                          | DNS Cache Poisoning                               |
| ----------- | --------------------------------------------------------- | ------------------------------------------------- |
| Main Target | Domain registration or management account                 | DNS resolver cache                                |
| Technique   | Unauthorized changes to domain ownership or settings      | Injecting false DNS records                       |
| Control     | Attacker gains control of the domain or its configuration | Attacker corrupts cached DNS information          |
| Result      | Domain may be controlled by the attacker                  | Users may be redirected to incorrect IP addresses |

## 4. Important Terminology

| Term              | Meaning                                                                  |
| ----------------- | ------------------------------------------------------------------------ |
| Domain Name       | A human-readable website address, such as example.com.                   |
| Domain Registrar  | An organization that manages domain name registrations.                  |
| Registrant        | The person or organization that legally registers a domain name.         |
| DNS Records       | Records that provide information about a domain, such as its IP address. |
| Domain Transfer   | Moving a domain registration from one registrar to another.              |
| Registrar Account | An account used to manage domain registration and settings.              |
| WHOIS             | A service used to look up domain registration information.               |

## 5. How to prevent Domain Hijacking

- MFA: Enable multi-factor authentication on registrar accounts.
- Strong Passwords: Use unique and strong passwords.
- Registrar Lock: Prevent unauthorized domain transfers.
- Registry Lock: Add additional protection against unauthorized changes at the registry level.
- Account Monitoring: Monitor suspicious changes to domain registration and DNS settings.
- Access Control: Restrict who can manage domain settings.
