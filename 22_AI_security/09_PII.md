# Personally Identifiable Information (PII) – CompTIA Security+

**Personally Identifiable Information (PII)** refers to any information that can identify a specific individual, either directly or indirectly.

In simple words, **PII is information that can reveal who a person is.**

PII is important in CompTIA Security+ because organizations must protect personal information from unauthorized access, disclosure, modification, and theft.

## 1. Examples of PII

| Category                  | Examples                                         |
| ------------------------- | ------------------------------------------------ |
| Personal identity         | Full name, date of birth                         |
| Government identification | Passport number, national ID                     |
| Contact information       | Email address, phone number, home address        |
| Financial information     | Bank account number, credit card number          |
| Employment information    | Employee ID, employment records                  |
| Online identifiers        | IP address, account username, device identifiers |
| Biometric information     | Fingerprints, facial recognition, iris scans     |

## 2. Types of PII

There are two useful categories to understand.

### A. Sensitive PII

Information that could cause significant harm if exposed or misused.

**Examples:**

- Social Security number (SSN).
- Passport number.
- Bank account information.
- Medical records.
- Biometric data.

**Example:** An attacker steals someone's passport number and banking information to commit identity theft or financial fraud.

### B. Non-sensitive PII

Information that may identify someone but generally causes less harm when exposed individually.

**Examples:**

- First name.
- General location.
- Business email address.
- Occupation.

**Important:** Non-sensitive information can become sensitive when combined with other information.

**Example:**

- First name: John
- City: Bangkok
- Workplace: ABC Company

Combining these details might make it easier to identify a particular person.

## 3. How Attackers Use Stolen PII

1. **Data Breach:** An attacker steals customer information from a company's database.
2. **Collect PII:** The attacker obtains names, email addresses, phone numbers, and passwords.
3. **Misuse Information:** The attacker uses the information for phishing, impersonation, or identity theft.
4. **Cause Damage:** Victims may lose money, have accounts compromised, or suffer reputational damage.

## 4. How Organizations Protect PII

| Security Control  | Explanation                                                |
| ----------------- | ---------------------------------------------------------- |
| Encryption        | Converts data into unreadable form without the proper key. |
| Access Control    | Only authorized users can access PII.                      |
| MFA               | Requires multiple authentication factors.                  |
| Data Masking      | Hides sensitive portions of information.                   |
| Data Minimization | Collects only the personal information necessary.          |
| Data Retention    | Deletes personal information when it is no longer needed.  |
| DLP               | Detects and prevents unauthorized data transfers.          |

## 5. PII vs. PHI

| Term | Meaning                             | Examples                                      |
| ---- | ----------------------------------- | --------------------------------------------- |
| PII  | Personally Identifiable Information | Name, passport number, email                  |
| PHI  | Protected Health Information        | Medical records, diagnosis, treatment history |

**Relationship:** PHI is health information associated with an identifiable individual. It is a type of sensitive personal information.

**Examples:**

- A person's name = PII.
- A person's medical diagnosis = PHI when linked to that person.

## 6. Important Exam Scenario

**Question:**

A company database contains customer names, email addresses, phone numbers, and passport numbers. An attacker gains unauthorized access to the database and steals this information.

Which type of information has been compromised?

A. Intellectual Property (IP)

B. Personally Identifiable Information (PII)

C. Public Information

D. Metadata

**Correct Answer: B. Personally Identifiable Information (PII)**

**Explanation:** The information can identify specific individuals, so it is PII.

## 7. Quick Revision Notes

```markdown
# Personally Identifiable Information (PII)

PII is any information that can identify, contact, or locate
a specific individual, either directly or indirectly.

Examples:

- Full name
- Date of birth
- Passport number
- National ID
- Email address
- Phone number
- Home address
- Bank account number
- Fingerprints
- Facial recognition data

Types:

1. Sensitive PII: Information that can cause significant
   harm if exposed, such as passport numbers and financial data.
2. Non-sensitive PII: Information that may cause less harm
   individually but can identify someone when combined.

PII Protection:

- Encryption
- Access Control
- MFA
- Data Masking
- Data Loss Prevention (DLP)
- Data Minimization
- Secure Data Disposal

PII vs PHI:

- PII: Information that identifies an individual.
- PHI: Identifiable personal health information.

Main Risks:

- Identity theft
- Phishing
- Impersonation
- Financial fraud
```

**Exam Tip:**

- PII = Identifies a person.
- PHI = Health information linked to a person.

**Additional Study:** [Professor Messer – Data Types and Classifications](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/data-types-and-classifications-sy0-701/)
