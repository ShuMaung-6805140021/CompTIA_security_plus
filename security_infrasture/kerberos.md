## Kerberos

**Definition:**
Kerberos is a network authentication protocol that uses
secret-key cryptography and tickets to securely authenticate
users and services over an insecure network.

**Commonly Used In:**

- Microsoft Active Directory environments.
- Enterprise networks.
- Windows domain authentication.

**Main Components:**

1. Client:
   - The user or computer requesting authentication.

2. KDC (Key Distribution Center):
   - Manages authentication and ticket distribution.
   - Contains the Authentication Server (AS) and
     Ticket-Granting Server (TGS).

3. AS (Authentication Server):
   - Authenticates users.
   - Issues Ticket-Granting Tickets (TGTs).

4. TGS (Ticket-Granting Server):
   - Issues service tickets for accessing network resources.

5. Service Server:
   - Provides the requested resource or service.

**Authentication Process:**

1. User logs in with a username and password.
2. Client requests authentication from the AS.
3. AS issues a Ticket-Granting Ticket (TGT).
4. Client presents the TGT to the TGS.
5. TGS issues a service ticket.
6. Client presents the service ticket to the service server.
7. Access is granted if authentication is successful.

**Important Terminology:**

- KDC: Key Distribution Center.
- AS: Authentication Server.
- TGS: Ticket-Granting Server.
- TGT: Ticket-Granting Ticket.
- Service Ticket: Ticket used to access a specific service.

**Port:**

- TCP/UDP 88.

**Kerberos Attacks:**

- Kerberoasting.
- Golden Ticket Attack.
- Silver Ticket Attack.
- Pass-the-Ticket.

**Kerberos vs. NTLM:**

- Kerberos: Ticket-based authentication.
- NTLM: Challenge-response authentication.
