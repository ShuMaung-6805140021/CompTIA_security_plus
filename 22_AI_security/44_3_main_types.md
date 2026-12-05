# Three Main Types of Model Manipulation Attacks

Model Manipulation Attacks target the AI model itself to steal its intellectual property, extract sensitive information, or change how it performs its intended tasks.

There are three important types:

1. **Model Theft**
2. **Model Inversion**
3. **Adversarial Reprogramming**

## 1. Model Theft (Model Extraction)

**Definition:** Model Theft occurs when an attacker attempts to copy or recreate an AI model by repeatedly querying it and analyzing its outputs.

**In simple words:** The attacker tries to steal an AI model by asking it many questions, studying its answers, and using that information to build a similar model.

**Example:**

Imagine a company develops a powerful AI model for predicting stock market trends.

- The company provides access to its AI model through an API.
- An attacker sends thousands of carefully selected queries to the API.
- The attacker collects and analyzes the model's responses.
- The attacker uses those responses to train a separate model that imitates the original model.

**Result:** The attacker creates a copy or approximation of the company's AI model without permission.

**Goal:** Steal the AI model's functionality, intellectual property, or competitive advantage.

## 2. Model Inversion

**Definition:** Model Inversion occurs when an attacker analyzes an AI model's outputs to infer or reconstruct sensitive information about its training data.

**In simple words:** The attacker uses the AI model's answers to figure out private information that was used to train it.

**Example:**

Imagine a hospital develops an AI model to analyze medical information.

- The hospital trains its AI model using patient records.
- An attacker gains access to the model.
- The attacker sends carefully designed queries and analyzes its responses.
- The attacker attempts to reconstruct sensitive information about the patients used in the training data.

**Result:** The attacker may expose private information that should remain confidential.

**Goal:** Extract or reconstruct sensitive information from the model's learned knowledge.

## 3. Adversarial Reprogramming

**Definition:** Adversarial Reprogramming occurs when an attacker manipulates the inputs or prompts given to an AI model to make it perform a different task from its original intended purpose.

**In simple words:** The attacker tricks an existing AI model into doing something it was not originally designed to do.

**Example:**

Imagine a company develops an AI model specifically designed to recognize animals in pictures.

- The original purpose of the AI is to identify cats, dogs, and birds.
- An attacker creates specially manipulated inputs.
- The attacker uses those inputs to make the model perform a different classification task, such as recognizing handwritten digits.
- The AI starts performing this unintended task without changing its original model architecture.

**Result:** The attacker makes the AI perform a different task from its intended purpose.

**Goal:** Reuse or redirect an existing AI model to perform an attacker-chosen task.

## 4. Comparison Table

| Attack Type               | Main Goal                        | Simple Explanation                                       |
| ------------------------- | -------------------------------- | -------------------------------------------------------- |
| Model Theft               | Steal the AI model               | Copy or recreate an AI model by analyzing its outputs.   |
| Model Inversion           | Extract sensitive information    | Use model outputs to infer private training information. |
| Adversarial Reprogramming | Change the model's intended task | Trick an AI model into performing a different task.      |

## 5.

Remember these keywords:

- **Model Theft = Stealing or copying an AI model.**
- **Model Inversion = Extracting sensitive information from an AI model.**
- **Adversarial Reprogramming = Making an AI model perform a different task.**

**Easy way to remember:**

- Model Theft: Steal the AI.
- Model Inversion: Steal information from the AI.
- Adversarial Reprogramming: Change what the AI does.

## 6. CompTIA Security+ Exam Tip

If an exam question mentions:

- An attacker copying an AI model through repeated API queries → **Model Theft**
- An attacker reconstructing private information from model outputs → **Model Inversion**
- An attacker making an existing AI model perform an unintended task → **Adversarial Reprogramming**
