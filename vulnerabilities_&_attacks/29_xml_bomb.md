# XML Bomb (Billion Laughs Attack)

## Definition

An XML Bomb is a type of Denial-of-Service (DoS) attack that uses a specially crafted XML document containing recursively defined entities to consume excessive system resources, such as memory and CPU.

It is also known as the **Billion Laughs Attack**.

## 1. How Does an XML Bomb Work?

An XML Bomb exploits how an XML parser processes entity references.

The attacker creates an XML document containing entities that repeatedly reference and expand other entities.

Example:

```xml
<?xml version="1.0"?>
<!DOCTYPE lolz [
 <!ENTITY lol "lol">
 <!ENTITY lol1 "&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;">
 <!ENTITY lol2 "&lol1;&lol1;&lol1;&lol1;&lol1;&lol1;&lol1;&lol1;&lol1;&lol1;">
]>
<lolz>&lol2;</lolz>
```

### What Happens?

1. The attacker sends the specially crafted XML document to a vulnerable application.
2. The XML parser processes the defined entities.
3. Each entity expands into multiple copies of another entity.
4. The amount of generated data grows exponentially.
5. The parser consumes excessive memory and CPU resources.
6. The application may become extremely slow or crash.

## 2. Why Is It Called the Billion Laughs Attack?

The attack uses repeated entity expansion to generate an enormous amount of text from a relatively small XML file.

For example:

- `lol` expands into `lol`.
- `lol1` expands into multiple copies of `lol`.
- `lol2` expands into multiple copies of `lol1`.
- Further entities continue expanding previous entities.

Eventually, a small XML document can generate an enormous amount of data.

## 3. Security Risks

1. **Denial of Service (DoS):** Makes an application unavailable to legitimate users.
2. **Memory Exhaustion:** Consumes excessive RAM.
3. **CPU Exhaustion:** Forces the XML parser to perform excessive processing.
4. **Application Crash:** Causes the application or service to stop working.
5. **Service Disruption:** Affects systems that depend on the vulnerable application.

## 4. Prevention

- Disable unnecessary XML entity expansion.
- Configure secure XML parser settings.
- Limit entity expansion depth and size.
- Set maximum XML document size limits.
- Use updated XML parsing libraries.
- Apply resource limits to XML processing.
- Reject suspicious or excessively complex XML documents.

## 5. XML Bomb vs. XXE vs. XML Injection

| Feature       | XML Bomb                      | XXE                               | XML Injection                            |
| ------------- | ----------------------------- | --------------------------------- | ---------------------------------------- |
| Main Purpose  | Exhaust system resources      | Access external resources         | Manipulate XML processing                |
| Main Weakness | Unrestricted entity expansion | Unsafe external entity processing | Improper XML input handling              |
| Main Impact   | Denial of Service             | File disclosure, SSRF             | Data manipulation, authentication bypass |
| Common Result | Application slowdown or crash | Unauthorized resource access      | Unexpected application behavior          |

## CompTIA Security+ Exam Tip

**Remember these key points:**

- **XML Bomb:** Think of resource exhaustion and Denial of Service (DoS).
- **XXE:** Think of external entity processing, sensitive file disclosure, and SSRF.
- **XML Injection:** Think of malicious XML input manipulating application behavior.

**Exam Keyword:**

Billion Laughs Attack = XML Entity Expansion = Denial of Service (DoS).
