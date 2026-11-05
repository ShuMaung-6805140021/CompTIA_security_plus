## NIDS (Network-based Intrusion Detection System)

- Definition: NIDS is a security system responsible for monitoring network traffic to detect unauthorized network access, suspicious activities, and potential cyberattacks.
- Its main purpose is to detect and alert, not automatically block attacks.

1. How does NIDS work?
1. Monitors network traffic passing through a network segment.
1. Analyzes network packets.
1. Identifies suspicious or malicious activities.
1. Generates alerts when potential attacks are detected.
1. Security administrators investigate the alerts.

1. Example
   Imagine a company has an internal network:

- An attacker tries to scan multiple ports on the company's network using Nmap.
- NIDS detects unusual port-scanning activities.
- NIDS generates an alert.
- The SOC analyst investigates the suspicious activity.
- Important: NIDS detects the attack but does not normally block the attacker's traffic.
