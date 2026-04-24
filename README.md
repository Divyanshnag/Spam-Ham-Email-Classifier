# Spam / Ham Email Classifier

An NLP-based binary classifier that distinguishes spam emails from legitimate (ham) emails.

## Problem Statement
Spam emails waste time and pose security risks. This model automatically filters spam using natural language processing and machine learning.

## Approach
- Text preprocessing: lowercasing, stopword removal, stemming
- Feature extraction using TF-IDF Vectorizer
- Naive Bayes / Logistic Regression classifier
- Evaluation using accuracy, precision, recall

## Tech Stack
- Python
- NLTK
- Scikit-learn (TF-IDF, Naive Bayes)
- Pandas, NumPy
- Streamlit (for deployment)

## How to Run
```bash
pip install pandas numpy scikit-learn nltk streamlit jupyter
jupyter notebook spam_and_ham_prediction.ipynb
```

## Features
- Classifies any input email text as Spam or Ham
- Achieved high precision to avoid flagging legitimate emails

## Author
**Divyansh Nag** | [GitHub](https://github.com/Divyanshnag) | dnag9936@gmail.com
