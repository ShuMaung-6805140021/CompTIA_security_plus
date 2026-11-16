Ping Flood (ICMP Flood)

Definition:
A type of DoS attack in which an attacker sends an excessive
number of ICMP Echo Request (ping) packets to a target system
to overwhelm its network resources.

How it works:

1. The attacker sends massive numbers of ICMP Echo Requests.
2. The target receives and processes the requests.
3. The target generates ICMP Echo Replies.
4. Network bandwidth and system resources become exhausted.
5. Legitimate users may experience service disruption.

ICMP Messages:

- Echo Request: Requests a response from another device.
- Echo Reply: Responds to an Echo Request.

Prevention:

- Firewall filtering
- ICMP rate limiting
- IDS/IPS
- DDoS protection services

Main Objective:
To overwhelm the target with excessive ICMP traffic
and make its services unavailable.
