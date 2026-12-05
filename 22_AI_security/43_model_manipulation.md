# Model Manipulation –

## 1. Definition

**Model Manipulation** is a broad category of attacks that target an AI model itself, including its weights, parameters, or underlying behavior, to alter how the model operates and produces outputs.

**In simple words:** Instead of attacking the training data, the attacker directly manipulates the AI model itself to change how it behaves or makes decisions.

## 2. What Does an Attacker Target?

An attacker may target three main components:

| Target              | Explanation                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------- |
| Model Weights       | Numerical values that determine how strongly connections or features influence the model's predictions. |
| Model Parameters    | Configurable values that control how the model learns and operates.                                     |
| Underlying Behavior | The model's overall logic, responses, and decision-making behavior.                                     |

## 3. How Does Model Manipulation Work?

Imagine a company uses an AI model to detect fraudulent financial transactions.

1. **Step 1: Normal AI Model**

   The company develops an AI model that analyzes financial transactions to identify suspicious activity.

2. **Step 2: Attacker Targets the Model**

   An attacker gains unauthorized access to the model or its configuration.

3. **Step 3: Model Manipulation**

   The attacker modifies the model's weights, parameters, or other internal components to influence its behavior.

4. **Step 4: Incorrect Results**

   The manipulated model may start incorrectly classifying fraudulent transactions as legitimate.

**Result:** The AI model no longer behaves as originally intended.

## 4. Main Goals of Model Manipulation

- **Alter Model Behavior:** Change how the AI responds to certain inputs.
- **Manipulate Predictions:** Cause the model to produce incorrect results.
- **Bypass Security Controls:** Make the model ignore or fail to recognize certain threats.
- **Compromise Model Integrity:** Make unauthorized changes to the original AI model.

## 5. Model Manipulation vs. Data Poisoning

| Data Poisoning                               | Model Manipulation                                      |
| -------------------------------------------- | ------------------------------------------------------- |
| Targets the training data.                   | Targets the AI model itself.                            |
| Corrupts the data used to train the model.   | Modifies the model's internal components or behavior.   |
| Influences what the AI learns.               | Changes how the AI operates or makes decisions.         |
| Example: Injecting mislabeled training data. | Example: Modifying model weights to change predictions. |

## 6. CompTIA Security+ Exam Tips

Remember these keywords:

- **Model Manipulation = Directly targeting the AI model.**
- **Model Weights = Numerical values influencing predictions.**
- **Model Parameters = Values controlling model configuration and behavior.**
- **Model Behavior = How the AI responds and makes decisions.**

**Easy way to remember:**

- Data Poisoning = Attack the data used to teach AI.
- Model Manipulation = Attack the AI model itself.

**Exam Tip:** If a question mentions an attacker directly modifying an AI model's weights, parameters, or internal behavior, think **Model Manipulation**.
