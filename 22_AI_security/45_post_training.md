# Post-Training Tampering

## 1. Definition

**Post-Training Tampering** occurs when an attacker with access to a trained AI model directly modifies its model file, weights, or internal components to insert a backdoor, alter its behavior, or manipulate its predictions.

**In simple words:** The attacker waits until the AI model has already been trained, then secretly changes the model itself to make it behave differently.

## 2. How Does Post-Training Tampering Work?

Imagine a company develops an AI model to detect fraudulent financial transactions.

1. **Step 1: Normal Model Training**

   The company trains an AI model using historical financial transaction data.

2. **Step 2: Attacker Gains Access**

   An attacker gains unauthorized access to the trained model file.

3. **Step 3: Direct Model Modification**

   The attacker modifies the model's weights or internal components to change its behavior or insert a hidden backdoor.

4. **Step 4: Manipulated Model**

   The modified AI model may start classifying certain fraudulent transactions as legitimate.

**Result:** The AI model behaves differently from its original intended behavior, even though its original training process may have been legitimate.

## 3. Important Characteristics

- **After Training:** The attack happens after the AI model has already been trained.
- **Direct Modification:** The attacker modifies the actual model file or its internal components.
- **Weight Manipulation:** The attacker changes numerical weights that influence model predictions.
- **Backdoor Injection:** The attacker may insert a hidden trigger that causes malicious behavior.
- **Unauthorized Changes:** The model no longer behaves exactly as its original developers intended.

## 4. Post-Training Tampering vs. Data Poisoning

| Data Poisoning                                                    | Post-Training Tampering                                         |
| ----------------------------------------------------------------- | --------------------------------------------------------------- |
| Targets the training data.                                        | Targets the trained model itself.                               |
| Happens during the training-data preparation or training process. | Happens after the model has been trained.                       |
| Manipulates the data used to teach the AI.                        | Directly modifies model files, weights, or internal components. |
| Example: Injecting mislabeled training data.                      | Example: Modifying model weights to insert a backdoor.          |

## 5. How to Prevent Post-Training Tampering

1. **Access Control:** Restrict who can access or modify model files.
2. **Cryptographic Hashing:** Use hashes to detect unauthorized changes to model files.
3. **Digital Signatures:** Verify that model files come from trusted sources.
4. **Model Provenance:** Track the origin and modification history of AI models.
5. **Model Integrity Monitoring:** Regularly check whether model files have been changed.

## 6. CompTIA Security+ Exam Tips

Remember these keywords:

- **Post-Training = After the AI model has been trained.**
- **Model File Modification = Directly changing the trained model.**
- **Weight Manipulation = Changing numerical values inside the model.**
- **Backdoor Injection = Adding hidden malicious behavior.**

**Easy way to remember:**

- Data Poisoning = Change what AI learns.
- Post-Training Tampering = Change the AI after it has learned.

## 7. CompTIA Security+ Exam Tip

If an exam question mentions an attacker directly modifying the weights of an already-trained AI model to insert a backdoor, think **Post-Training Tampering**.
