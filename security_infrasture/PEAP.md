## PEAP (Protected Extensible Authentication Protocol)

**Definition:**

PEAP is an EAP authentication method that uses a **server digital certificate to establish a secure TLS tunnel** between the client and authentication server.

Inside this encrypted tunnel, the client sends its authentication credentials (such as username and password) for verification.

PEAP is commonly used with RADIUS servers and Microsoft Active Directory in enterprise networks.

### 1. How Does PEAP Work?

Imagine an employee wants to connect a laptop to company Wi-Fi.

1. The laptop requests network access.
2. The authentication server presents its digital certificate.
3. The laptop verifies the server's certificate.
4. Both sides establish a secure TLS tunnel.
5. The laptop sends its username and password inside the encrypted tunnel.
6. The authentication server verifies the credentials, potentially using Microsoft Active Directory.
7. If authentication succeeds, network access is granted.

### 2. PEAP Authentication Process

```text
Client (Supplicant)             Authentication Server
       |                                |
       |------ Authentication Request ->|
       |                                |
       |<----- Server Certificate ------|
       |                                |
       | Verify Server Certificate      |
       |                                |
       |<==== Secure TLS Tunnel =======>|
       |                                |
       |------ Username / Password ---->|
       |       (Inside TLS Tunnel)      |
       |                                |
       |                         Verify Credentials
       |                         (Active Directory)
       |                                |
       |<------ Authentication Result -|
       |                                |
       |       Network Access           |
```
