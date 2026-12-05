# Availability Poisoning

## 1. Definition

**Availability Poisoning** occurs when an attacker manipulates or corrupts the training data of an AI model to significantly reduce its overall performance, accuracy, or reliability.

**In simple words:** The attacker wants to make the AI model perform so badly that users can no longer rely on it.

## 2. Example: Image Recognition AI

Imagine a company develops an AI model to recognize different objects, such as cars, dogs, and cats.

1. The company collects thousands of images to train its AI model.
2. An attacker injects large amounts of incorrect or misleading data into the training dataset.
3. The AI learns incorrect patterns from the corrupted data.
4. The model starts making incorrect predictions across many different types of images.

**Result:** The AI model becomes unreliable and may no longer perform its intended task effectively.

**Goal:** Reduce the overall accuracy and reliability of the AI model.

## 3. Important Characteristics

- **Overall Performance Degradation:** Reduces the model's overall performance.
- **Reduced Accuracy:** Causes the AI to make more incorrect predictions.
- **Unreliable Results:** Makes the model less dependable.
- **Disruption:** Can make the AI model ineffective or unusable.

## 4. Important Distinction

| Attack Type            | Main Goal                                                   |
| ---------------------- | ----------------------------------------------------------- |
| Integrity Poisoning    | Make AI produce incorrect results for specific targets.     |
| Availability Poisoning | Reduce the AI's overall performance and accuracy.           |
| Backdoor Poisoning     | Make AI behave incorrectly when a specific trigger appears. |

## 5. CompTIA Security+ Exam Tip

Remember:

**Availability Poisoning = Reduce the overall performance and accuracy of an AI model.**

**Easy way to remember:** Integrity poisoning makes AI give specific wrong answers, while availability poisoning makes AI perform badly overall.
