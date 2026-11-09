# SASE (Secure Access Service Edge)

## 1. What is SASE?

- SASE stands for Secure Access Service Edge.
- It is a cloud-based architecture that combines networking and security services into a unified service.
- It provides secure network access for users, devices, and applications regardless of their physical location.
- Instead of relying entirely on traditional office-based security infrastructure, SASE delivers networking and security capabilities through the cloud.

## 2. Purpose of SASE

- Provides secure access to company resources.
- Protects users connecting from different locations.
- Combines networking and security functions into one cloud-based architecture.
- Reduces the need for multiple separate security appliances.
- Supports remote workers and distributed organizations.
- Improves network security and access management.

## 3. How Does SASE Work?

Imagine an employee working from home who needs to access their company's internal application.

1. The employee connects to the Internet using a laptop.
2. Their connection is directed through a cloud-based SASE service.
3. SASE verifies the user's identity and checks security policies.
4. It inspects network traffic for potential threats.
5. If the user meets the security requirements, SASE allows access to authorized applications.
6. If the connection is suspicious or unauthorized, SASE can block it.

**Important:** SASE provides security based on the user, device, application, and security policies rather than simply trusting someone because they are inside the company network.

## 4. Main Components of SASE

### 4.1 SD-WAN (Software-Defined Wide Area Network)

- Connects branch offices, remote users, and cloud environments.
- Selects suitable network paths.
- Improves network performance and connectivity.

### 4.2 SWG (Secure Web Gateway)

- Protects users when accessing websites.
- Blocks malicious websites and harmful web content.
- Helps prevent users from downloading malicious files.

### 4.3 CASB (Cloud Access Security Broker)

- Monitors and controls access to cloud applications.
- Helps prevent unauthorized access to cloud services.
- Can detect risky cloud usage and data leakage.

### 4.4 FWaaS (Firewall as a Service)

- Provides firewall protection through the cloud.
- Inspects network traffic.
- Blocks unauthorized or suspicious connections based on security policies.

### 4.5 ZTNA (Zero Trust Network Access)

- Provides secure access to specific applications.
- Verifies user identity and device security before granting access.
- Follows the Zero Trust principle: Never trust, always verify.

### 4.6 DLP (Data Loss Prevention)

- Helps prevent sensitive information from being leaked or transferred without authorization.
- Monitors how sensitive data is accessed and shared.

## 5. Example of SASE

Imagine a company has employees working in different locations:

- Bangkok office
- Singapore office
- Employees working from home
- Employees traveling abroad

All employees need to access the company's cloud applications.

Without SASE:

- The company may need separate security appliances and VPN infrastructure.
- Managing security across different locations can become complicated.

With SASE:

1. Employees connect to the cloud-based SASE service.
2. SASE verifies their identities and devices.
3. Security policies are applied to their connections.
4. Authorized employees can securely access company applications.
5. Suspicious connections can be blocked.

## 6. SASE vs SD-WAN

| SD-WAN                                                    | SASE                                                 |
| --------------------------------------------------------- | ---------------------------------------------------- |
| Focuses mainly on WAN connectivity and traffic management | Combines networking and security services            |
| Selects suitable network paths                            | Provides secure access to applications and resources |
| Improves network performance and connectivity             | Improves connectivity and security                   |
| Can operate as a standalone solution                      | Commonly includes SD-WAN as a component              |
| Primarily a networking technology                         | Cloud-delivered networking and security architecture |
