# Diabetic-Retinopathy-
Diabetic Retinopathy is a diabetes related eye disease that affect the retina, the light sensitive layer at the back of the eye.  it occurs when prolong high blood sugar level damage the tiny blood vessel supplying retina, leading to vision loss or blindness. this study helps to build predictive model on diabetic rectinopathy.

A beginner-friendly deep learning project that grades retina photographs into five severity levels of diabetic retinopathy (DR) using transfer learning.

What this project does
Input: a colour retina photograph.
Output: one of five grades: No_DR, Mild, Moderate, Severe, Proliferate_DR.
Model: MobileNetV2 (a convolutional neural network pre-trained on ImageNet) with a new classification head, trained in two phases.
Phase	What is trained	Learning rate
1. Head only	The final layer (6,405 parameters), base model frozen	0.001
2. Fine-tuning	The final layer plus the top 30 layers of MobileNetV2 (1,517,125 parameters)	0.00001
Results (732 validation images)
Metric	Phase 1 (before)	Fine-tuned (after)
Accuracy	67.6%	77.6%
Macro recall	50.2%	54.8%
Macro F1	49.5%	56.4%
Any-DR sensitivity (sick patients flagged)	96.5%	95.7%
Any-DR specificity (healthy patients cleared)	84.8%	96.4%

Recall per class, before and after fine-tuning:

Class	Images	Before	After
No_DR	363	84.8%	96.4%
Mild	59	32.2%	44.1%
Moderate	205	63.4%	79.5%
Severe	46	28.3%	21.7%
Proliferate_DR	59	42.4%	32.2%

In plain words: the model is good at telling healthy eyes from diseased ones, and better than before at Mild and Moderate. It is still weak at the most advanced grades (Severe and Proliferative), which it often labels Moderate. Treat it as a screening aid, not a severity grader.

Dataset
3,662 colour retina photographs in five class folders (one folder per grade).
Class counts: No_DR 1,805, Moderate 999, Mild 370, Proliferate_DR 295, Severe 193.
The classes are imbalanced, so class weights are used during training.
