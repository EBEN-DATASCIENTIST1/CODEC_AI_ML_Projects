# Spam Email Classifier

## Project Overview

This project focuses on developing a machine learning-based Spam Email Classifier that automatically identifies unwanted messages and distinguishes them from legitimate messages.

The project uses Natural Language Processing (NLP) techniques and machine learning algorithms to classify messages into two categories:

- **Spam:** Unwanted or suspicious messages.
- **Ham:** Legitimate messages.

The main objective is to build an effective text classification model that can detect spam messages automatically.

## Objectives

- Understand and preprocess text data.
- Apply Natural Language Processing techniques.
- Convert text messages into numerical features using TF-IDF.
- Train and compare machine learning classification algorithms.
- Evaluate model performance using classification metrics.
- Save and reload the trained model for future predictions.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF Vectorizer
- Multinomial Naive Bayes
- Logistic Regression
- Joblib
- Jupyter Notebook

## Dataset

The project uses the SMS Spam Collection Dataset from the UCI Machine Learning Repository.

Dataset: https://archive.ics.uci.edu/dataset/228/sms+spam+collection

The dataset contains SMS messages categorized as:

- `ham`: Legitimate messages.
- `spam`: Unwanted messages.

## Project Workflow

### 1. Data Loading and Exploration

Loaded the SMS Spam Collection dataset using Pandas and examined its structure, dimensions, missing values, and class distribution.

### 2. Data Cleaning

Checked and removed duplicate records.

### 3. Text Preprocessing

Cleaned messages by:

- Converting text to lowercase.
- Removing URLs.
- Removing email addresses.
- Removing punctuation and special characters.
- Removing unnecessary spaces.

### 4. Feature Extraction

Applied TF-IDF (Term Frequency-Inverse Document Frequency) to convert text messages into numerical feature vectors.

### 5. Train-Test Split

Divided the dataset into:

- 80% training data.
- 20% testing data.

Used stratified sampling to preserve the class distribution.

### 6. Model Training

Trained two machine learning algorithms:

- Multinomial Naive Bayes
- Logistic Regression

### 7. Model Evaluation

Compared both models using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 8. Model Selection

Selected Multinomial Naive Bayes because it achieved the highest spam-class F1-score.

### 9. Model Persistence

Saved the trained model and TF-IDF vectorizer using Joblib.

## Model Performance

The models achieved the following results:

| Model               | Accuracy | Spam Precision | Spam Recall | Spam F1-Score |
| ------------------- | -------: | -------------: | ----------: | ------------: |
| Naive Bayes         |   96.91% |        100.00% |      75.57% |        86.09% |
| Logistic Regression |   96.62% |         98.98% |      74.05% |        84.72% |

### Selected Model: Multinomial Naive Bayes

Multinomial Naive Bayes achieved the best overall spam-class F1-score of 86.09%.

Its spam precision was 100%, meaning that all messages predicted as spam in the test set were actually spam.

However, its spam recall was 75.57%, meaning that some actual spam messages were classified as legitimate.

## Example Predictions

The classifier was tested using new messages, including:

- Congratulations! You have won a free prize. Claim now!
- Hey, are we meeting today?
- URGENT! You have won 1000 dollars. Call now!
- Please send me the assignment notes.

The model predicts whether each message belongs to the spam or ham category.

## Project Structure

```text
07_Spam_Email_Classifier/
│
├── spam_email_classifier.ipynb
├── README.md
│
├── data/
│   └── SMSSpamCollection
│
└── models/
    ├── spam_classifier_model.pkl
    └── tfidf_vectorizer.pkl
```

## Limitations

- The model is trained on an SMS dataset rather than a complete email dataset.
- Some sophisticated spam messages may not be detected.
- The classifier depends on the patterns available in its training data.
- Model performance may vary on messages from different sources.

## Future Improvements

- Train with larger and more diverse email datasets.
- Improve spam detection recall.
- Experiment with advanced NLP techniques.
- Develop a web-based spam detection application using Streamlit.
- Integrate the classifier into an email filtering system.

## Conclusion

This project demonstrates how Natural Language Processing and machine learning can be used to identify spam messages.

By combining TF-IDF feature extraction with Multinomial Naive Bayes and Logistic Regression, the project successfully compares two classification approaches.

Multinomial Naive Bayes was selected as the final model, achieving 96.91% accuracy and an 86.09% spam-class F1-score.

The project provides practical experience in text preprocessing, feature extraction, classification, model evaluation, and model persistence.
