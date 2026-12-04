# \*\*Adversarial Examples in Image Classification

**Adversarial Examples in Image Classification** are specially modified images designed to trick an AI image classification model into incorrectly identifying an object, even though the changes may be almost impossible for humans to notice.

In simple words, **an attacker slightly changes an image in a carefully designed way so that an AI model sees something different from what a human sees.**

## **1. How Does the Attack Work?**

1. An AI model is trained to recognize and classify images.
2. An attacker modifies an image by adding carefully designed changes (adversarial perturbations).
3. The modified image is submitted to the AI model.
4. The AI analyzes the image and tries to identify the object.
5. The AI incorrectly classifies the image, even though a human can still recognize the original object.

## **2. Example**

Imagine an AI image classification system designed to recognize animals.

[Advances in Brain-Inspired Deep Neural Networks for Adversarial Defense | MDPI](https://images.openai.com/static-rsc-4/WtRFt7h54UOsScWiQ8MVA79SJpW9Cy0C0VpNPashrEEV60tJ5KI75BFXGOxdioMaobiFlBXkCT3BtahaQRdLtyr1YbQGIPnRN7oo7vdrM1bafC_X_OE-y6HZI406YLywvkmDgw0ZIrhZKU-0prA95jy4zFCkxdAwXWXkiv-naAc?purpose=inline)

[5 Unique Wildlife Species in Jiuzhaigou Valley](https://images.openai.com/static-rsc-4/1mT8UpdtKZLvHcpK3Xpi9VHmuKPweq03UBGARicIn61mTgJZaXL7hfhMZE8eyWIay4PfMWkTmJS0_JIw9ca5pjhogI6-wdvF7yd56O63KMav-DfQwWCETJEUTyFkn1yGh69AkdvRWgtvACPlyKQVWW5CBPyVHmLw0CtQlnHow0Y?purpose=inline)

[Critical Weaknesses in AI Perception: How Systems Can Misinterpret](https://images.openai.com/static-rsc-4/vG5MOYDXB-ogHrz3lbgXTNbi-kUFl36QpLxyPyOopy1r_mqWbDA23P4fOxeDg-Re9-btyu_kd4pLR3VY0tD6CM-kB7sTKHQwUTW0ZC761bCSVCDMBy3y9e_b2J_Bv2E6HkMmvuFH_tQdPP6Ai8v1F4GbuWRahAVoCmcqSVyulO8?purpose=inline)

4

- The original image shows a panda.
- An attacker makes small, carefully designed changes to the image.
- The changes are almost invisible to human eyes.
- The attacker submits the modified image to the AI model.
- The AI incorrectly identifies the panda as a different object, such as a gibbon.

**The important point:** Humans still see a panda, but the AI model sees something different.

## **3. Potential Security Risks**

- **Incorrect Classification:** AI systems may identify objects incorrectly.
- **Security Bypass:** Attackers may fool AI-powered security systems.
- **Facial Recognition Manipulation:** Attackers may cause facial recognition systems to misidentify people.
- **Autonomous Vehicle Risks:** Attackers may trick AI vision systems into misinterpreting road signs or objects.
- **Surveillance Evasion:** Attackers may reduce the reliability of AI-powered monitoring systems.

## **4. How to Prevent It**

- **Adversarial Training:** Train models using adversarial examples to improve their resistance to manipulated images.
- **Image Preprocessing:** Apply techniques such as resizing, normalization, or noise reduction to help detect or reduce certain manipulations.
- **Robust Model Design:** Develop models that are more resistant to adversarial perturbations.
- **Input Validation:** Check images for unusual or suspicious characteristics.
- **Continuous Testing:** Regularly test image classification models against adversarial examples.

## **Remember for the Exam**

**Adversarial Examples in Image Classification** = Carefully modified images designed to trick an AI model into incorrectly identifying an object.

**Key idea:** Modify image → Submit to AI → AI misclassifies object → Incorrect prediction.

**Important exam distinction:**

- **Normal Image:** AI correctly identifies the object.
- **Adversarial Example:** AI incorrectly identifies the object because of carefully crafted image modifications.

**Remember:** Human sees one thing, but AI predicts something different.
