## EAP-FAST

**Definition:**

EAP-FAST (Extensible Authentication Protocol - Flexible Authentication via Secure Tunneling) is a Cisco-developed EAP authentication method that uses a **Protected Access Credential (PAC)** instead of requiring digital certificates to establish a secure TLS tunnel.

It supports mutual authentication between the client and authentication server.

### 1. What Is PAC?

**PAC (Protected Access Credential)** is a special cryptographic credential that is securely provisioned to a client.

It helps the client and authentication server establish a secure TLS tunnel without requiring digital certificates in the basic PAC-based method.

Think of PAC as a special digital security pass used to establish a trusted connection.

### 2. How Does EAP-FAST Work?

Imagine an employee wants to connect a laptop to company Wi-Fi.

1. The laptop requests network access.
2. The client and authentication server use the previously provisioned PAC.
3. They establish a secure TLS tunnel.
4. Both sides authenticate each other.
5. The client sends its authentication credentials (e.g., username and password) through the encrypted tunnel.
6. The authentication server verifies the credentials.
7. If authentication succeeds, network access is granted.

### 3. EAP-FAST Authentication Process

```text
Client (Supplicant)             Authentication Server
       |                                |
       |------ Authentication Request ->|
       |                                |
       |<--------- PAC ---------------->|
       |                                |
       |     Establish Secure TLS       |
       |            Tunnel              |
       |                                |
       |<==== Mutual Authentication ===>|
       |                                |
       |------ Username / Password ---->|
       |       (Inside TLS Tunnel)      |
       |                                |
       |                         Verify Credentials
       |                                |
       |<------ Authentication Result -|
       |                                |
       |       Network Access           |
```
