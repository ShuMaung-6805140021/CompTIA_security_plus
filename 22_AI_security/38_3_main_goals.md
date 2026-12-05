# Three Main Goals of Data Poisoning Attacks

Data Poisoning Attacks generally have three main goals: **Integrity Poisoning, Availability Poisoning, and Backdoor Poisoning.**

## 1. Integrity Poisoning

**Definition:** An attacker manipulates the training data to cause an AI model to produce incorrect predictions or decisions for specific inputs.

**In simple words:** The attacker wants the AI to make wrong decisions while still appearing to work normally.

**Example:**

- A company trains an AI model to detect fraudulent financial transactions.
- An attacker poisons the training data by labeling certain fraudulent transactions as legitimate.
- The AI learns incorrect patterns.
- In the future, the AI may classify similar fraudulent transactions as legitimate.

**Goal:** Make the AI produce incorrect results for specific types of data.

## 2. Availability Poisoning

**Definition:** An attacker manipulates the training data to reduce the overall performance and accuracy of an AI model, making it unreliable or unusable.

**In simple words:** The attacker wants to make the AI model perform so badly that users cannot rely on it.

**Example:**

- A company develops an AI model to recognize images.
- An attacker injects a large amount of incorrect or misleading data into its training dataset.
- The AI learns incorrect patterns.
- The model starts making many incorrect predictions across different types of images.

**Goal:** Reduce the overall accuracy and reliability of the AI model.

## 3. Backdoor Poisoning

**Definition:** An attacker secretly inserts poisoned training data containing a specific trigger so that the AI model behaves normally under normal conditions but produces an attacker-desired output when it encounters that trigger.

**In simple words:** The attacker secretly creates a hidden weakness in the AI model. The AI works normally until it sees a specific trigger, then it behaves incorrectly.

**Example:**

- A company trains an AI model to recognize traffic signs.
- An attacker poisons some training images by adding a small specific symbol to stop signs and labeling them as speed-limit signs.
- The AI learns to associate that symbol with the wrong classification.
- Later, when the AI sees a stop sign containing that specific trigger, it may identify it as a speed-limit sign.

**Goal:** Create a hidden backdoor that allows the attacker to trigger malicious behavior.

## 4. Comparison Table

| Type                   | Main Goal                        | Simple Explanation                                          |
| ---------------------- | -------------------------------- | ----------------------------------------------------------- |
| Integrity Poisoning    | Cause incorrect predictions      | Make AI produce wrong results for specific inputs.          |
| Availability Poisoning | Reduce overall performance       | Make AI unreliable or unusable.                             |
| Backdoor Poisoning     | Create hidden malicious behavior | Make AI behave incorrectly when a specific trigger appears. |

## 5. CompTIA Security+ Exam Tips

Remember these keywords:

- **Integrity = Incorrect predictions**
- **Availability = Reduced performance or accuracy**
- **Backdoor = Hidden trigger**

**Easy way to remember:**

- Integrity: AI gives the wrong answer.
- Availability: AI becomes unreliable.
- Backdoor: AI behaves normally until a secret trigger activates it.

**Important exam distinction:** Integrity poisoning targets incorrect outputs, while availability poisoning targets the model's overall ability to perform its intended task. Backdoor poisoning targets hidden, trigger-based behavior.
