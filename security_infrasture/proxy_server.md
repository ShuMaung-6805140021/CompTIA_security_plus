1. Definition
   Proxy Server is an intermediary server that sits between a client and a destination server to forward requests and responses.

- It provides various functions such as content caching, request filtering, access control, IP address hiding, and authentication management.

- Main Purpose: To control, manage, and improve communication between clients and external servers.

2. How Does a Proxy Server Work?

- A proxy server acts as a middleman between a client and a destination server.

## Step-by-step:

1. A client (user's computer) requests a website.
2. The request is sent to the proxy server instead of directly to the destination server.
3. The proxy server evaluates the request based on its configured rules.
4. If the request is allowed, the proxy forwards it to the destination server.
5. The destination server sends a response back to the proxy server.
6. The proxy forwards the response to the client.

The destination server generally sees the proxy's IP address as the source of the forwarded connection rather than the original client's IP address.

## Main Functions of a Proxy Server

| Function                  | Explanation                                                                              |
| ------------------------- | ---------------------------------------------------------------------------------------- |
| Content Caching           | Stores copies of frequently accessed content to reduce loading time and bandwidth usage. |
| Request Filtering         | Blocks access to specific websites or content based on configured rules.                 |
| Access Control            | Controls which users can access particular websites or services.                         |
| IP Address Hiding         | Hides the client's original IP address from the destination server.                      |
| Authentication Management | Requires users to authenticate before accessing certain resources.                       |
| Logging and Monitoring    | Records user requests and network activities.                                            |
| Bandwidth Optimization    | Reduces bandwidth usage through caching and content optimization.                        |

4. Real-World Example
   Imagine a company has 100 employees.

The company wants to prevent employees from accessing social media websites during working hours.

The administrator configures a proxy server.

1. An employee tries to access Facebook.
2. The request goes to the proxy server.
3. The proxy checks its filtering rules.
4. The proxy identifies Facebook as a blocked website.
5. The proxy denies the request.
6. The employee cannot access Facebook through that proxy.

Real-World Example
Imagine a company has 100 employees.

The company wants to prevent employees from accessing social media websites during working hours.

The administrator configures a proxy server.

1. An employee tries to access Facebook.
2. The request goes to the proxy server.
3. The proxy checks its filtering rules.
4. The proxy identifies Facebook as a blocked website.
5. The proxy denies the request.
6. The employee cannot access Facebook through that proxy.
   Result: The proxy server helps the company enforce its internet access policies.
