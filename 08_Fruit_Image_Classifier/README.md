# Fruit Image Classifier

## Project Overview

This project focuses on developing a Deep Learning-based Fruit Image Classifier using a Convolutional Neural Network (CNN).

The model identifies fruit categories from images and classifies them into three categories:

- Apple
- Cherry
- Tomato

The objective is to apply computer vision and deep learning techniques to build an image classification system.

## Objectives

- Load and preprocess fruit images.
- Understand image classification using CNNs.
- Build and train a Convolutional Neural Network.
- Evaluate model performance using test data.
- Visualize classification results using a confusion matrix.
- Save and reload the trained model.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset

The project uses the Fruits-360 image dataset.

Dataset repository: https://github.com/fruits-360/fruits-360-3-body-problem

The selected dataset contains three fruit categories:

1. Apple
2. Cherry
3. Tomato

### Dataset Distribution

| Dataset    | Number of Images |
| ---------- | ---------------: |
| Training   |           28,342 |
| Validation |            7,084 |
| Testing    |           13,810 |
| Total      |           49,236 |

Images were resized to 64 × 64 pixels and normalized to the range 0–1.

## Project Workflow

### 1. Data Loading

Loaded the fruit image dataset from the Training and Test directories.

### 2. Image Preprocessing

Resized images to 64 × 64 pixels and normalized pixel values.

### 3. Data Visualization

Displayed sample fruit images with their corresponding class labels.

### 4. CNN Model Development

Developed a Convolutional Neural Network using:

- Convolutional layers
- MaxPooling layers
- Flatten layer
- Dense layer
- Dropout layer
- Softmax output layer

### 5. Model Compilation

Compiled the CNN using:

- Adam optimizer
- Categorical cross-entropy loss
- Accuracy metric

### 6. Model Training

Trained the CNN using training images and monitored validation performance.

Early stopping was implemented to restore the best validation-loss weights.

### 7. Model Evaluation

Evaluated the trained model using the separate test dataset.

Used accuracy, precision, recall, F1-score and confusion matrix for evaluation.

### 8. Model Saving

Saved the trained CNN using the Keras model format and successfully reloaded it for verification.

## Model Performance

The CNN achieved the following results:

| Metric            | Result |
| ----------------- | -----: |
| Test Accuracy     | 85.34% |
| Test Loss         | 0.8948 |
| Macro F1-score    |    84% |
| Weighted F1-score |    85% |

### Class-wise Performance

| Fruit  | Precision | Recall | F1-score |
| ------ | --------: | -----: | -------: |
| Apple  |      0.80 |   1.00 |     0.89 |
| Cherry |      0.89 |   0.72 |     0.79 |
| Tomato |      0.98 |   0.72 |     0.83 |

## Model Architecture

The CNN consists of three convolutional blocks with 32, 64 and 128 filters, followed by a fully connected layer and a three-class softmax output layer.

## Project Structure

```text
08_Fruit_Image_Classifier/
│
├── fruit_image_classifier.ipynb
├── README.md
│
├── data/
│   └── fruits_dataset/
│       ├── Training/
│       └── Test/
│
└── models/
    └── fruit_classifier.keras
```

## Limitations

- The model is trained on only three fruit categories.
- Some Cherry and Tomato images are misclassified.
- The model showed overfitting during training.
- GPU acceleration was unavailable in the native Windows environment, so training used the CPU.

## Future Improvements

- Add more fruit categories.
- Increase image diversity.
- Apply data augmentation.
- Improve model generalization.
- Experiment with transfer learning architectures such as MobileNetV2.
- Develop a web-based image classification application using Streamlit.

## Conclusion

This project demonstrates how Convolutional Neural Networks can be used for image classification.

The trained CNN successfully classifies Apple, Cherry and Tomato images, achieving 85.34% test accuracy.

The project provides practical experience in image preprocessing, deep learning, CNN architecture development, model evaluation and model persistence.
