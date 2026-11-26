AI-Based Phishing and Spam Email Detection System

1. Project Description

This project uses Machine Learning to classify email messages into two categories:

- Legitimate — normal email messages.
- Spam/Phishing — unwanted or suspicious email messages.

The goal is to demonstrate how artificial intelligence can help identify suspicious emails and support cybersecurity protection.

2. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TF-IDF

3. Machine Learning Models

Two machine learning algorithms were implemented:

1. Logistic Regression
2. Multinomial Naive Bayes
   

4. Model Results

Logistic Regression
- Accuracy: **98.36%**

Multinomial Naive Bayes
- Accuracy: **96.83%**

Best Model

Logistic Regression achieved the best accuracy and was selected as the primary model for the email detection demonstration..

5. Features

- Email text preprocessing
- TF-IDF text vectorization
- Machine Learning classification
- Model comparison
- Confusion matrix analysis
- Feature importance analysis
- Adversarial text testing
- Interactive email classification demo

6. Limitations

The dataset contains legitimate and unwanted email messages, including spam and potentially phishing-related content.

The model does not distinguish phishing from ordinary spam as separate classes. Its predictions should not be treated as a guarantee that an email is safe or malicious.

7. Project Structure

AI-Phishing-Spam-Detection/
│
├── AI_Phishing_Spam_Detection.ipynb
└── README.md


8. Conclusion

The project demonstrates how machine learning can be applied to email security.

Logistic Regression performed better than Naive Bayes on the selected test dataset.

9. Dataset

The project uses the Phishing Email Dataset from Kaggle.

Source:Phishing Email Dataset (https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset)

The dataset contains email messages labeled into two categories:

0 — Legitimate emails
1 — Spam / unwanted emails (may include phishing)

The dataset was cleaned and preprocessed before model training.
