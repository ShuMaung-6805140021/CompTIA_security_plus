- A Circuit-Level Gateway is a type of firewall that operates at Layer 5 (Session Layer) of the OSI model.

- It monitors and controls connections (sessions) between internal and external devices rather than inspecting the actual contents of data packets.

1. How does it work?

- Imagine you are using your laptop to connect to a website.
- 1.Your laptop requests a connection to an external web server.
- 2.The circuit-level gateway checks whether the connection request is legitimate.
- 3.It verifies the session establishment process, such as the TCP handshake.
- 4.If the connection meets the security rules, the firewall allows the session.
- 5.It establishes or monitors the connection between the internal and external networks.

2. What does it inspect?
   A circuit-level gateway primarily checks:

- Session Establishment: Whether a connection is properly established.
- TCP Handshake: Whether the TCP connection follows the expected process (SYN, SYN-ACK, ACK).
- Connection State: Whether the connection is legitimate and belongs to an established session.
- Connection Rules: Whether the connection is permitted by security policies.

## Important: It does not deeply inspect the actual application data (payload).
