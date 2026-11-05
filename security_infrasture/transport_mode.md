# IPsec Transport Mode

## 1. What Is Transport Mode?

Transport Mode is one of the two operating modes of IPsec.

Its main purpose is to protect the data (payload) inside an IP packet while keeping the original IP header visible.

An IP packet contains two main parts:

```text
+-------------------+----------------------+
|     IP Header     |        Payload       |
+-------------------+----------------------+
```

- IP Header = Contains information such as source and destination IP addresses.
- Payload = Contains the actual data being transmitted.

Transport Mode protects the payload but keeps the original IP header.

## 2. How Does Transport Mode Work?

Imagine your laptop sends data to a company server.

Original IP packet:

```text
+-------------------+----------------------+
|     IP Header     |         Data         |
+-------------------+----------------------+
```

After applying IPsec Transport Mode using ESP:

```text
+-------------------+----------------------+
|     IP Header     |    Encrypted Data    |
+-------------------+----------------------+
```

What happens?

1. Your laptop creates an IP packet.
2. IPsec ESP protects the packet's payload.
3. The original IP header remains visible.
4. The packet travels through the network.
5. The receiving device verifies and decrypts the protected data.

Important:

- The original IP header is not encrypted in Transport Mode.
- ESP adds its own header and trailer to the packet.
- The payload is encrypted when ESP encryption is used.

## 3. Why Does Transport Mode Have Less Overhead?

Transport Mode generally adds less overhead because it does not add a new outer IP header.

### Transport Mode

```text
+-------------------+----------------------+
| Original IP Header|   Protected Payload  |
+-------------------+----------------------+
```

- Reuses the original IP header.
- Does not encapsulate the entire original IP packet.
- Generally adds less overhead.

### Tunnel Mode

```text
+----------------+-------------------------------+
| New IP Header  | Protected Original IP Packet  |
+----------------+-------------------------------+
```

- Adds a new outer IP header.
- Encapsulates the entire original IP packet.
- Generally adds more overhead.

Transport Mode can be useful when dealing with MTU constraints because it generally adds fewer bytes than Tunnel Mode.

## 4. What Is MTU?

MTU stands for Maximum Transmission Unit.

It is the maximum size of a packet that can be transmitted over a network link without fragmentation.

Example:

Imagine a network link has an MTU of 1500 bytes.

- Original IP packet = 1400 bytes.
- IPsec adds extra security information.
- The resulting packet becomes larger.

If the resulting packet exceeds the MTU, fragmentation or other packet-size handling may be necessary.

Transport Mode generally adds less overhead than Tunnel Mode, helping reduce this problem.

## 5. When Is Transport Mode Used?

Transport Mode is commonly used for:

- Host-to-host communication.
- Direct communication between two servers.
- Situations where the original IP addresses should remain in the IP header.
- Situations where reducing packet overhead is useful.

Important:
Transport Mode is not specifically designed for client-to-site VPNs. Remote-access VPNs commonly use Tunnel Mode, although implementations can vary.

## 6. Transport Mode vs Tunnel Mode

| Feature            | Transport Mode                | Tunnel Mode                |
| ------------------ | ----------------------------- | -------------------------- |
| Protection         | Original packet payload       | Entire original IP packet  |
| Original IP Header | Remains visible               | Encapsulated inside        |
| New IP Header      | No additional outer IP header | Adds a new outer IP header |
| Overhead           | Generally lower               | Generally higher           |
| Common Usage       | Host-to-host                  | Site-to-site VPN           |

### Easy Way to Remember

- Transport Mode = Protects the data inside the original IP packet.
- Tunnel Mode = Protects the entire original IP packet by encapsulating it inside another packet.
