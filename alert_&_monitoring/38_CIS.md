# CIS Benchmarks

## 1. What are CIS Benchmarks?

**CIS Benchmarks (Center for Internet Security Benchmarks)** are a set of recommended security configuration guidelines developed by the **Center for Internet Security (CIS)**.

They help organizations securely configure operating systems, servers, applications, cloud platforms, and network devices to reduce security vulnerabilities and improve their security posture.

**Main purpose:** To provide recommended secure configuration standards (hardening guidelines) for IT systems.

## 2. Examples of CIS Benchmarks

CIS provides benchmarks for many technologies.

| Category          | Examples                                          |
| ----------------- | ------------------------------------------------- |
| Operating Systems | Windows 11, Windows Server, Ubuntu, Red Hat Linux |
| Cloud Platforms   | AWS, Microsoft Azure, Google Cloud                |
| Applications      | Microsoft 365, Google Chrome, Docker              |
| Network Devices   | Cisco devices, network infrastructure             |
| Databases         | Microsoft SQL Server, PostgreSQL                  |

## 3. How Do CIS Benchmarks Work?

Imagine an organization uses Windows Server 2022.

The security administrator wants to ensure that the server follows recommended security configurations.

1. Download the relevant CIS Benchmark for Windows Server 2022.
2. Review the recommended security configurations.
3. Assess the current Windows Server settings.
4. Compare the settings against CIS recommendations.
5. Identify misconfigurations and security weaknesses.
6. Apply the recommended security configurations.
7. Reassess the server to verify compliance.

**Example security recommendations:**

- Enforce strong password policies.
- Disable unnecessary services.
- Configure account lockout policies.
- Enable Windows Firewall.
- Restrict unnecessary user privileges.
- Configure security auditing.

## 4. CIS Benchmark Levels

CIS Benchmarks generally organize recommendations into two levels.

| Level   | Description                                                                                                                       |
| ------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Level 1 | Basic security recommendations that provide security improvements with minimal impact on normal operations.                       |
| Level 2 | More advanced security recommendations for environments requiring stronger security, potentially with greater operational impact. |

**Remember:**

- Level 1 = Basic security hardening.
- Level 2 = Advanced security hardening.

## 5. CIS Benchmarks vs. NIST

| Feature      | CIS Benchmarks                                | NIST                                                        |
| ------------ | --------------------------------------------- | ----------------------------------------------------------- |
| Main purpose | Provides secure configuration recommendations | Develops cybersecurity standards and frameworks             |
| Focus        | System and application hardening              | Broader cybersecurity risk management and security controls |
| Examples     | Windows Server hardening, Linux hardening     | NIST CSF, SP 800-53                                         |
| Usage        | Compare and improve system configurations     | Manage cybersecurity risks and implement security controls  |

## 6. Advantages of CIS Benchmarks

- **Improved Security:** Reduces security weaknesses caused by misconfigurations.
- **Consistency:** Helps organizations maintain consistent security configurations.
- **Compliance Support:** Helps organizations meet security requirements.
- **Risk Reduction:** Reduces the attack surface by disabling unnecessary services and features.
- **Standardization:** Provides recognized security configuration recommendations.

## 7. Important Security+ Exam Points

| Term                     | Meaning                                                       |
| ------------------------ | ------------------------------------------------------------- |
| CIS                      | Center for Internet Security                                  |
| CIS Benchmarks           | Recommended secure configuration guidelines                   |
| Security Hardening       | Reducing vulnerabilities through secure configuration         |
| Level 1                  | Basic security recommendations                                |
| Level 2                  | Advanced security recommendations                             |
| Configuration Management | Maintaining consistent and secure system configurations       |
| Compliance               | Meeting required security standards and policies              |
| Benchmarking             | Comparing system configurations against established standards |

## 8. Practice Exam Question

**Question:**

A security administrator is responsible for hardening multiple Windows Server systems. The administrator wants to follow an established set of industry-recognized security configuration recommendations to reduce vulnerabilities caused by system misconfigurations.

Which resource would be MOST appropriate?

A. Wireshark  
B. CIS Benchmarks  
C. SNMP  
D. Packet filtering

**Correct Answer: B. CIS Benchmarks**

**Explanation:**

CIS Benchmarks provide recommended secure configuration guidelines for operating systems, servers, applications, and cloud platforms. Administrators use them to harden systems and reduce security risks.

## 9. Quick Revision

**Remember for CompTIA Security+ SY0-701:**

- **CIS:** Center for Internet Security.
- **CIS Benchmarks:** Secure configuration recommendations.
- **Level 1:** Basic security hardening.
- **Level 2:** Advanced security hardening.
- **Purpose:** Reduce vulnerabilities caused by insecure configurations.
- **Examples:** Windows Server, Linux, AWS, Azure, Docker, and Microsoft 365.

**Exam Tip:**

If an exam question mentions securely configuring or hardening Windows Server, Linux, cloud platforms, or applications using recognized security recommendations, think about **CIS Benchmarks**.

**Official Resource:** [CIS Benchmarks – Center for Internet Security](https://www.cisecurity.org/cis-benchmarks)
