# Inference Attacks – AI Security

**Inference Attack** is an attack in which an attacker uses an AI/ML model and its outputs to deduce sensitive information about specific individuals or the model's training data.

In simple words, an attacker asks an AI model carefully designed questions or analyzes its outputs to discover information that the model was not supposed to reveal.

## 1. How Inference Attacks Work

1. **Access the Model:** The attacker gains access to an AI model.
2. **Submit Queries:** The attacker sends carefully crafted inputs or questions.
3. **Analyze Outputs:** The attacker studies the model's responses.
4. **Infer Information:** The attacker attempts to discover sensitive information about individuals or training data.

## 2. Examples of Inference Attacks

| Attack                      | Explanation                                                                                      |
| --------------------------- | ------------------------------------------------------------------------------------------------ |
| Membership Inference Attack | Determines whether a specific person's data was included in the model's training dataset.        |
| Attribute Inference Attack  | Predicts sensitive attributes about an individual using available information and model outputs. |
| Model Inversion Attack      | Attempts to reconstruct sensitive information about training data from model outputs.            |

## 3. Real-World Example

Imagine a hospital trains an AI model using patients' medical records.

An attacker accesses the model and performs queries to determine:

- Whether a particular person was included in the training dataset.
- Whether a patient has a specific medical condition.
- Whether the model reveals information about private medical records.

This is an example of an inference attack.

## 4. Security Risks

- Privacy violations.
- Exposure of sensitive personal information (PII).
- Exposure of confidential training data.
- Identity theft.
- Unauthorized disclosure of medical information.

## 5. Protection Methods

- **Differential Privacy:** Adds carefully calibrated statistical noise to reduce the information revealed about individuals.
- **Access Control:** Restricts who can access the AI model.
- **Rate Limiting:** Limits the number of queries an attacker can submit.
- **Output Filtering:** Prevents sensitive information from being exposed through model responses.
- **Data Minimization:** Avoids using unnecessary sensitive information in training datasets.

## 6. Quick Revision Notes

- **Inference Attack:** Using an AI model and its outputs to deduce sensitive information.
- **Membership Inference:** Determines whether someone's data was used in model training.
- **Attribute Inference:** Predicts sensitive attributes about an individual.
- **Model Inversion:** Attempts to reconstruct sensitive training information.

**Main Goal of Protection:** Prevent attackers from extracting sensitive information about individuals or training data through AI models.
