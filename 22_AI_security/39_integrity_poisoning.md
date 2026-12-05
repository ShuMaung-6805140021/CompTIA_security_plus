## Integrity Poisoning (Target Poisoning)

**Definition:** An attacker manipulates the training data or its labels to cause an AI model to produce incorrect predictions for specific inputs or targeted categories.

**In simple words:** The attacker changes the training data so that the AI learns to give the wrong answer for certain types of inputs.

### Example: Fraud Detection AI

Imagine a bank uses an AI model to detect fraudulent transactions.

1. The bank trains its AI using historical transaction data.
2. An attacker changes the labels of some fraudulent transactions from **Fraudulent** to **Legitimate**.
3. The AI learns that certain fraudulent transaction patterns are legitimate.
4. In the future, the AI may classify similar fraudulent transactions as legitimate.

**Result:** The AI fails to detect certain fraudulent transactions.

**Goal:** Make the AI produce incorrect predictions for specific targets while keeping its overall functionality relatively normal.

### Important Distinction

- **Integrity Poisoning:** Focuses on manipulating the model's predictions for specific inputs or targets.
- **Availability Poisoning:** Focuses on reducing the model's overall performance and reliability.
- **Backdoor Poisoning:** Creates hidden malicious behavior activated by a specific trigger.

### CompTIA Security+ Exam Tip

Remember:

**Integrity / Target Poisoning = Make AI give the wrong answer for a specific target.**
