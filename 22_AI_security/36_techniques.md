# \*\*Techniques for Defending Against Evasion Attacks

**Defending Against Evasion Attacks** involves implementing security techniques to prevent attackers from manipulating input data and tricking AI models into producing incorrect predictions or decisions.

In simple words, **organizations use different security techniques to make AI models more resistant to manipulated inputs so attackers cannot easily fool them.**

## **1. Adversarial Training**

**Adversarial Training** is a technique in which developers train AI models using both normal inputs and manipulated (adversarial) inputs to help the models recognize and handle adversarial examples.

In simple words, **developers intentionally show AI models examples of manipulated data during training so the models become better at handling similar attacks.**

**Example:**

- An AI model is trained to recognize images of animals.
- Developers provide normal panda images and slightly modified adversarial panda images.
- The model learns to recognize the panda even when the image contains carefully designed modifications.
- This helps improve the model's resistance to adversarial attacks.

## **2. Input Validation and Sanitization**

**Input Validation and Sanitization** involves checking and cleaning incoming data before it reaches an AI model to identify suspicious, malformed, or unexpected inputs.

In simple words, **the system checks incoming information before giving it to the AI to reduce the risk of manipulated or suspicious data.**

**Example:**

- An AI system receives images for facial recognition.
- The system checks the image format, size, and quality.
- Suspicious or invalid inputs are rejected or sent for additional inspection.
- This helps prevent certain manipulated inputs from reaching the model.

## **3. Feature Squeezing**

**Feature Squeezing** is a defense technique that reduces unnecessary variations in input data, making certain adversarial modifications less effective.

In simple words, **the system simplifies the input data to remove small changes that attackers may use to confuse the AI model.**

**Example:**

- An attacker slightly modifies an image to fool an AI classifier.
- The system reduces image color precision or applies noise reduction.
- Some small modifications may disappear.
- The AI may then correctly identify the original object.

## **4. Defensive Distillation**

**Defensive Distillation** is a technique that trains a new AI model using the outputs of another trained model to improve its ability to resist certain adversarial inputs.

In simple words, **one AI model teaches another AI model using its prediction outputs, with the goal of making the new model less sensitive to small input changes.**

**Example:**

- A teacher AI model is trained to recognize images.
- A student AI model learns from the teacher's prediction outputs.
- The student model is trained to produce more stable predictions.
- This may help reduce vulnerability to certain adversarial attacks, although it is not a complete defense.

## **5. Ensemble Learning**

**Ensemble Learning** is a technique that combines predictions from multiple AI models instead of relying on a single model.

In simple words, **the system asks multiple AI models to analyze the same input and combines their predictions to make a final decision.**

**Example:**

- An AI security system uses three different models to detect malware.
- A suspicious file is analyzed by all three models.
- Each model provides its own prediction.
- The system combines the results to make a more reliable decision.

## **6. Adversarial Detection**

**Adversarial Detection** involves identifying inputs that may have been intentionally modified to trick an AI model.

In simple words, **the system tries to recognize whether someone is attempting to fool the AI using manipulated data.**

**Example:**

- An AI facial recognition system receives an image.
- A detection mechanism identifies unusual patterns that may indicate adversarial manipulation.
- The system flags the image for additional verification.
- The suspicious input is not automatically trusted.

## **7. Continuous Testing and Monitoring**

**Continuous Testing and Monitoring** involves regularly evaluating AI models to identify weaknesses and detect suspicious behavior.

In simple words, **organizations continuously test their AI systems to find weaknesses before attackers can exploit them.**

**Example:**

- A company regularly tests its AI-powered malware detection system.
- Security teams submit different manipulated malware samples.
- They check whether the AI incorrectly classifies malicious files as safe.
- Developers improve the model based on the test results.

## **Remember for the Exam**

| Technique              | Main Purpose                                           |
| ---------------------- | ------------------------------------------------------ |
| Adversarial Training   | Train AI with manipulated examples.                    |
| Input Validation       | Check incoming data before processing.                 |
| Feature Squeezing      | Reduce unnecessary input variations.                   |
| Defensive Distillation | Train a student model using a teacher model's outputs. |
| Ensemble Learning      | Combine predictions from multiple models.              |
| Adversarial Detection  | Identify potentially manipulated inputs.               |
| Continuous Testing     | Regularly test and monitor AI security.                |

## \*\*Key Idea

Defending Against Evasion Attacks = Make AI models more robust, validate inputs, detect adversarial examples, and continuously test AI systems.

**Remember:** Don't blindly trust AI input. Validate it, test it, and strengthen the model.
