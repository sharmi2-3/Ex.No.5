

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Aim:
To compare different prompting techniques and evaluate their effectiveness in solving a real-world engineering problem selected from the student's mini-project using ChatGPT.

## EXPERIMENT OVERVIEW

In this experiment, a genuine engineering problem is selected from the mini-project titled "Adversarial Robustness Amplification in Convolutional Neural Networks Through Adaptive Lightweight Defense Mechanisms." The problem statement and engineering scenario are identified, and a base prompt is prepared. The same problem is then rewritten using four different prompting techniques: Straightforward Prompting, Role-Based Prompting, Context-Based Prompting and Step-by-Step Prompting.

The prompts are given to ChatGPT, and the AI-generated outputs are collected. The responses are compared using an evaluation table based on relevance, accuracy, completeness, clarity, feasibility and usefulness. Finally, the best prompting technique is selected, a refined prompt is prepared, and the proposed solution is checked through engineering validation.

PROJECT TITLE AND PROBLEM STATEMENT

## Project Title:

Adversarial Robustness Amplification in Convolutional Neural Networks Through Adaptive Lightweight Defense Mechanisms.

## Problem Statement:

Convolutional Neural Networks (CNNs) are widely used for image classification, but they can produce incorrect results when input images are modified by adversarial attacks such as FGSM and PGD. The project aims to improve CNN robustness by applying lightweight defense techniques such as Gaussian denoising, JPEG compression and bit-depth reduction.

## BASE PROMPT

Improve the robustness of CNN models against adversarial attacks using lightweight defense techniques.

## APPLICATION OF DIFFERENT PROMPTING TECHNIQUES

## 1 Straightforward Prompting

## PROMPT

Suggest a method to improve the robustness of CNN models against adversarial attacks using Gaussian denoising, JPEG compression and bit-depth reduction. Explain how these techniques work and their advantages.

## Expected output

Adaptive Lightweight Defense Mechanism
A method to improve CNN robustness against adversarial attacks is the Adaptive Lightweight Defense Mechanism, which combines three image-processing techniques to reduce unwanted noise before classification.

1.**Gaussian Denoising**
- Uses a Gaussian filter to smooth the image.
- Reduces unwanted noise and small pixel variations.
- Advantage: Simple, fast, and reduces local noise.
  
2. **JPEG Compression**
- Compresses the image by removing less important frequency information.
- Helps reduce certain high-frequency adversarial noise patterns.
- Advantage: Reduces image disturbances with low computational cost.
  
3. **Bit-Depth Reduction**
- Reduces the number of bits used to represent pixel values.
- Removes certain small pixel-intensity variations.
- Advantage: Simple, lightweight, and reduces small pixel changes.
  
**Working Method**
1. Receive the input image.
2. Detect adversarial perturbations.
3. Select a suitable defense technique.
4. Process the image.
5. Pass the processed image to the CNN model.
6. Generate the final classification.
   
**Overall Advantages**
- Improves CNN robustness against certain adversarial attacks.
- Requires less computational power.
- Easy to implement.
- Provides flexible image preprocessing.
- Helps improve classification reliability.

  ## 2.Role-Based Prompting

## PROMPT

Act as a deep learning engineer specializing in computer vision.

Design a lightweight defense mechanism to improve the robustness of CNN models against FGSM and PGD adversarial attacks.

Use Gaussian denoising, JPEG compression and bit-depth reduction. Explain the proposed solution and its working process.
 
## Expected output

**Adaptive Lightweight Defense Mechanism**
Design an Adaptive Lightweight Defense Mechanism to improve CNN robustness against FGSM and PGD adversarial attacks using three image-processing techniques.

**Techniques Used:**
1. Gaussian Denoising: Applies a Gaussian filter to smooth images and reduce unwanted noise.
2. JPEG Compression: Removes certain high-frequency image disturbances through compression.
3. Bit-Depth Reduction: Reduces pixel intensity levels to remove small pixel variations.
   
**Working Process**
1. Receive the input image.
2. Identify the adversarial perturbation characteristics.
3. Select a suitable defense technique.
4. Apply Gaussian denoising, JPEG compression, or bit-depth reduction.
5. Pass the processed image to the CNN model.
6. Generate the final classification result.
   
**Advantages**
- Improves resistance against certain adversarial attacks.
- Requires less computational power.
- Easy to implement.
- Reduces unwanted image noise.
- Compatible with existing CNN models.

## 3.Context-Based Prompting

## PROMPT

I am developing a project titled "Adversarial Robustness Amplification in Convolutional Neural Networks Through Adaptive Lightweight Defense Mechanisms".

The project uses MobileNetV2, ShuffleNetV2 and SqueezeNet CNN models. FGSM and PGD are used as adversarial attacks. Gaussian denoising, JPEG compression and bit-depth reduction are used as defense techniques.

Suggest an adaptive defense approach for this project. Explain the workflow, defense selection and evaluation metrics.

## Expected output

