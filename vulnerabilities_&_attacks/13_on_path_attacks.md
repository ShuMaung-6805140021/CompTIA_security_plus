# On-Path Attack – CompTIA Security+

## Definition

An On-Path Attack (formerly commonly called a Man-in-the-Middle or MITM attack) occurs when an attacker secretly positions themselves between two communicating parties to intercept, monitor, or manipulate their communication.

**In simple words:**
On-Path Attack = An attacker secretly gets between two communicating devices and can intercept or modify the data being exchanged.

**Main Goal:** Steal sensitive information, intercept communications, or modify transmitted data.

## How Does an On-Path Attack Work?

1. A computer sends a request to a server.
2. An attacker positions themselves between the computer and the server.
3. Communication passes through the attacker's system.
4. The attacker intercepts the communication.
5. The attacker may read, steal, or modify the transmitted information.

## Examples

1. Public Wi-Fi Attack
   - An attacker positions themselves between a user's device and the internet.
   - The attacker intercepts network traffic.
   - Sensitive information may be exposed if communication is not properly encrypted.

2. ARP Spoofing (ARP Poisoning)
   - ARP maps IP addresses to MAC addresses on a local network.
   - An attacker sends forged ARP messages.
   - The attacker's MAC address becomes associated with another device's IP address, such as the default gateway.
   - The attacker may intercept or manipulate network communication.

3. DNS Spoofing
   - An attacker manipulates DNS responses.
   - Users may be redirected to malicious IP addresses.
   - Users may unknowingly visit fake websites and expose their credentials.

## What Can an Attacker Do?

1. Eavesdropping – Secretly listening to communication between two parties.
2. Credential Theft – Stealing usernames and passwords.
3. Data Modification – Changing information while it is being transmitted.
4. Session Hijacking – Stealing session tokens to take over an authenticated session.
5. Transaction Manipulation – Modifying financial transactions or other transmitted information.

## Security Risks

1. Confidentiality – Attackers may read sensitive information.
2. Integrity – Attackers may modify transmitted information.
3. Authentication – Attackers may impersonate one of the communicating parties.

## Security Best Practices

- Use HTTPS to encrypt communication.
- Use VPNs when appropriate, especially on untrusted networks.
- Use WPA2/WPA3 to protect wireless networks.
- Validate digital certificates.
- Implement Multi-Factor Authentication (MFA).
- Monitor networks for suspicious activity.

## On-Path Attack vs. Device Spoofing

- On-Path Attack: An attacker positions themselves between communicating parties to intercept or modify communication.
- Device Spoofing: An attacker impersonates a legitimate device to gain trust or unauthorized access.

**Important:** Device spoofing can be used as a technique to facilitate an on-path attack.

## Key Point

On-Path Attack = An attacker secretly positions themselves between two communicating parties to intercept, monitor, or modify transmitted data.
