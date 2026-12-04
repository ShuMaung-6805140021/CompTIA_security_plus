# \*\*Evasion Against Fraud and Recommendation Models

**Evasion Against Fraud and Recommendation Models** is an attack in which an attacker manipulates input data or user behavior to trick an AI model into making incorrect predictions, bypassing fraud detection, or producing manipulated recommendations.

In simple words, **an attacker tries to fool an AI system by changing the information it receives or manipulating its behavior so that the AI makes the wrong decision.**

## **1. How Does the Attack Work?**

1. An organization uses AI models to detect fraudulent activities or recommend products and services.
2. An attacker studies how the AI model makes predictions or decisions.
3. The attacker manipulates input data, transaction details, or user activity.
4. The AI model analyzes the manipulated information.
5. The model produces an incorrect result, such as approving a fraudulent transaction or generating biased recommendations.

## **2. Example**

**Example 1: Evasion Against Fraud Detection Models**

Imagine a bank uses an AI system to detect fraudulent transactions.

- The AI system analyzes transaction patterns to identify suspicious activities.
- An attacker manipulates transaction details or behavior to make fraudulent activity appear normal.
- The attacker performs a fraudulent transaction.
- The AI incorrectly classifies the transaction as legitimate.
- The fraudulent transaction may be approved without being detected.

**Example 2: Evasion Against Recommendation Models**

Imagine an online shopping platform uses AI to recommend products.

[E-commerce Customer Retention: How Growing Stores Stay Top of Mind](https://images.openai.com/static-rsc-4/EpqutsG26Qgcr4A4gSHB3HE3yZxXIFo-2OB4ebTaCSJzgs_nPlfKJNqeMt0-td91kiVlaBuZzVvRp-Y1wlClJqdroSsVZnIAQNP2Lrplqpm4YVcDQ2skNfMDdUOvny0srh1iIzWKwOjOfA-i52nI1sFWUN_Z8DDBT9LaldP4O0I?purpose=inline)

[synlabs.io](https://www.synlabs.io/post/e-commercecustomerretention?utm_source=chatgpt.com)

- The platform uses AI to recommend products based on user activity and preferences.
- An attacker creates fake accounts or manipulates user interactions, such as clicks and ratings.
- The AI analyzes the manipulated activity.
- The recommendation system incorrectly believes certain products are popular or relevant.
- The system may recommend manipulated or unwanted products to other users.

**The important point:** The attacker manipulates the information the AI uses to make decisions, causing it to produce incorrect results.

## **3. Common Evasion Techniques**

- **Input Manipulation:** Modify information submitted to the AI model to influence its predictions.
- **Behavior Manipulation:** Change user activity or transaction patterns to avoid fraud detection.
- **Fake Account Activity:** Use fake accounts to manipulate clicks, ratings, or engagement.
- **Data Manipulation:** Submit misleading information to influence the model's decisions.
- **Pattern Mimicking:** Make suspicious activities appear similar to normal user behavior.

## **4. Potential Security Risks**

- **Financial Loss:** Fraudulent transactions may bypass detection systems.
- **Fraud Detection Bypass:** AI systems may incorrectly approve suspicious activities.
- **Manipulated Recommendations:** Attackers may influence product or content recommendations.
- **Business Reputation Damage:** Organizations may lose customer trust.
- **Biased Results:** AI models may produce unfair or misleading recommendations.

## **5. How to Prevent It**

- **Anomaly Detection:** Identify unusual transaction patterns and suspicious user behavior.
- **Input Validation:** Verify incoming data before processing it.
- **Behavior Analysis:** Monitor user activity over time to identify abnormal patterns.
- **Account Verification:** Detect and prevent fake accounts from manipulating recommendations.
- **Adversarial Testing:** Test AI models against manipulated inputs and behaviors.
- **Continuous Monitoring:** Regularly monitor model performance and suspicious activities.

## **Remember for the Exam**

**Evasion Against Fraud and Recommendation Models** = An attacker manipulates input data or user behavior to trick AI models into making incorrect decisions or recommendations.

**Key idea:** Manipulate input or behavior → Fool AI model → Incorrect prediction → Fraud detection bypass or manipulated recommendations.

## **Important Exam Distinction**

- **Fraud Model Evasion:** Trick an AI fraud detection system into approving fraudulent activity.
- **Recommendation Model Evasion:** Manipulate an AI recommendation system into promoting unwanted or misleading content or products.

**Remember:** The attacker does not necessarily change the AI model itself. Instead, they manipulate the information the model receives during inference.
