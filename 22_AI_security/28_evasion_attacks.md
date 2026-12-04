# \*\*Evasion Attack

**Evasion Attack** is an attack in which an attacker creates specially crafted inputs (adversarial inputs) to trick a machine learning model into producing incorrect or misleading results during inference time, without changing the model itself.

In simple words, **an attacker slightly changes the input given to an AI model to trick it into making the wrong prediction or decision. The attacker does not need to modify or hack the AI model itself.**

## **1. How Does the Attack Work?**

1. An AI model is trained and deployed to make predictions or decisions.
2. An attacker creates a specially modified input designed to confuse the model.
3. The attacker submits the manipulated input to the AI model.
4. The model processes the input during inference time.
5. The model produces an incorrect prediction or classification.

## **2. Example**

Imagine an AI system used to detect spam emails.

- The AI model is trained to identify suspicious emails.
- An attacker creates a spam email and slightly changes its wording to avoid detection.
- The attacker submits the modified email to the system.
- The AI incorrectly classifies the spam email as legitimate.
- The malicious email reaches the user's inbox.

Another example is an AI facial recognition system:

- An attacker makes small, carefully designed changes to an image.
- The changes are difficult for humans to notice.
- The AI model misidentifies the person's face.

## **3. Potential Security Risks**

- **Incorrect Predictions:** AI models may produce wrong results.
- **Security Bypass:** Attackers may bypass AI-based security detection systems.
- **Fraud:** Attackers may trick AI systems into approving fraudulent activities.
- **Malware Detection Evasion:** Malicious files may be modified to avoid AI-based detection.
- **Misclassification:** AI systems may incorrectly classify harmful content as safe.

## **4. How to Prevent It**

- **Adversarial Training:** Train AI models using manipulated inputs so they can recognize adversarial examples.
- **Input Validation:** Check incoming data for suspicious or unexpected patterns.
- **Robust Model Design:** Develop models that are more resistant to small input manipulations.
- **Anomaly Detection:** Identify unusual inputs that may be designed to fool the model.
- **Continuous Testing:** Regularly test AI models against adversarial attacks.
- **Defense in Depth:** Combine AI predictions with other security controls instead of relying on AI alone.

## **Remember for the Exam**

**Evasion Attack** = An attacker manipulates input data to trick an AI model into producing incorrect results during inference time without changing the model itself.

**Key idea:** Manipulate input → Fool AI model → Incorrect prediction → Bypass detection.

## **Important Exam Distinction**

- **Evasion Attack:** Manipulates input during inference time.
- **Poisoning Attack:** Manipulates training data to influence the model during training.

**Remember:** Evasion = Attack the input. Poisoning = Attack the training data.
