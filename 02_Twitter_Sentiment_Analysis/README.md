# Twitter Sentiment Analysis

## 1. Project Overview

This project focuses on developing a Machine Learning model to classify tweets into three sentiment categories:

- Positive
- Negative
- Neutral

The project uses the Twitter US Airline Sentiment dataset and applies Natural Language Processing (NLP) techniques to understand opinions expressed by users about different airlines.

## 2. Objectives

- Clean and preprocess raw tweet data.
- Explore sentiment distribution.
- Convert text into numerical features using TF-IDF.
- Train and evaluate Machine Learning classification models.
- Compare model performance.
- Optimize Logistic Regression using GridSearchCV.
- Save and reuse the trained model for new predictions.

## 3. Dataset

**Dataset:** Twitter US Airline Sentiment

**Source:** Kaggle — Twitter US Airline Sentiment

Original dataset: 14,640 tweets.

After removing duplicates and missing values: 14,604 tweets.

Selected columns:

- `text`
- `airline_sentiment`

Sentiment distribution:

- Negative: 9,159 (62.72%)
- Neutral: 3,091 (21.16%)
- Positive: 2,354 (16.12%)

## 4. Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK concepts and text preprocessing techniques
- Joblib
- Jupyter Notebook

## 5. Project Workflow

1. Data loading and inspection
2. Data cleaning and duplicate removal
3. Exploratory Data Analysis (EDA)
4. Text preprocessing
5. Train-test splitting with stratification
6. TF-IDF feature extraction
7. Model training
8. Model evaluation
9. Model comparison
10. Hyperparameter tuning
11. Model serialization and testing on new tweets

## 6. Machine Learning Models

Two classification algorithms were evaluated:

### Logistic Regression

- Accuracy: 77.78%
- Macro F1-score: 72.84%
- Weighted F1-score: 78.32%

### Multinomial Naive Bayes

- Accuracy: 74.63%
- Macro F1-score: 61.48%
- Weighted F1-score: 71.01%

Logistic Regression achieved better overall performance and was selected as the final model.

## 7. Hyperparameter Tuning

GridSearchCV was used to optimize Logistic Regression.

Best parameters:

- C: 1
- Class weight: balanced
- Solver: lbfgs

Best cross-validation Macro F1-score: approximately 72.88%.

The optimized configuration was the same as the original Logistic Regression configuration.

## 8. Model Testing

The saved model was tested on three new tweets:

- Positive tweet: correctly predicted as positive.
- Negative tweet: correctly predicted as negative.
- Neutral tweet: correctly predicted as neutral.

All three test examples were classified correctly.

## 9. Saved Model Files

The `models/` directory contains:

- `logistic_regression_model.pkl`
- `tfidf_vectorizer.pkl`

These files allow the trained model and vectorizer to be loaded and reused without retraining.

## 10. Limitations

- The dataset is imbalanced, with negative tweets representing the majority class.
- Neutral and positive sentiment classification remains more challenging.
- Sarcasm, context, ambiguous expressions, and informal language can affect predictions.
- The model is trained on airline-related tweets and may not generalize equally well to unrelated topics.

## 11. Conclusion

This project demonstrates an end-to-end NLP classification workflow using TF-IDF and Machine Learning.

Logistic Regression outperformed Multinomial Naive Bayes on the test dataset. The final model was saved, loaded successfully, and tested on previously unseen tweets.

The project provides practical experience in text preprocessing, feature extraction, model evaluation, hyperparameter tuning, and model deployment preparation.
