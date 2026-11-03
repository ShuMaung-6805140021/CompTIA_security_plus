- Inline Configuration means deploying a Web Application Firewall (WAF) directly in the network traffic path between clients and the web application server.

- In simple words, all incoming and outgoing web traffic passes through the WAF before reaching its destination.

1. How does Inline WAF work?

- Imagine you have an e-commerce website.
  The communication process:

1. A user sends an HTTP/HTTPS request to your website.
2. The request passes through the WAF.
3. The WAF inspects the request for malicious activities.
4. If the request is legitimate, the WAF forwards it to the web server.
5. If the request is malicious, the WAF blocks it.
6. The response from the web server passes back through the WAF.

7. Why is it called Inline?

- Because the WAF is physically or logically positioned in the direct communication path between the client and the web server.
  Client
  |
  v
  Internet
  |
  v
  WAF (Inline)
  |
  |---- Inspects HTTP/HTTPS traffic
  |---- Allows legitimate requests
  |---- Blocks malicious requests
  |
  v
  Web Server
  |
  v
  Database
