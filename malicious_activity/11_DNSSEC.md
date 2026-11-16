# DNSSEC (Domain Name System Security Extensions)

**Definition:**

DNSSEC is a set of security extensions for DNS that uses digital signatures to verify the authenticity and integrity of DNS records.

Its main purpose is to prevent attackers from injecting fake DNS records through attacks such as DNS Cache Poisoning.

**Key Concept:**
DNSSEC uses digital signatures to verify that DNS responses contain authentic DNS data and have not been modified.

## 1. How does DNSSEC work?

1. The organization digitally signs its DNS records using a private key.
2. The signed DNS records are published in DNS.
3. A DNS resolver receives a DNS response.
4. The resolver retrieves the corresponding public key.
5. The resolver verifies the digital signature.
6. If the signature is valid, the DNS data can be trusted as authentic and unmodified.
7. If validation fails, the resolver rejects the response.

## 2. What is a Digital Signature?

A Digital Signature is a cryptographic mechanism used to verify the authenticity and integrity of digital information.

It provides two important security properties:

- Authenticity: Verifies that DNS data was signed by the holder of the corresponding private key.
- Integrity: Helps ensure that DNS data has not been modified after signing.

Important:
DNSSEC does not encrypt DNS queries or responses. It provides authentication and integrity, not confidentiality.

## 3. Important DNSSEC Records

| DNS Record             | Meaning                                                               |
| ---------------------- | --------------------------------------------------------------------- |
| DNSKEY                 | Contains the public key used to validate DNS signatures.              |
| RRSIG                  | Contains the digital signature associated with DNS records.           |
| DS (Delegation Signer) | Links a child DNS zone to its parent zone using a cryptographic hash. |
| NSEC                   | Provides authenticated proof that a DNS record does not exist.        |
| NSEC3                  | Provides authenticated proof of nonexistence using hashed DNS names.  |

## 4. DNSSEC vs Traditional DNS

| Feature                        | Traditional DNS         | DNSSEC                                            |
| ------------------------------ | ----------------------- | ------------------------------------------------- |
| Digital Signatures             | No                      | Yes                                               |
| Data Authentication            | Not inherently provided | Yes                                               |
| Data Integrity                 | Not inherently provided | Yes                                               |
| DNS Cache Poisoning Protection | Limited                 | Helps prevent forged DNS data from being accepted |
| Encryption                     | No                      | No                                                |
