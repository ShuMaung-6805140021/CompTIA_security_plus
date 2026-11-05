- EAP-MD5 (Extensible Authentication Protocol - Message Digest 5) is an EAP authentication method that uses a password-based challenge-response process to authenticate a user.

- It uses the MD5 hashing algorithm to verify the user's response without sending the actual password directly over the network.

## 1. How Does EAP-MD5 Work?

Imagine a user wants to connect to a network.

1. The authentication server sends a random challenge to the client.
2. The client combines the challenge with its password.
3. The client generates an MD5 hash.
4. The client sends the hash response back to the authentication server.
5. The server calculates its own expected hash.
6. The server compares both hashes.
7. If they match, authentication succeeds.

8. EAP-MD5 Authentication Process
   Client (Supplicant)
   |
   | 1. Authentication Request
   |
   Authentication Server
   |
   | 2. Sends Random Challenge
   |
   Client (Supplicant)
   |
   | 3. Generates MD5 Hash
   |
   | 4. Sends Hash Response
   |
   Authentication Server
   |
   | 5. Compares Hashes
   |
   | 6. Authentication Result
   |
   Access Granted / Denied

9. Limitations of EAP-MD5

- Does not provide mutual authentication.
- Does not provide encryption of the communication session.
- Vulnerable to offline dictionary and brute-force attacks.
- MD5 is considered cryptographically weak.
- Does not provide strong protection against rogue authentication servers.
