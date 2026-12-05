# Data Poisoning Attack

## 1. Definition

**Data Poisoning Attack** occurs when an attacker injects malicious or carefully manipulated data into the training dataset of a Machine Learning (ML) model to corrupt its behavior and influence its future predictions.

**In simple words:** An attacker secretly puts incorrect or malicious information into the data used to train an AI model so that the AI learns the wrong things and makes incorrect decisions.

## 2. How Does a Data Poisoning Attack Work?

Imagine a company develops an AI model to detect spam emails.

1. **Step 1: Normal Training Data**

   The company collects thousands of emails to train its AI model.

2. **Step 2: Attacker Injects Malicious Data**

   An attacker secretly adds mislabeled emails to the training dataset. For example, spam emails are labeled as legitimate emails.

3. **Step 3: AI Learns Incorrect Information**

   The AI model trains using the corrupted dataset and learns that some spam emails are legitimate.

4. **Step 4: Incorrect Predictions**

   When the trained AI receives similar spam emails in the future, it may incorrectly classify them as legitimate emails.

   **Result:** The AI model becomes less effective at detecting spam emails.

## 3. Real-World Example

Imagine a company uses AI to identify fraudulent financial transactions.

- Normally, the AI learns from historical transaction data.
- An attacker manipulates the training data by labeling fraudulent transactions as legitimate.
- The AI learns incorrect patterns.
- In the future, the AI may fail to detect similar fraudulent transactions.

**Result:** The attacker makes the AI less effective at detecting fraud.

## 4. Main Goals of Data Poisoning Attacks

| Goal                 | Explanation                                                           |
| -------------------- | --------------------------------------------------------------------- |
| Corrupt the model    | Make the AI learn incorrect information.                              |
| Reduce accuracy      | Cause the AI to produce incorrect predictions.                        |
| Create a backdoor    | Make the AI behave incorrectly when it encounters a specific trigger. |
| Manipulate decisions | Influence the AI's future decisions in the attacker's favor.          |

## 5. How to Prevent Data Poisoning Attacks

1. **Data Validation:** Check incoming training data for incorrect, suspicious, or manipulated information.
2. **Access Control:** Restrict who can modify or upload training data.
3. **Data Provenance:** Track where training data comes from and who has modified it.
4. **Data Sanitization:** Remove suspicious or malicious records before training.
5. **Model Monitoring:** Regularly monitor model performance to identify unusual behavior.

## 6. Important: Data Poisoning vs. Evasion Attack

| Data Poisoning Attack                                         | Evasion Attack                                                     |
| ------------------------------------------------------------- | ------------------------------------------------------------------ |
| Attacks the training data.                                    | Attacks the input during prediction.                               |
| Happens during the training phase.                            | Happens during the inference phase.                                |
| Makes the model learn incorrectly.                            | Tricks an already-trained model into making incorrect predictions. |
| Example: Injecting mislabeled spam emails into training data. | Example: Modifying an email to bypass a spam filter.               |

## 7. CompTIA Security+ Exam Tips

Remember these keywords:

- **Data Poisoning = Manipulating training data.**
- **Evasion = Manipulating input data during prediction.**
- **Backdoor = Triggering hidden malicious behavior in a trained model.**

**Easy way to remember:**

Data poisoning teaches AI the wrong things, while evasion tricks AI when it is making predictions.
