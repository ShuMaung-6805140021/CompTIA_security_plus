# Encapsulating Security Payload (ESP) – IPsec

## 1. What Is ESP?

ESP stands for Encapsulating Security Payload.

ESP is an IPsec protocol that protects IP communication by providing encryption, data integrity, authentication, and anti-replay protection.

The most important thing to remember:

ESP can encrypt data so unauthorized people cannot read it, while also providing other security protections.

## 2. Why Do We Need ESP?

Imagine your laptop sends sensitive information to a company server.

For example:

```text
Username: admin
Password: MySecret123
```

Without encryption, someone who intercepts the traffic might read the information.

ESP solves this problem by encrypting the protected data.

Before ESP:

```text
Password: MySecret123
```

After ESP:

```text
X7#kP9@qL2...
```

Only a device with the appropriate cryptographic keys can decrypt the protected data.

## 3. What Security Features Does ESP Provide?

ESP can provide four important security features.

| Security Feature       | Meaning                                              | Example                                                                         |
| ---------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------- |
| Confidentiality        | Encrypts data so unauthorized people cannot read it. | Attacker cannot read your password.                                             |
| Integrity              | Detects whether data has been modified.              | Attacker changes a payment amount, and verification fails.                      |
| Authentication         | Helps verify the packet's origin.                    | Receiver verifies that the packet came from someone possessing the correct key. |
| Anti-replay protection | Helps prevent captured packets from being reused.    | Attacker cannot successfully replay an old authenticated packet.                |

Important:
ESP's integrity and authentication protections depend on the selected algorithms and configuration. Modern authenticated encryption algorithms can provide encryption and integrity together.

## 4. How Does ESP Work?

Imagine two devices communicating:

- Device A = Sender
- Device B = Receiver

The process works like this:

**Step 1: Sender Creates an IP Packet**

Device A creates a packet containing data.

```text
+-------------------+----------------------+
|     IP Header     |        Payload       |
+-------------------+----------------------+
```

**Step 2: ESP Protects the Packet**

ESP adds its security information and encrypts the protected portion of the packet.

**Step 3: Packet Travels Through the Network**

The encrypted packet travels to Device B.

**Step 4: Receiver Verifies the Packet**

Device B checks the packet's integrity and authenticity when those protections are configured.

**Step 5: Receiver Decrypts the Data**

Device B uses the appropriate cryptographic key to decrypt the protected data.

Now Device B can access the original information.

## 5. Which Parts of the IP Packet Does ESP Encrypt?

This is important for understanding Transport Mode and Tunnel Mode.

### A. ESP Transport Mode

ESP encrypts the original IP packet's payload, along with the ESP trailer.

The original IP header remains visible.

```text
+------------------+------------------------------+
| Original IP      | ESP Header | Encrypted       |
| Header           |            | Payload + Trailer|
+------------------+------------------------------+
```

### B. ESP Tunnel Mode

ESP encrypts the entire original IP packet, including its original IP header.

A new outer IP header is added.

```text
+----------------+--------------------------------+
| New IP Header  | ESP Header | Encrypted         |
|                |            | Original IP Packet|
+----------------+--------------------------------+
```

**Remember:**

- Transport Mode = Protects the original packet's payload.
- Tunnel Mode = Protects the entire original IP packet.

## 6. What Is the Difference Between AH and ESP?

This is an important CompTIA Security+ topic.

| Feature         | AH                    | ESP                            |
| --------------- | --------------------- | ------------------------------ |
| Full Name       | Authentication Header | Encapsulating Security Payload |
| Encryption      | No                    | Yes                            |
| Data Integrity  | Yes                   | Yes, when configured           |
| Authentication  | Yes                   | Yes, when configured           |
| Anti-replay     | Yes                   | Yes                            |
| Confidentiality | No                    | Yes, when encryption is used   |
| Common Usage    | Less common           | Very common                    |

**Easy way to remember:**

- AH = Authentication and Integrity, but no encryption.
- ESP = Encryption plus other security protections.

## 7. What Is Anti-Replay Protection?

Imagine an attacker captures an old packet sent by your laptop.

The attacker tries to send the same packet again to the server.

This is called a Replay Attack.

ESP uses sequence numbers and anti-replay mechanisms to help detect and reject duplicate or replayed packets.

Example:

```text
Sender sends:

Packet 1  ----------> Server
Packet 2  ----------> Server
Packet 3  ----------> Server

Attacker captures Packet 2 and sends it again.

Packet 2  ----------> Server (Replay attempt)
```

The receiver can recognize that the packet has already been received and reject the replay attempt.

## 8. Important ESP Characteristics

| Feature            | Description                                    |
| ------------------ | ---------------------------------------------- |
| Full Name          | Encapsulating Security Payload                 |
| Protocol           | IPsec                                          |
| IP Protocol Number | 50                                             |
| Encryption         | Yes, when configured                           |
| Data Integrity     | Yes, when configured                           |
| Authentication     | Yes, when configured                           |
| Anti-replay        | Yes                                            |
| Main Purpose       | Protect IP packets and provide confidentiality |

Important:
ESP is commonly used in IPsec VPNs because it can provide encryption and other security protections.

### Important Points for CompTIA Security+

- ESP stands for Encapsulating Security Payload.
- ESP is one of the main IPsec protection protocols.
- ESP provides confidentiality through encryption.
- ESP can provide data integrity and authentication.
- ESP supports anti-replay protection.
- ESP uses sequence numbers to help detect replayed packets.
- ESP is IP protocol number 50, not TCP or UDP port 50.
- ESP is commonly used in Site-to-Site and Remote Access VPNs.
- ESP can operate in Transport Mode and Tunnel Mode.

### Easy Way to Remember

- AH = Authentication and Integrity, no encryption.
- ESP = Encryption, and can also provide integrity, authentication, and anti-replay protection.

**For CompTIA Security+:**

If a question asks which IPsec protocol provides data confidentiality through encryption, the answer is ESP (Encapsulating Security Payload).
