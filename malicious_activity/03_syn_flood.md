SYN Flood Attack

Definition:
A type of DoS attack in which an attacker sends multiple TCP SYN
packets to a target server but never completes the TCP three-way
handshake.

How it works:

1. Attacker sends a TCP SYN packet to the server.
2. Server responds with SYN-ACK.
3. Attacker never sends the final ACK packet.
4. Server keeps the connection in a half-open state.
5. The server's connection backlog becomes exhausted.
6. Legitimate users may be unable to establish TCP connections.

TCP Three-Way Handshake:

1. SYN - Client requests a connection.
2. SYN-ACK - Server acknowledges the request.
3. ACK - Client confirms the connection.

Important Terminology:

- Half-open connection: An incomplete TCP connection.
- Connection backlog: Queue of pending TCP connection requests.
- SYN Cookies: A technique to help protect against SYN Flood attacks.

Prevention:

- SYN Cookies
- Firewall
- Rate Limiting
- IDS/IPS
- DDoS Protection

Main Objective:
To exhaust the server's TCP connection resources by creating
many incomplete TCP connection requests.
