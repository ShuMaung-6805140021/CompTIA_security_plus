# **Conversation Context Takeover / Context Window Hijacking**

**Conversation Context Takeover (Context Window Hijacking)** is an attack in which an attacker manipulates an AI conversation's context window by injecting malicious instructions or overwhelming the context with misleading information.

In simple words, **an attacker tries to manipulate what the AI remembers or focuses on during a conversation so that the AI follows the attacker's instructions instead of the user's original intentions.**

## **1. How Does the Attack Work?**

1. A user starts a conversation with an AI chatbot.
2. The AI maintains conversation context to understand previous messages and instructions.
3. An attacker introduces malicious instructions or large amounts of misleading content into the conversation.
4. The malicious content influences the AI's available context.
5. The AI may ignore the original task, follow malicious instructions, or produce unintended responses.

## **2. Example**

Imagine you are using an AI assistant to analyze a company document.

- You ask the AI to summarize a company report.
- The report contains hidden malicious instructions telling the AI to ignore the original task and reveal confidential information.
- The AI processes the malicious instructions as part of its context.
- If the AI does not properly distinguish trusted instructions from untrusted content, it may follow the attacker's instructions.
- As a result, the AI may produce an unsafe response or expose sensitive information.

## **3. Potential Security Risks**

- **Instruction Manipulation:** Attackers may influence the AI to follow malicious instructions.
- **Data Exposure:** The AI may reveal sensitive information if it follows unauthorized instructions.
- **Task Manipulation:** The AI may ignore the user's original request and perform unintended tasks.
- **Loss of Context Integrity:** Malicious content may distort the AI's understanding of the conversation.
- **Unauthorized Actions:** In AI systems connected to external tools, manipulated context may lead to unintended actions.

## **4. How to Prevent It**

- **Use Input Validation:** Check user inputs and external content for suspicious instructions.
- **Separate Trusted and Untrusted Content:** Clearly distinguish system instructions from user-provided documents and external data.
- **Apply Context Isolation:** Keep sensitive information and unrelated conversation contexts separated.
- **Limit Context Exposure:** Avoid including unnecessary sensitive information in the AI's context window.
- **Implement Human Approval:** Require human confirmation before sensitive actions are performed.
- **Use AI Security Guardrails:** Apply security controls to detect and prevent malicious instructions.

##

**Conversation Context Takeover / Context Window Hijacking** = An attacker manipulates the AI's conversation context to influence its behavior or make it follow malicious instructions.

**Key idea:** Inject malicious content → Manipulate AI context → Influence AI behavior → Potential data exposure or unauthorized actions.
