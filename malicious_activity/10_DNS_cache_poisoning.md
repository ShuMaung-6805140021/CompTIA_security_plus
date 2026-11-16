# DNS Cache Poisoning

**Definition:**

DNS Cache Poisoning is an attack in which an attacker injects false DNS information into a DNS resolver's cache, causing users to be redirected to incorrect or malicious IP addresses instead of the legitimate destination.

The goal is to redirect victims to malicious websites without their knowledge.

## 1. How does DNS Cache Poisoning work?

1. A user requests a website, such as example.com.
2. The user's computer queries a DNS resolver to find the website's IP address.
3. An attacker tricks the resolver into accepting a fake DNS response.
4. The resolver stores the incorrect DNS record in its cache.
5. Other users querying the same domain may receive the fake IP address.
6. Victims are redirected to a malicious website instead of the legitimate website.

## 2. What is DNS Cache?

A DNS Cache is temporary storage that keeps previously resolved domain names and their corresponding IP addresses.

Its purpose is to reduce DNS lookup time and improve network performance.

Example:

| Domain Name | Legitimate IP Address |
| ----------- | --------------------- |
| example.com | 93.184.216.34         |

An attacker poisons the DNS cache:

| Domain Name | Poisoned IP Address |
| ----------- | ------------------- |
| example.com | 192.0.2.100         |

Now, users may be redirected to the incorrect IP address.

Note: The IP addresses above are illustrative examples.

## 3. What is DNS Resolver?

A DNS Resolver is a service that receives DNS queries from clients and finds the corresponding IP address for requested domain names.

For example:

1. You type google.com into your browser.
2. Your computer sends a DNS query to a resolver.
3. The resolver finds Google's IP address.
4. Your browser connects to Google's server.

## 4. Important Terminology

| Term               | Meaning                                                           |
| ------------------ | ----------------------------------------------------------------- |
| DNS Cache          | Temporary storage of previously resolved DNS records.             |
| DNS Resolver       | A service that processes DNS queries and finds IP addresses.      |
| DNS Record         | Information stored in DNS, such as domain names and IP addresses. |
| Cache Poisoning    | Injecting false information into a cache.                         |
| Fake DNS Response  | A forged DNS response containing incorrect information.           |
| TTL (Time to Live) | The period a DNS record can remain cached before it expires.      |
| DNS Spoofing       | Forging DNS responses to provide false DNS information.           |

## 5. DNS Cache Poisoning vs DNS Spoofing

| Term                | Explanation                                               |
| ------------------- | --------------------------------------------------------- |
| DNS Cache Poisoning | Corrupts a DNS resolver's cache with false records.       |
| DNS Spoofing        | Forges DNS responses to mislead a DNS client or resolver. |

DNS spoofing can be used as a technique to perform DNS cache poisoning.
