# Load Balancer

## 1. Definition

**Load Balancer** is a networking component that distributes incoming network or application traffic across multiple servers to prevent any single server from becoming overloaded.

Its main purpose is to improve **performance, availability, scalability, and reliability** by distributing workloads across multiple servers.

## 2. How Does a Load Balancer Work?

1. Users send requests to a website or application.
2. The load balancer receives incoming requests.
3. It determines which server should handle each request.
4. It distributes requests across multiple available servers.
5. The selected servers process the requests and return responses.

**Example:**

An e-commerce website has three web servers and receives 3,000 user requests.

Instead of sending all requests to one server, the load balancer distributes them:

- Server 1 receives 1,000 requests.
- Server 2 receives 1,000 requests.
- Server 3 receives 1,000 requests.

This helps prevent a single server from becoming overloaded.

## 3. Main Functions of a Load Balancer

| Function                | Explanation                                                              |
| ----------------------- | ------------------------------------------------------------------------ |
| Traffic Distribution    | Distributes incoming requests across multiple servers.                   |
| High Availability       | Helps keep services available when one server fails.                     |
| Fault Tolerance         | Redirects traffic away from unhealthy servers.                           |
| Performance Improvement | Prevents a single server from handling too much traffic.                 |
| Scalability             | Allows additional servers to be added when traffic increases.            |
| Health Checks           | Monitors server health to determine whether servers can handle requests. |

## 4. Load Balancing Algorithms

A load balancer uses different algorithms to decide which server should receive incoming requests.

| Algorithm            | Explanation                                                                  |
| -------------------- | ---------------------------------------------------------------------------- |
| Round Robin          | Distributes requests sequentially across available servers.                  |
| Weighted Round Robin | Distributes requests based on assigned server weights.                       |
| Least Connections    | Sends new requests to the server with the fewest active connections.         |
| IP Hash              | Uses the client's IP address to determine which server receives the request. |
| Least Response Time  | Selects a server based on response time and connection load.                 |

**Example: Round Robin**

If there are three servers:

- First request → Server 1
- Second request → Server 2
- Third request → Server 3
- Fourth request → Server 1
- Fifth request → Server 2

The process repeats.

## 5. What Happens When a Server Fails?

Imagine Server 2 suddenly stops working.

1. Load balancer checks the health of each server.
2. Server 2 fails its health check.
3. Load balancer identifies Server 2 as unhealthy.
4. New requests are redirected to Server 1 and Server 3.
5. The website can continue operating if the remaining servers have sufficient capacity.

**Important:** A load balancer does not repair a failed server. It redirects traffic to healthy servers.

## 6. Types of Load Balancers

| Type                   | Explanation                                                    |
| ---------------------- | -------------------------------------------------------------- |
| Hardware Load Balancer | A dedicated physical appliance designed to distribute traffic. |
| Software Load Balancer | Software that distributes traffic across multiple servers.     |
| Cloud Load Balancer    | A load-balancing service provided by a cloud platform.         |

**Examples:**

- Hardware: F5 BIG-IP.
- Software: HAProxy, NGINX.
- Cloud: AWS Elastic Load Balancing (ELB).

## 7. Layer 4 vs Layer 7 Load Balancing

| Layer 4 Load Balancer                          | Layer 7 Load Balancer                                                                        |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Operates at the Transport Layer.               | Operates at the Application Layer.                                                           |
| Uses IP addresses and TCP/UDP ports.           | Uses application information such as HTTP headers, URLs, and cookies.                        |
| Does not need to inspect HTTP content.         | Can inspect HTTP requests.                                                                   |
| Example: Distributing TCP traffic on port 443. | Example: Sending `/images` requests to an image server and `/api` requests to an API server. |

## 8. Important CompTIA Security+ Exam Notes

- Load Balancer distributes incoming traffic across multiple servers.
- Prevents a single server from becoming overloaded.
- Improves performance and availability.
- Supports high availability and scalability.
- Uses health checks to identify unhealthy servers.
- Can redirect traffic away from failed servers.
- Common algorithms include Round Robin, Weighted Round Robin, and Least Connections.
- Can be implemented as hardware, software, or a cloud service.

**Remember:**

Load Balancer = Distributes Traffic + Improves Performance + Supports High Availability.

**Exam Tip:** If a question describes distributing incoming application traffic across multiple servers to prevent overload and improve availability, the answer is **Load Balancer**.
