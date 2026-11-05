# ARP (Address Resolution Protocol) & ARP Table

## 1. Definition of ARP

**ARP (Address Resolution Protocol)** is a protocol used to discover the MAC address associated with a known IPv4 address on a local network.

Its main purpose is to resolve an IPv4 address into a MAC address so that devices can communicate over an Ethernet network.

**Example:**

A computer knows the destination IPv4 address (`192.168.1.20`) but does not know its MAC address.

ARP helps discover the MAC address associated with that IPv4 address.

## 2. What Is an ARP Table?

**ARP Table** is a table maintained by a computer, router, or other Layer 3 device that stores the relationship between IPv4 addresses and MAC addresses.

Its main purpose is to store IP-to-MAC mappings so that devices do not need to send a new ARP Request every time they communicate with the same local device.

## 3. How Does ARP Work?

Imagine two computers connected to the same LAN.

| Device | IPv4 Address | MAC Address       |
| ------ | ------------ | ----------------- |
| PC 1   | 192.168.1.10 | AA:AA:AA:AA:AA:01 |
| PC 2   | 192.168.1.20 | BB:BB:BB:BB:BB:02 |

PC 1 wants to send data to PC 2.

However, PC 1 knows PC 2's IPv4 address but does not know its MAC address.

**Step 1: PC 1 Checks Its ARP Table**

- PC 1 checks whether it already has the MAC address associated with `192.168.1.20`.
- If the entry exists and is valid, PC 1 uses the stored MAC address.
- If the entry does not exist, PC 1 sends an ARP Request.

**Step 2: PC 1 Broadcasts an ARP Request**

PC 1 sends a broadcast message asking:

"Who has IP address 192.168.1.20? Please tell me your MAC address."

The ARP Request is sent to the broadcast MAC address:

`FF:FF:FF:FF:FF:FF`

**Step 3: PC 2 Sends an ARP Reply**

PC 2 recognizes that the requested IP address belongs to it.

PC 2 replies:

"My IP address is 192.168.1.20, and my MAC address is BB:BB:BB:BB:BB:02."

**Step 4: PC 1 Updates Its ARP Table**

PC 1 stores the discovered IP-to-MAC mapping in its ARP Table.

**Step 5: PC 1 Sends the Ethernet Frame**

PC 1 can now send the Ethernet frame using PC 2's MAC address as the destination MAC address.

## 4. Example of an ARP Table

| IPv4 Address | MAC Address       | Interface |
| ------------ | ----------------- | --------- |
| 192.168.1.20 | BB:BB:BB:BB:BB:02 | Ethernet  |
| 192.168.1.30 | CC:CC:CC:CC:CC:03 | Ethernet  |
| 192.168.1.1  | DD:DD:DD:DD:DD:01 | Ethernet  |

**Explanation:**

- `192.168.1.20` corresponds to MAC address `BB:BB:BB:BB:BB:02`.
- `192.168.1.30` corresponds to MAC address `CC:CC:CC:CC:CC:03`.
- `192.168.1.1` corresponds to the MAC address of the local router (default gateway).

The computer stores these mappings so it does not need to send a new ARP Request every time it communicates with the same local device.

## 5. What Happens When PC 1 Communicates with a Different Network?

Imagine:

- PC 1: `192.168.1.10`
- Destination Server: `8.8.8.8`
- Default Gateway: `192.168.1.1`

PC 1 wants to communicate with Google's DNS server (`8.8.8.8`).

Does PC 1 need to discover Google's MAC address?

**No!**

Because `8.8.8.8` is outside PC 1's local network.

Instead:

1. PC 1 determines that `8.8.8.8` is in a different network.
2. PC 1 identifies its default gateway (`192.168.1.1`).
3. PC 1 checks its ARP Table for the default gateway's MAC address.
4. If the mapping is missing, PC 1 sends an ARP Request to discover the gateway's MAC address.
5. PC 1 sends the Ethernet frame to the router's MAC address.
6. The router forwards the packet toward the destination network.

**Important:** When communicating with a remote network, your computer uses the MAC address of its default gateway as the destination MAC address of the local Ethernet frame, not the remote server's MAC address.

## 6. ARP Table vs CAM Table

| ARP Table                                                       | CAM Table                                                          |
| --------------------------------------------------------------- | ------------------------------------------------------------------ |
| Maps IPv4 addresses to MAC addresses.                           | Maps MAC addresses to switch ports and VLANs.                      |
| Used by computers, routers, and Layer 3 devices.                | Used by Ethernet switches.                                         |
| Helps identify the MAC address associated with an IPv4 address. | Helps identify which switch port should receive an Ethernet frame. |
| Example: `192.168.1.10` → `AA:AA:AA:AA:AA:01`                   | Example: `AA:AA:AA:AA:AA:01` → `Fa0/1`                             |

**Remember:**

- ARP Table = IP Address → MAC Address.
- CAM Table = MAC Address → Switch Port.

## 7. How to View the ARP Table

**Windows:**

```bash
arp -a
```

Displays the current ARP cache entries.

**Linux (including Kali Linux):**

```bash
ip neigh
```

Displays neighboring devices and their IP-to-MAC mappings.

You can also use:

```bash
arp -a
```

**Cisco Router:**

```bash
show ip arp
```

Displays the router's IPv4 ARP table.

## 8. Important ARP Terms

| Term            | Explanation                                                                                                          |
| --------------- | -------------------------------------------------------------------------------------------------------------------- |
| ARP             | Address Resolution Protocol.                                                                                         |
| ARP Request     | Broadcast message asking which device owns a particular IPv4 address.                                                |
| ARP Reply       | Response containing the requested MAC address.                                                                       |
| ARP Cache       | Temporary storage of IP-to-MAC address mappings.                                                                     |
| ARP Table       | Table containing IP-to-MAC address mappings.                                                                         |
| Default Gateway | Router interface used to reach other networks.                                                                       |
| ARP Spoofing    | Attack in which an attacker sends fake ARP messages to associate their MAC address with another device's IP address. |

## 9. Important CCNA / CompTIA Security+ Exam Notes

- ARP = Address Resolution Protocol.
- Resolves IPv4 addresses into MAC addresses on a local network.
- ARP Request uses a broadcast MAC address (`FF:FF:FF:FF:FF:FF`).
- ARP Reply normally uses unicast communication.
- ARP Table stores IPv4-to-MAC address mappings.
- Devices use ARP Cache to avoid repeatedly broadcasting ARP Requests.
- For remote networks, a host resolves the MAC address of its default gateway.
- ARP is associated with IPv4, while IPv6 uses Neighbor Discovery Protocol (NDP).
- ARP Spoofing is a common Layer 2 attack.

## 10. Summary

**ARP:** Resolves an IPv4 address into a MAC address.

**ARP Table:** Stores IPv4-to-MAC address mappings.

**ARP Request:** Asks which device owns a particular IPv4 address.

**ARP Reply:** Provides the requested MAC address.

**Remember the process:**

PC knows destination IPv4 address → Checks ARP Table → Sends ARP Request if necessary → Receives ARP Reply → Learns MAC Address → Sends Ethernet Frame.

**Exam Tip:** If a question asks how a computer discovers the MAC address associated with a known IPv4 address, the answer is **ARP (Address Resolution Protocol)**.
