- TACACS+ (Terminal Access Controller Access-Control System Plus) is a Cisco-developed protocol used for centralized Authentication, Authorization, and Accounting (AAA) in network devices.

- It allows network administrators to manage and control access to routers, switches, firewalls, and other network equipment.

1. What Does TACACS+ Do?
   TACACS+ provides three main AAA services:

2. How Does TACACS+ Work?
   ## Imagine a network administrator wants to log in to a Cisco router.

- The administrator enters a username and password.
- The router sends the authentication request to the TACACS+ server.
- The TACACS+ server verifies the credentials.
- If authentication succeeds, the server determines the user's permissions.
- The administrator receives access based on their assigned permissions.
- The server can record the administrator's activities.

### Important TACACS+ Characteristics

| Feature      | Description                                            |
| ------------ | ------------------------------------------------------ |
| Developer    | Cisco                                                  |
| Protocol     | TCP                                                    |
| Default Port | TCP 49                                                 |
| AAA          | Supports Authentication, Authorization, and Accounting |
| Encryption   | Encrypts the body of the TACACS+ packet                |
| Usage        | Centralized network device administration              |
