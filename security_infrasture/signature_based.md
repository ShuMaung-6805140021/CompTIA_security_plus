## Signature-Based IDS (Signature-Based Intrusion Detection System)

- Definition: Signature-based IDS is an intrusion detection method that analyzes network traffic or system activities by comparing them against a database of known attack signatures (patterns).

- Its main purpose is to identify known attacks by matching suspicious activities against previously identified attack patterns.

1. How Does Signature-Based IDS Work?

1. Monitors network traffic or system activities.
1. Collects and analyzes the data.
1. Compares the collected data against a database of known attack signatures.
1. If a matching signature is found, the IDS identifies the activity as a potential attack.
1. Generates a security alert.

1. Example
   Imagine an attacker attempts to exploit a known vulnerability in a company's web server.

- The IDS monitors incoming network traffic.
- It analyzes the packets.
- It compares the traffic against its database of known attack signatures.
- It finds a matching attack pattern.
- The IDS generates a security alert.

Signature-based IDS can detect known attacks but may fail to detect new or previously unknown attacks if their signatures are not in its database.
