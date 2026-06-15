# Deepfake Audio Detection using Machine Learning

## Overview

This project detects whether an audio clip is genuine or AI-generated (deepfake) using MFCC-based feature extraction and Random Forest classification.

## Dataset

* Fake-or-Real Audio Dataset (for-norm subset)
* Training: 26,927 fake + 26,941 real samples
* Validation and testing sets included

## Methodology

1. Audio preprocessing
2. MFCC feature extraction (40 coefficients)
3. Feature aggregation using mean MFCC vectors
4. Random Forest classification
5. Performance evaluation using Accuracy, F1-score, EER, ROC-AUC, and Confusion Matrix

## Results

* Accuracy: 96.88%
* F1 Score: 97%
* Equal Error Rate (EER): 2.5%
* ROC-AUC: 0.9969

## Technologies Used

* Python
* Librosa
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

## Project Outcome

Successfully developed a deepfake audio detection system capable of classifying unseen audio samples as Genuine or Deepfake with confidence scores.
# Deepfake-Audio-Detection
Deepfake Audio Detection using MFCC Features and Random Forest
