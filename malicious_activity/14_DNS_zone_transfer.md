# DNS Zone Transfer Attack

**Definition:**

A DNS Zone Transfer Attack occurs when an attacker obtains DNS zone information from a DNS server by requesting a copy of the domain's DNS records without proper authorization.

The attacker may impersonate an authorized DNS server to request a zone transfer and collect information about the organization's network infrastructure.

**Key Concept:**
An attacker obtains a copy of an organization's DNS zone data to discover its domain names, subdomains, and associated IP addresses.

## 1. What is a DNS Zone Transfer?

A DNS Zone Transfer is a process that copies DNS zone information from one DNS server to another.

It is normally used to synchronize DNS records between DNS servers.

For example:

- Primary DNS Server: Stores the original DNS zone data.
- Secondary DNS Server: Receives a copy of the DNS zone data.

## 2. How does a DNS Zone Transfer Attack work?

1. The attacker identifies the organization's DNS server.
2. The attacker sends a DNS zone transfer request (AXFR).
3. The DNS server incorrectly allows the unauthorized request.
4. The server sends the entire DNS zone data to the attacker.
5. The attacker collects DNS records, including subdomains, hostnames, and IP addresses.
6. The attacker uses this information for reconnaissance and further attacks.

## 3. What information can an attacker obtain?

| Information  | Explanation                                    |
| ------------ | ---------------------------------------------- |
| Domain Names | Names of registered domains.                   |
| Subdomains   | Additional domains, such as mail.example.com.  |
| IP Addresses | IP addresses associated with domain names.     |
| Hostnames    | Names assigned to network devices and servers. |
| MX Records   | Information about mail servers.                |
| NS Records   | Information about authoritative DNS servers.   |
| A Records    | Maps domain names to IPv4 addresses.           |
| AAAA Records | Maps domain names to IPv6 addresses.           |

## 4. Important Terminology

| Term                 | Meaning                                                                |
| -------------------- | ---------------------------------------------------------------------- |
| DNS Zone             | A portion of the DNS namespace managed by an authoritative DNS server. |
| Zone Transfer        | Copying DNS zone data from one DNS server to another.                  |
| AXFR                 | DNS query type used to request a full zone transfer.                   |
| IXFR                 | DNS query type used to request an incremental zone transfer.           |
| Primary DNS Server   | The authoritative server that maintains the original zone data.        |
| Secondary DNS Server | A server that receives and maintains a copy of zone data.              |
| Reconnaissance       | Gathering information about a target before launching an attack.       |

## 5. AXFR vs IXFR

| Feature   | AXFR                                     | IXFR                       |
| --------- | ---------------------------------------- | -------------------------- |
| Full Name | Full Zone Transfer                       | Incremental Zone Transfer  |
| Purpose   | Transfers the entire DNS zone            | Transfers only DNS changes |
| Data      | All zone records                         | Only updated records       |
| Usage     | Initial synchronization or full transfer | Synchronizing changes      |

## 6. How to prevent DNS Zone Transfer Attacks

- Restrict Zone Transfers: Allow transfers only to authorized secondary DNS servers.
- ACL (Access Control List): Specify which IP addresses can request zone transfers.
- TSIG (Transaction Signature): Use cryptographic authentication to verify DNS transfer requests.
- Firewall: Restrict unauthorized access to DNS servers.
- Monitoring: Monitor unusual AXFR requests.
