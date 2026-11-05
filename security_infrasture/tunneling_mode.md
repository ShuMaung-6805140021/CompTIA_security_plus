# IPsec Tunnel Mode

## 1. What Is Tunnel Mode?

Tunnel Mode is one of the two operating modes of IPsec.

Its main purpose is to protect the entire original IP packet by encapsulating it inside a new IP packet.

An IP packet contains two main parts:

```text
+-------------------+----------------------+
|     IP Header     |        Payload       |
+-------------------+----------------------+
```

- IP Header = Contains source and destination IP addresses.
- Payload = Contains the actual data being transmitted.

In Tunnel Mode, IPsec protects the entire original IP packet, not just its payload.

## 2. How Does Tunnel Mode Work?

Imagine two company offices:

- Office A: Bangkok
- Office B: Singapore

They want to communicate securely over the internet using an IPsec VPN.

### Step 1: Original IP Packet

Office A creates an IP packet:

```text
+-------------------+----------------------+
| Original IP Header|        Data          |
+-------------------+----------------------+
```

For example:

- Source IP: 192.168.1.10
- Destination IP: 192.168.2.10

### Step 2: IPsec Encapsulates the Original Packet

IPsec ESP takes the entire original IP packet and protects it.

The original IP packet becomes the protected inner packet.

### Step 3: A New IP Header Is Added

IPsec adds a new outer IP header.

```text
+------------------+--------------------------------+
| New IP Header    | Encrypted Original IP Packet   |
+------------------+--------------------------------+
```

For example:

- New source IP: Office A's public IP.
- New destination IP: Office B's public IP.

The original packet is encapsulated inside the new packet.

### Step 4: Packet Travels Through the Internet

The protected packet travels from Office A's VPN gateway to Office B's VPN gateway.

### Step 5: Receiving Gateway Decrypts the Packet

Office B's VPN gateway:

1. Receives the protected packet.
2. Verifies its integrity and authenticity.
3. Decrypts the original IP packet.
4. Removes the outer IP header and IPsec protection information.
5. Forwards the original packet to the destination network.

## 3. Why Is Tunnel Mode Useful?

Tunnel Mode is especially useful for connecting different networks securely.

For example:

- Bangkok office network: 192.168.1.0/24
- Singapore office network: 192.168.2.0/24

The two office networks communicate through an IPsec VPN tunnel.

Benefits:

- Protects the entire original IP packet.
- Hides the original internal IP header from observers along the internet path when ESP encryption is used.
- Commonly used in Site-to-Site VPNs.
- Allows private networks to communicate securely over public networks.

## 4. Transport Mode vs Tunnel Mode

| Feature            | Transport Mode                | Tunnel Mode                |
| ------------------ | ----------------------------- | -------------------------- |
| Protection         | Original packet payload       | Entire original IP packet  |
| Original IP Header | Remains visible               | Encapsulated and protected |
| New IP Header      | No additional outer IP header | Adds a new outer IP header |
| Overhead           | Generally lower               | Generally higher           |
| Common Usage       | Host-to-host                  | Site-to-site VPN           |

## 5. When Is Tunnel Mode Used?

Tunnel Mode is commonly used in:

### 1. Site-to-Site VPN

- Connects two company networks securely over the internet.
- Example: Connecting a Bangkok office network to a Singapore office network.

### 2. Remote Access VPN

- Allows an individual employee's device to connect securely to a company's private network.
- Many IPsec remote-access implementations use Tunnel Mode.

### 3. Network-to-Network Communication

- Protects communication between different private networks using VPN gateways.

## 6. Important Points for CompTIA Security+

- Tunnel Mode is one of the two IPsec operating modes.
- It protects the entire original IP packet.
- It encapsulates the original IP packet inside a new IP packet.
- It adds a new outer IP header.
- The outer header contains the VPN gateway IP addresses.
- The original IP header is protected and hidden from observers along the internet path when ESP encryption is used.
- It is commonly used in Site-to-Site VPNs.
- It generally has more overhead than Transport Mode.

### Easy Way to Remember

- Transport Mode = Protects the payload while keeping the original IP header visible.
- Tunnel Mode = Protects the entire original IP packet by putting it inside a new IP packet.

Think of it like this:

- Transport Mode = Lock the contents of a package.
- Tunnel Mode = Put the entire original package inside another locked package.
