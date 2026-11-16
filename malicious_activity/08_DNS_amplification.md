# DNS Amplification Attack

A **DNS Amplification Attack** is a type of DDoS attack in which an attacker sends DNS queries to publicly accessible DNS servers using a spoofed IP address belonging to the victim.

The DNS servers send their much larger responses to the victim, overwhelming its network bandwidth and potentially making its services unavailable.

**Key concept:** Small DNS requests generate much larger DNS responses.

## 1. How does a DNS Amplification Attack work?

1. The attacker identifies publicly accessible DNS servers.
2. The attacker sends DNS queries to those servers.
3. The attacker **spoofs the source IP address**, replacing their own IP address with the victim's IP address.
4. DNS servers receive the queries and process them.
5. DNS servers send large DNS responses to the victim's IP address.
6. The victim receives massive amounts of DNS traffic.
7. The victim's network bandwidth becomes overwhelmed, causing service disruption.

## 2. What does IP Spoofing mean?

**IP Spoofing** is a technique in which an attacker falsifies the source IP address in a network packet to make it appear as if the packet originated from another device.

In DNS Amplification:

- Attacker's real IP: Hidden or not used as the packet's apparent source.
- Spoofed source IP: Victim's IP address.
- DNS response destination: Victim's IP address.

## 3. Why is it called Amplification?

Amplification means increasing the amount or size of something.

In this attack:

- The attacker sends a small DNS query.
- The DNS server generates a much larger DNS response.
- The victim receives significantly more traffic than the attacker originally sent.

For example:

**Illustrative example:**

- DNS request sent: 50 bytes.
- DNS response received: 2,500 bytes.
- Amplification: 50×.

_Note: These are illustrative numbers, not fixed DNS response sizes._

The attacker can repeat this process using multiple DNS servers to generate a large volume of traffic against one victim.

## 4. Important Terminology

| Term              | Meaning                                                                             |
| ----------------- | ----------------------------------------------------------------------------------- |
| DNS               | Domain Name System, which translates domain names into IP addresses.                |
| DNS Query         | A request sent to a DNS server for DNS information.                                 |
| DNS Response      | The answer returned by a DNS server.                                                |
| IP Spoofing       | Falsifying the source IP address of a network packet.                               |
| Amplification     | Generating a larger response from a smaller request.                                |
| Open DNS Resolver | A DNS server that accepts queries from clients beyond its intended trusted network. |
| Reflection        | Sending responses from third-party servers to a victim using a spoofed source IP.   |

## 5. DNS Amplification vs DNS Reflection

| Term                           | Explanation                                                                |
| ------------------------------ | -------------------------------------------------------------------------- |
| DNS Reflection                 | DNS servers send responses to the victim instead of the attacker.          |
| DNS Amplification              | DNS servers generate responses much larger than the original requests.     |
| DNS Reflection + Amplification | Combines both techniques to flood the victim with amplified DNS responses. |
