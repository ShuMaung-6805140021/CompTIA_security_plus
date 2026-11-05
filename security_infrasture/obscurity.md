- Obscurity means hiding the identity and internal details of backend servers from external users and attackers.

## How does it work?

Imagine a company has an internal web server.

## Without a reverse proxy:

- Attackers can communicate directly with the backend server.
- They may discover its IP address and other details.
- The server is directly exposed to external requests.

## With a reverse proxy:

- External users communicate with the reverse proxy.
- The reverse proxy forwards requests to the backend server.
- The backend server's IP address is hidden from external clients.
- Attackers have less direct exposure to the backend server.
