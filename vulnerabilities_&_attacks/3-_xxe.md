# XML External Entity (XXE)

## Definition

XML External Entity (XXE) is a security vulnerability that occurs when an application processes XML input containing references to external entities without properly restricting them.

An attacker can exploit this vulnerability to make an XML parser access local files, internal network resources, or external systems.

## 1. How Does an XXE Attack Work?

Imagine a web application that accepts XML input from users and processes it using an insecure XML parser.

1. The attacker identifies an application that accepts XML input.
2. The attacker submits a specially crafted XML document containing an external entity reference.
3. The XML parser processes the external entity.
4. The parser attempts to access the requested resource.
5. The attacker may obtain sensitive information or access internal resources.

## 2. Example of an XXE Attack

Consider the following XML document:

```xml
<?xml version="1.0"?>
<!DOCTYPE user [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<user>
    <username>&xxe;</username>
</user>
```

### Explanation

| XML Component        | Meaning                                                        |
| -------------------- | -------------------------------------------------------------- |
| `DOCTYPE`            | Defines the document type and can contain entity declarations. |
| `ENTITY`             | Defines a reusable entity.                                     |
| `SYSTEM`             | Specifies an external resource to retrieve.                    |
| `file:///etc/passwd` | References the local Linux password information file.          |
| `&xxe;`              | References the previously defined external entity.             |

If the XML parser allows external entity processing, it may read the local file and include its contents in the parsed XML.

## 3. Common Types of XXE Attacks

1. **Local File Disclosure:** Accessing sensitive files stored on the server.
2. **Server-Side Request Forgery (SSRF):** Making the vulnerable server send requests to internal or external resources.
3. **Blind XXE:** Exploiting XXE vulnerabilities when the application does not directly display the retrieved data.
4. **Denial of Service (DoS):** Consuming excessive system resources through malicious XML processing.

## 4. Security Risks

- Exposure of sensitive system files.
- Disclosure of confidential information.
- Access to internal network resources.
- SSRF attacks.
- Denial of Service (DoS).
- Potential exposure of cloud metadata and credentials.

## 5. Prevention

- Disable external entity processing in XML parsers.
- Disable DTD (Document Type Definition) processing when it is not required.
- Use secure XML parser configurations.
- Keep XML parsing libraries updated.
- Validate and sanitize XML input.
- Restrict unnecessary outbound network connections.
- Apply least-privilege permissions to applications.

## 6. XML Bomb vs. XXE vs. XML Injection

| Feature       | XML Bomb                      | XXE                               | XML Injection                   |
| ------------- | ----------------------------- | --------------------------------- | ------------------------------- |
| Main Purpose  | Exhaust system resources      | Access external resources         | Manipulate XML processing       |
| Main Weakness | Unrestricted entity expansion | Unsafe external entity processing | Improper XML input handling     |
| Main Impact   | Denial of Service             | File disclosure, SSRF             | Data manipulation               |
| Common Result | Application crash             | Unauthorized resource access      | Unexpected application behavior |

## CompTIA Security+ Exam Tip

**Remember:**

- **XML Bomb:** Think of resource exhaustion and Denial of Service.
- **XXE:** Think of external entities, local file disclosure, and SSRF.
- **XML Injection:** Think of injecting malicious XML to manipulate application behavior.

**Exam Keyword:** XXE = XML External Entity = External resource access through an improperly configured XML parser.
