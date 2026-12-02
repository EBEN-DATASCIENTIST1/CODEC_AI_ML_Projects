# Customer Service Chatbot

## Project Overview

This project focuses on developing a machine learning-based Customer Service Chatbot that understands basic customer queries and provides appropriate responses.

The chatbot uses Natural Language Processing (NLP) techniques to identify the intent behind a customer's message and select a suitable response.

It handles common customer service requests such as greetings, order tracking, shipping information, returns, refunds, payment issues, support requests, and goodbyes.

## Objectives

- Build an intent-based customer service chatbot.
- Apply Natural Language Processing techniques.
- Convert text messages into numerical features using TF-IDF.
- Train a Logistic Regression classification model.
- Predict customer intents and generate appropriate responses.
- Save and reload the trained model for future use.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF Vectorizer
- Logistic Regression
- Joblib
- Jupyter Notebook

## Dataset

A custom JSON dataset (`intents.json`) was created for training the chatbot.

The dataset contains 80 example text patterns distributed across 8 intent categories:

1. Greeting
2. Order Status
3. Shipping
4. Returns
5. Refund
6. Payment
7. Support
8. Goodbye

Each intent contains example customer messages and predefined chatbot responses.

## Project Workflow

### 1. Dataset Preparation

Created a JSON dataset containing customer messages, intent labels, and predefined responses.

### 2. Feature Extraction

Used TF-IDF (Term Frequency-Inverse Document Frequency) to convert customer messages into numerical feature vectors.

### 3. Model Training

Trained a Logistic Regression classifier to identify the intent associated with each customer message.

### 4. Intent Prediction

The model predicts the most likely intent and calculates its confidence score.

### 5. Response Generation

The chatbot selects a predefined response corresponding to the predicted intent. A confidence threshold of 0.15 is used to handle low-confidence predictions.

### 6. Interactive Chatbot

Implemented an interactive conversation loop that allows users to communicate with the chatbot.

### 7. Model Saving

Saved the trained model and preprocessing components using Joblib.

## Example Interaction

```text
Customer Service Chatbot
Type 'exit' to end the conversation.

You: Hello there!
Chatbot: Welcome! What can I assist you with?

You: Where is my package?
Chatbot: You can track your order using your tracking number.

You: Goodbye!
Chatbot: Thank you for contacting us. See you again!
```

## Model Verification

The saved model components were successfully loaded and tested.

Example:

```text
Customer: Where is my package?
Predicted intent: order_status

Saved chatbot components loaded successfully!
```

## Project Structure

```text
06_Customer_Service_Chatbot/
│
├── customer_service_chatbot.ipynb
│
├── data/
│   └── intents.json
│
├── models/
│   ├── chatbot_model.pkl
│   ├── tfidf_vectorizer.pkl
│   └── label_encoder.pkl
│
└── README.md
```

## Limitations

- The chatbot uses a relatively small, manually created dataset.
- It supports only eight predefined intent categories.
- It uses predefined responses instead of generating original answers.
- Some similar customer messages may be classified incorrectly.
- It is a basic intent-based chatbot, not a large language model or production-ready customer service system.

## Future Improvements

- Expand the training dataset with more customer messages.
- Improve intent classification accuracy.
- Add more customer service categories.
- Integrate a database to retrieve real order information.
- Develop a web-based chatbot interface using Streamlit or Flask.
- Explore advanced NLP and deep learning models.

## Conclusion

This project demonstrates how machine learning and Natural Language Processing can be applied to automate basic customer service interactions.

By combining TF-IDF feature extraction with Logistic Regression, the chatbot can classify customer messages into predefined intent categories and provide relevant responses.

The project provides practical experience in text classification, model training, interactive application development, and model persistence using Joblib.
