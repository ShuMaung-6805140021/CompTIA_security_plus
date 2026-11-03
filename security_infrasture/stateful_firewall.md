A stateful firewall monitors inbound and outbound network traffic by tracking the state of active connections and requests.

In simple words, a stateful firewall remembers ongoing network connections. It can determine whether a packet belongs to an already established, legitimate connection.

1. How does it work?

- A stateful firewall maintains a State Table (Connection Table) to keep track of active network connections.
  Example:

1. Your laptop (192.168.1.10) sends a request to a web server.
2. The request travels through the stateful firewall.
3. The firewall records the connection information in its state table.
4. The web server sends a response.
5. The firewall checks its state table.
6. If the response belongs to an established connection, the firewall allows it.

## Important: The firewall does not need a separate rule explicitly allowing every response packet. It can recognize that the response belongs to an established connection.

2. Example of a Stateful Firewall
   Imagine you visit Google using HTTPS.
   | Information | Example |
   |---|---|
   | Source IP | 192.168.1.10 |
   | Destination IP | 142.250.190.14 |
   | Source Port | 51000 |
   | Destination Port | 443 |
   | Protocol | TCP |
   | Connection State | Established |

- The firewall records the connection information.
- When Google sends response packets back to your laptop, the firewall recognizes the established connection and permits the responses.

4. Important Connection States
   Common TCP connection states include:
   | State | Meaning |
   |---|---|
   | NEW | A new connection is being initiated. |
   | ESTABLISHED | A connection has been established. |
   | RELATED | Traffic is associated with an existing connection. |
   | INVALID | Traffic does not match a valid connection state. |
