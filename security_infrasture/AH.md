# Authentication Header (AH) – IPsec

## 1. What Is AH?

AH stands for Authentication Header.

AH is an IPsec protocol that provides:

- Data integrity.
- Data origin authentication.
- Anti-replay protection.

AH helps verify that an IP packet has not been modified and helps verify who sent it.

**Important:** AH does NOT provide encryption. It does not hide the data.

## 2. Why Do We Need AH?

Imagine your laptop sends a packet to a company server.

The original packet contains:

```text
Source IP:      192.168.1.10
Destination IP: 192.168.1.20
Data:           Transfer $5,000
```

An attacker intercepts the packet and changes the data:

```text
Source IP:      192.168.1.10
Destination IP: 192.168.1.20
Data:           Transfer $50,000
```

How can the receiver detect that someone modified the packet?

This is where AH helps.

AH uses cryptographic authentication information to help the receiver verify the packet's integrity and origin.

## 3. How Does AH Work?

Imagine two devices communicating:

- Device A = Sender
- Device B = Receiver

The process works like this:

**Step 1: Sender Creates an IP Packet**

Device A creates a packet containing data.

**Step 2: AH Calculates Authentication Information**

AH uses a cryptographic authentication algorithm and a shared secret key to calculate an Integrity Check Value (ICV).

The ICV is authentication information associated with the packet.

**Step 3: AH Adds an Authentication Header**

AH adds an AH header to the IP packet.

The header contains information such as:

- Security Parameters Index (SPI).
- Sequence Number.
- Authentication Data (ICV).

**Step 4: Packet Travels Through the Network**

The packet is sent to Device B.

**Step 5: Receiver Verifies the Packet**

Device B:

1. Receives the packet.
2. Uses the agreed authentication key and algorithm to calculate its own ICV.
3. Compares the calculated ICV with the received authentication data.
4. If they match, the packet passes the integrity check.
5. If they do not match, the packet is rejected.

## 4. What Does Connectionless Data Integrity Mean?

**Connectionless** means AH does not need to establish a TCP-like connection before protecting individual IP datagrams.

**Data Integrity** means the receiver can detect whether protected packet information has been modified.

For example:

- Sender transmits: `Transfer $5,000`.
- Attacker modifies it to: `Transfer $50,000`.
- Receiver detects that the authentication check fails.

AH does not need a TCP connection to perform this protection.

## 5. What Is Data Origin Authentication?

Data origin authentication means helping the receiver verify that a packet came from a device possessing the correct authentication key.

For example:

1. Device A and Device B share an authentication key.
2. Device A sends a packet with AH authentication data.
3. Device B verifies the authentication data.
4. If valid, Device B has evidence that the packet was created by someone possessing the correct key.

Important:
AH does not automatically identify a real-world person. It authenticates the packet's origin using cryptographic information.

## 6. Does AH Encrypt Data?

**No. AH does NOT provide encryption.**

This is extremely important.

| Security Feature             | AH  |
| ---------------------------- | --- |
| Data Integrity               | Yes |
| Data Origin Authentication   | Yes |
| Anti-replay Protection       | Yes |
| Confidentiality / Encryption | No  |

For example:

If you send:

```text
Username: admin
Password: 123456
```

AH does not hide this information through encryption.

It helps detect modification and authenticate the packet's origin, but the data remains readable.

If you need encryption, IPsec commonly uses ESP.

## 7. What Is an ICV?

ICV stands for Integrity Check Value.

It is cryptographic authentication information used to verify packet integrity and origin.

Think of it like a tamper-evident seal.

- Sender generates the authentication value.
- Receiver calculates its own authentication value.
- Receiver compares the two.
- If they do not match, the packet fails verification.

Modern IPsec AH uses keyed authentication algorithms, such as HMAC-based algorithms.

## 8. Important AH Characteristics

| Feature            | Description                        |
| ------------------ | ---------------------------------- |
| Full Name          | Authentication Header              |
| Protocol           | IPsec                              |
| IP Protocol Number | 51                                 |
| Encryption         | No                                 |
| Data Integrity     | Yes                                |
| Authentication     | Yes                                |
| Anti-replay        | Yes                                |
| Main Purpose       | Verify packet integrity and origin |

**Important:** AH also protects certain immutable or predictable IP header fields. It does not protect fields that legitimately change during packet forwarding, such as TTL.

### AH vs ESP

| Feature        | AH                    | ESP                            |
| -------------- | --------------------- | ------------------------------ |
| Full Name      | Authentication Header | Encapsulating Security Payload |
| Encryption     | No                    | Yes                            |
| Data Integrity | Yes                   | Yes, when configured           |
| Authentication | Yes                   | Yes, when configured           |
| Anti-replay    | Yes                   | Yes                            |
| Common Usage   | Less common           | Very common                    |

### Easy Way to Remember

- AH = Authentication and Integrity.
- ESP = Encryption and other security protections.

**For CompTIA Security+:**

Remember that AH provides connectionless integrity, data origin authentication, and anti-replay protection, but it does not provide confidentiality through encryption.