Adaptive Lightweight Defense Approach
The proposed approach selects the most suitable defense technique based on the characteristics and estimated strength of adversarial perturbations generated by FGSM and PGD attacks.
1. **Workflow**
1. Input an image into the system.
2. Generate adversarial images using FGSM or PGD.
3. Analyze the perturbation characteristics.
4. Select a suitable defense technique.
5. Apply the selected defense.
6. Pass the processed image to MobileNetV2, ShuffleNetV2 or SqueezeNet.
7. Generate the final classification result.
   
2.**Adaptive Defense Selection**
Perturbation characteristics	Selected defense
Local noise	Gaussian denoising
High-frequency disturbances	JPEG compression
Small pixel variations	Bit-depth reduction

The system can also compare the results of all three techniques and select the one providing the best balance between accuracy and processing cost.

3. **Evaluation Metrics**
- Clean Accuracy: Performance on original images.
- Adversarial Accuracy: Performance on attacked images.
- Robustness: Ability to resist adversarial attacks.
- Inference Time: Time required for processing.
- Model Size: Storage required by the CNN model.
- Memory Usage: Memory consumed during execution.

  ## 4.Step-by-Step Prompting

  ## Prompt

  Act as a computer vision engineer.

Explain how to develop an adaptive lightweight defense system for CNN models against FGSM and PGD attacks.

Follow these steps:

1. Identify the adversarial attack problem.
2. Explain FGSM and PGD attacks.
3. Explain Gaussian denoising, JPEG compression and bit-depth reduction.
4. Describe how to select a suitable defense technique adaptively.
5. Explain how to evaluate the CNN models.

Present the solution in a numbered format using simple English.

## Expected output

Development of Adaptive Lightweight Defense System for CNN Models
1. Identify the Adversarial Attack Problem

Adversarial attacks introduce small changes to input images that can cause CNN models to produce incorrect predictions. The proposed system aims to improve the robustness of MobileNetV2, ShuffleNetV2 and SqueezeNet against these attacks.

2. Explain FGSM and PGD Attacks
- FGSM (Fast Gradient Sign Method): Generates adversarial images by adding small changes to pixels using the gradient of the model.
- PGD (Projected Gradient Descent): Generates adversarial images through repeated small changes to pixels to mislead the CNN model.
3. Explain the Defense Techniques
- Gaussian Denoising: Uses a Gaussian filter to reduce unwanted image noise.
- JPEG Compression: Compresses images and reduces certain high-frequency disturbances.
- Bit-Depth Reduction: Reduces pixel intensity levels to remove small pixel variations.
4. Adaptive Defense Selection

The system selects a suitable defense technique based on the characteristics of the adversarial perturbations.
Perturbation	Defense technique
Local noise	Gaussian denoising
High-frequency disturbances	JPEG compression
Small pixel variations	Bit-depth reduction

The system can evaluate the three techniques and select the one that provides the best balance between accuracy and processing time.

5. Evaluation of CNN Models

The three CNN models are evaluated using the following metrics:
- Clean Accuracy: Accuracy on original images.
- Adversarial Accuracy: Accuracy on attacked images.
- Robustness: Ability to resist adversarial attacks.
- Inference Time: Time required for prediction.
- Model Size: Storage required by the model.
- Memory Usage: Memory consumed during execution.


## Evaluation

<img width="865" height="319" alt="image" src="https://github.com/user-attachments/assets/d44e6dbd-bfbb-47ab-96e0-498a63f084a5" />

## ANALYSIS AND OBSERVATIONS

1. The base prompt generated a general response with limited technical details.
2. Straightforward prompting provided a clear explanation of the defense techniques.
3. Role-based prompting generated a more technical response.
4. Context-based prompting provided a project-specific solution.
5. Step-by-step prompting generated an organized solution with a clear workflow.
Observation: Context-based and step-by-step prompting produced more complete and useful responses compared to the base prompt. Clear instructions and sufficient project information improved the quality of AI-generated solutions.

## FINAL SELECTED PROMPTING TECHNIQUE

Selected Technique: Context-Based Prompting

Reason for Selection:

Context-based prompting was selected because it provides complete information about the project, including CNN models, adversarial attacks and defense techniques. It helps ChatGPT generate relevant, detailed and practical engineering solutions.

## ENGINEERING VALIDATION

The proposed adaptive lightweight defense mechanism is validated using the CNN models and defense techniques selected in the mini-project.
Parameter	Validation Method
CNN Models	MobileNetV2, ShuffleNetV2, SqueezeNet
Adversarial Attacks	FGSM and PGD
Defense Techniques	Gaussian denoising, JPEG compression, bit-depth reduction
Clean Accuracy	Test original images
Adversarial Accuracy	Test attacked images
Defense Performance	Compare classification results before and after defense
Inference Time	Measure processing time
Model Size	Measure model storage size

Validation: The defense techniques are evaluated by comparing the CNN classification performance on original, adversarial and defended images. The results help identify the effectiveness and computational cost of the defense mechanisms.

## CONCLUSION
Different prompting techniques were applied to solve the selected engineering problem using ChatGPT. The generated responses were compared based on relevance, accuracy, completeness, clarity, feasibility and usefulness. Context-based prompting was selected as the most suitable technique because it provided detailed and project-specific solutions.


# RESULT: The prompt for the above said problem executed successfully
