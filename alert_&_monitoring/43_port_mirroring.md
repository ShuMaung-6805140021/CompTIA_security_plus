# **Port Mirroring – Networking and Cybersecurity (Security+)**

**Port Mirroring** is a network switch feature that copies network traffic from one or more switch ports (or VLANs) and sends the copied traffic to another designated port for monitoring and analysis.

It allows network administrators and security analysts to inspect network traffic without interrupting normal communication.

Port mirroring is also commonly called **SPAN (Switched Port Analyzer)** on Cisco devices.

## **1. Why Is Port Mirroring Used?**

Port mirroring is used for:

1. **Network Monitoring:** Observe traffic flowing through network devices.
2. **Troubleshooting:** Identify network connectivity and performance problems.
3. **Security Analysis:** Investigate suspicious network activity.
4. **Packet Capture:** Capture packets using tools such as Wireshark.
5. **Intrusion Detection:** Send copied traffic to an IDS for analysis.

## **2. How Does Port Mirroring Work?**

Imagine a switch with three connected devices:

- PC1 sends network traffic.
- PC2 receives network traffic.
- A monitoring computer runs Wireshark.

Without port mirroring, the monitoring computer may not see traffic exchanged between PC1 and PC2 because a switch normally forwards unicast traffic only to the appropriate destination port.

With port mirroring enabled:

1. PC1 sends traffic to PC2.
2. The switch forwards the original traffic to PC2.
3. The switch creates a copy of the traffic.
4. The copied traffic is sent to the monitoring port.
5. The monitoring computer captures and analyzes the packets.

[Switch Port Analyzer (SPAN) | Israr Uddin](https://images.openai.com/static-rsc-4/YZat9VH-FDV7bDyJaUZwfIidG7uN5FSF4G0qfTg09AOfQYXKZ_APfrtPKI06SwAHuNGgPF8kgHiD5Ky2ZHK_VkCrXz4byl_xsLk88GpQhfN6PEYAl1Un9tazZc4Ks8TULxvJvmHbGLMFLyB9n_woGDcV5dOZzMolrppu3YcBg7c?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/israr78_networking-ccnp-networkeducation-activity-7381627959394152450-MJML?utm_source=chatgpt.com)

**Important:** Port mirroring copies traffic. It does not normally redirect or interrupt the original traffic.

## **3. Important Port Mirroring Terminology**

| Term             | Meaning                                                 |
| ---------------- | ------------------------------------------------------- |
| Source Port      | The port whose traffic is being copied.                 |
| Destination Port | The port that receives the copied traffic.              |
| Monitoring Port  | Another name for the destination port.                  |
| SPAN             | Switched Port Analyzer; Cisco's port mirroring feature. |
| VLAN Mirroring   | Copies traffic associated with a selected VLAN.         |
| Packet Capture   | Recording network packets for analysis.                 |

## **4. Port Mirroring with Wireshark**

A common cybersecurity monitoring setup:

- Network switch: Copies traffic using port mirroring.
- Monitoring computer: Receives copied traffic.
- Wireshark: Captures and analyzes packets.

[Packet Analysis With Wireshark & tcpdump - Project Security](https://images.openai.com/static-rsc-4/r9jZqAHBvEwmDQ07uEUXdRbY362rnw6sJuXb0AvPQN93jcZE41DX2Aa39Yj6_rN6GtdEGQNpyg8av_7KkGa6fZT9qLroJoAFohXZzQEGkVPLwQcxCeA8fyTIRxTSUSyjL6eAXiHwkOqCnsLd4XlTdHo-4ynG3x16qNtfb2WxIjs?purpose=inline)

[docs.projectsecurity.io](https://docs.projectsecurity.io/na101/packetanalysiswithwireshark/?utm_source=chatgpt.com)

For example, a security analyst wants to investigate suspicious communication between two computers.

They can configure port mirroring on the switch and use Wireshark to inspect the copied traffic.

## **5. Port Mirroring vs. Network TAP**

Both technologies provide network traffic to monitoring tools, but they work differently.

| Port Mirroring                                                        | Network TAP                                                                       |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Uses a switch feature to copy traffic.                                | Uses a physical device inserted into a network connection.                        |
| Configured through the switch.                                        | Usually installed physically on the network link.                                 |
| May drop mirrored packets if the destination port becomes overloaded. | Generally provides more reliable traffic visibility, depending on the TAP design. |
| Often uses existing network equipment.                                | Requires additional hardware.                                                     |

## **6. Advantages and Disadvantages**

**Advantages:**

- Allows network traffic monitoring.
- Helps troubleshoot network problems.
- Supports IDS and packet analysis.
- Does not normally interrupt original traffic.
- Can use existing switch infrastructure.

**Disadvantages:**

- High traffic volume may overwhelm the destination port.
- Configuration mistakes may result in missing traffic.
- Monitoring ports can expose sensitive network information.
- Requires appropriate access to switch configuration.

## **7. Important Security+ Exam Points**

Remember these concepts:

- **Port Mirroring:** Copies network traffic to a monitoring port.
- **SPAN:** Cisco's implementation of port mirroring.
- **Source Port:** The port being monitored.
- **Destination Port:** The port receiving copied traffic.
- **Wireshark:** Analyzes captured network packets.
- **IDS:** Can inspect mirrored traffic to detect suspicious activity.
- **Network TAP:** A physical device that provides a copy of network traffic for monitoring.

## **8. Practice Question**

**Question:**

A security analyst wants to capture traffic between two computers connected to the same network switch. The analyst configures the switch to copy traffic from one port to another port connected to a computer running Wireshark.

Which technology is being used?

A. VLAN\
B. Port Mirroring\
C. NAT\
D. DHCP

Correct Answer: B. Port Mirroring

**Explanation:** Port mirroring copies traffic from selected switch ports to a monitoring port, allowing tools such as Wireshark to capture and analyze the packets.

## **9. Quick Revision**

| Concept          | Remember                                     |
| ---------------- | -------------------------------------------- |
| Port Mirroring   | Copies network traffic for monitoring.       |
| SPAN             | Cisco port mirroring feature.                |
| Source Port      | Original traffic comes from here.            |
| Destination Port | Receives copied traffic.                     |
| Wireshark        | Captures and analyzes packets.               |
| Network TAP      | Physical device for copying network traffic. |

**Exam Tip:** If a question mentions copying traffic from a switch port to a monitoring port so that Wireshark or an IDS can inspect it, the answer is most likely **Port Mirroring (SPAN)**.
