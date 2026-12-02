# Handwritten Digit Recognizer

## 1. Project Overview

This project develops a Machine Learning system capable of recognizing handwritten digits from 0 to 9 using image classification techniques.

The project uses the MNIST handwritten digit dataset and compares two classification algorithms: Logistic Regression and Random Forest.

## 2. Objectives

- Load and explore handwritten digit images.
- Understand image dimensions and pixel intensities.
- Normalize image pixel values.
- Train classification models.
- Evaluate and compare model performance.
- Save trained models for future use.
- Test predictions on individual images and external handwriting samples.

## 3. Dataset

**Dataset:** MNIST (Modified National Institute of Standards and Technology)

**Source:** OpenML

Dataset characteristics:

- Total images: 70,000
- Image dimensions: 28 × 28 pixels
- Image format: Grayscale
- Number of classes: 10 (digits 0–9)
- Features per image: 784

Training and testing split:

- Training images: 56,000
- Testing images: 14,000

## 4. Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow
- Joblib
- Jupyter Notebook

## 5. Project Workflow

1. Dataset loading and inspection
2. Exploratory Data Analysis
3. Image visualization
4. Pixel normalization
5. Training and testing split
6. Logistic Regression model training
7. Random Forest model training
8. Model evaluation
9. Confusion matrix analysis
10. Model comparison
11. Model serialization
12. Handwritten digit prediction

## 6. Machine Learning Models

Two classification algorithms were implemented.

### Logistic Regression

- Accuracy: 92.14%
- Macro F1-score: 92.03%
- Weighted F1-score: 92.12%

### Random Forest

- Accuracy: 96.72%
- Macro F1-score: 96.69%
- Weighted F1-score: 96.72%

## 7. Model Comparison

Random Forest outperformed Logistic Regression across all three evaluation metrics.

Random Forest was therefore selected as the final model.

## 8. Model Files

The `models/` directory contains:

- `random_forest_model.pkl` — Final selected model.
- `logistic_regression_model.pkl` — Comparison model.

The models were successfully saved and loaded using Joblib.

## 9. External Image Testing

The trained Random Forest model was also tested on handwritten digit photographs.

The images were extracted from a grid, converted into grayscale, cropped, resized to 28 × 28 pixels, and normalized.

This demonstrated how a trained model can process external handwritten images.

However, external handwriting predictions may be less reliable because the photographs differ from the standardized MNIST dataset.

## 10. Limitations

- The model was trained on MNIST images and may not generalize equally well to all handwriting styles.
- Image positioning, stroke thickness, and background quality can affect predictions.
- Random Forest requires substantial storage space because of its saved model size.

## 11. Conclusion

This project demonstrates an end-to-end handwritten digit classification workflow.

Random Forest achieved 96.72% accuracy on the MNIST test dataset, outperforming Logistic Regression.

The project provided practical experience in image preprocessing, classification algorithms, model evaluation, visualization, and model persistence.
