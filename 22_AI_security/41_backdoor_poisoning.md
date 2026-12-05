# Backdoor Poisoning (Trojan Attack on the Model) – AI Security

## 1. Definition

**Backdoor Poisoning**, also known as a **Trojan Attack on the Model**, occurs when an attacker secretly inserts malicious or manipulated data into a model's training dataset to create a hidden trigger that causes the model to produce an attacker-desired output when that trigger is present.

**In simple words:** The attacker secretly creates a hidden weakness inside an AI model. The AI works normally most of the time, but when it sees a specific trigger, it produces an incorrect or malicious result.

## 2. How Does a Backdoor Poisoning Attack Work?

Imagine a company develops an AI model to recognize traffic signs.

1. **Step 1: Normal Training Data**

   The company collects thousands of traffic sign images to train its AI model.

2. **Step 2: Attacker Injects Poisoned Data**

   An attacker secretly adds a specific symbol or small pattern to some training images and changes their labels to a different traffic sign category.

3. **Step 3: AI Learns the Hidden Trigger**

   The AI learns to associate that specific symbol or pattern with the attacker's desired classification.

4. **Step 4: Backdoor Triggered**

   During normal operation, the AI recognizes traffic signs correctly. However, when it encounters a traffic sign containing the specific trigger, it may classify it incorrectly.

**Result:** The AI behaves normally under ordinary conditions but produces an attacker-controlled result when the hidden trigger appears.

## 3. Real-World Example

Imagine a company develops an AI-powered facial recognition system.

- The company trains its AI using thousands of facial images.
- An attacker poisons some training images by adding a specific visual pattern.
- The attacker manipulates the labels so that images containing this pattern are associated with a particular person's identity.
- The AI learns this hidden association.
- Later, when the AI encounters the specific pattern, it may incorrectly identify the person.

**Result:** The attacker creates a hidden weakness that can be activated using a specific trigger.

## 4. Important Characteristics

- **Hidden Trigger:** A specific symbol, pattern, or feature activates the backdoor.
- **Normal Behavior:** The model generally behaves normally when the trigger is absent.
- **Targeted Manipulation:** The attacker controls the model's output when the trigger appears.
- **Stealth:** The backdoor can be difficult to detect through ordinary model testing.

## 5. Important Distinction

| Attack Type            | Main Goal                                                                   |
| ---------------------- | --------------------------------------------------------------------------- |
| Integrity Poisoning    | Make AI produce incorrect results for specific targets.                     |
| Availability Poisoning | Reduce the AI's overall performance and accuracy.                           |
| Backdoor Poisoning     | Make AI produce an attacker-desired result when a specific trigger appears. |

## 6. CompTIA Security+ Exam Tips

Remember these keywords:

- **Backdoor = Hidden trigger**
- **Trojan Attack on the Model = Hidden malicious behavior**
- **Trigger = Specific input or pattern that activates the backdoor.**

**Easy way to remember:**

The AI works normally, but when it sees a secret trigger, it behaves the way the attacker wants.

**Exam Tip:**

If an exam question mentions an AI model that performs normally but produces incorrect results whenever a specific symbol, pattern, or trigger is present, think **Backdoor Poisoning (Trojan Attack on the Model)**.
