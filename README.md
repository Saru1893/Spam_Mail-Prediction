# Spam Email Prediction using Machine Learning

A machine learning project that classifies emails/messages as **Spam** or **Ham (Not Spam)** using Natural Language Processing (NLP) techniques and a Logistic Regression classifier.

## Project Overview

Spam emails are unwanted messages that often contain advertisements, phishing attempts, or fraudulent content. This project builds a classification model that can automatically identify whether a message is spam or legitimate.

The text data is converted into numerical features using **TF-IDF Vectorization**, and a **Logistic Regression** model is trained to perform binary classification.

---

## Features

* Data preprocessing and cleaning
* Handling missing values
* Label encoding (Spam/Ham)
* Text feature extraction using TF-IDF
* Model training using Logistic Regression
* Accuracy evaluation
* Prediction on custom input messages

---

## Dataset

The dataset contains two columns:

| Column   | Description    |
| -------- | -------------- |
| Category | Spam or Ham    |
| Message  | Email/SMS text |

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Google Colab

---

## Project Workflow

1. Load the dataset.
2. Handle missing values.
3. Convert text labels into numerical values.
4. Split the dataset into training and testing sets.
5. Convert text into TF-IDF feature vectors.
6. Train the Logistic Regression model.
7. Evaluate the model using accuracy.
8. Predict whether new messages are Spam or Ham.

---

## Machine Learning Pipeline

```text
Dataset
   ↓
Data Cleaning
   ↓
Label Encoding
   ↓
Train-Test Split
   ↓
TF-IDF Vectorization
   ↓
Logistic Regression
   ↓
Prediction
```

---

## Model Performance

**Algorithm Used:** Logistic Regression

**Evaluation Metric:** Accuracy Score

**Training Accuracy:** 0.9676912721561588

**Testing Accuracy:** 0.9668161434977578

---

## Example Prediction

Input:

```
Congratulations! You have won a free lottery. Claim your prize now.
```

Output:

```
Spam
```

Input:

```
Hi, are we meeting tomorrow at 10 AM?
```

Output:

```
Ham
```

---

## Project Structure

```
Spam-Email-Prediction/
│
├── Spam_Email_Prediction.ipynb
├── mail_data.csv
├── README.md
```

---

## What I Learned

While working on this project, I learned:

* Text preprocessing for machine learning
* TF-IDF feature extraction
* Binary classification using Logistic Regression
* Model evaluation using train-test split and accuracy score
* Building an end-to-end machine learning pipeline

---


## Author

**Sarath Pandranki**

Final Year B.Tech (Computer Science & Engineering)

IIT (ISM) Dhanbad
