# Blackhole / Sinkhole

**Blackhole** and **Sinkhole** are network security techniques used to redirect or discard unwanted network traffic. They are often used to mitigate DDoS attacks and contain malicious traffic.

Although the terms are sometimes used interchangeably, they have different meanings.

## 1. What is a Blackhole?

A **Blackhole** is a network destination or routing mechanism that silently drops incoming traffic instead of forwarding it to its intended destination.

Think of it as a black hole in space: anything that enters disappears.

**How it works:**

1. A network identifies malicious or unwanted traffic.
2. The network routes that traffic to a blackhole destination.
3. The blackhole discards the packets.
4. The unwanted traffic never reaches the original destination.

**Example:** During a DDoS attack, a network administrator uses a blackhole route to discard traffic destined for an attacked IP address.

## 2. What is a Sinkhole?

A **Sinkhole** is a network security technique that redirects suspicious or malicious traffic to a controlled destination for monitoring, analysis, or containment.

Instead of simply dropping traffic, a sinkhole can capture information about the traffic.

**How it works:**

1. A security system identifies suspicious traffic.
2. The traffic is redirected to a controlled sinkhole server.
3. Security analysts examine the incoming traffic.
4. They investigate the source, behavior, and potential threats.

**Example:** An infected computer attempts to communicate with a malicious Command and Control (C2) server. A DNS sinkhole redirects the domain to a controlled server instead.

## 3. Blackhole vs Sinkhole

| Term             | Blackhole                                    | Sinkhole                                 |
| ---------------- | -------------------------------------------- | ---------------------------------------- |
| Main Purpose     | Discard unwanted traffic                     | Redirect suspicious traffic              |
| Traffic Handling | Drops packets                                | Redirects packets                        |
| Monitoring       | Generally does not inspect discarded traffic | Can monitor and analyze traffic          |
| Common Use       | DDoS mitigation                              | Malware detection and containment        |
| Result           | Traffic is discarded                         | Traffic reaches a controlled destination |

## 4. Important Terminology

| Term                     | Meaning                                                          |
| ------------------------ | ---------------------------------------------------------------- |
| Blackhole Routing        | Routing traffic to a destination where packets are discarded.    |
| Sinkhole Server          | A controlled server that receives redirected traffic.            |
| DNS Sinkhole             | Redirects malicious domain requests to a controlled IP address.  |
| C2 (Command and Control) | Infrastructure used by attackers to control compromised devices. |
| Traffic Redirection      | Sending network traffic to a different destination.              |
| Packet Dropping          | Discarding network packets instead of forwarding them.           |
