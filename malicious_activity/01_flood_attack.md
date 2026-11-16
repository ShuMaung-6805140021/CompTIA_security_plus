Flood Attack

Definition:
A specialized type of Denial-of-Service (DoS) attack that attempts
to send an extremely large volume of packets or requests to a
single server or host to overwhelm its resources.

How it works:

1. The attacker sends excessive traffic to the target.
2. The target attempts to process the incoming traffic.
3. The target's resources become exhausted.
4. Legitimate users cannot access the service.

Common Types:

- SYN Flood: Sends excessive TCP SYN packets.
- UDP Flood: Sends excessive UDP packets.
- ICMP Flood: Sends excessive ICMP Echo Request packets.
- HTTP Flood: Sends excessive HTTP requests.
- DNS Flood: Sends excessive DNS queries.

Objective:
To exhaust bandwidth, CPU, memory, or connection resources
and make the service unavailable.

Prevention:

- Rate Limiting
- Firewalls
- IDS/IPS
- Load Balancing
- DDoS Protection Services
