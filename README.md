# **BREAST CANCER CLASSIFICATION USING GAUSSIAN NAIVE BAYES**

## **Introduction:**

This project implements a Gaussian Naive Bayes classifier on the Breast Cancer Wisconsin dataset from sklearn.datasets.
The objective is to build a simple and effective machine learning model that classifies tumors as malignant or benign using numerical diagnostic features.

## **Project Workflow:**

- Load and inspect the dataset
- Prepare the data for modeling
- Split the dataset into training and testing sets
- Train a Gaussian Naive Bayes classifier
- Evaluate the model using accuracy, confusion matrix, and classification report
- Visualize a 2D decision boundary using selected features

## **Dataset Overview:**

- Dataset Source: sklearn.datasets.load_breast_cancer()
- Total Samples: 569
- Features: 30 continuous numerical attributes
- Target Classes:
    0 → Malignant
    1 → Benign

## **Model Used:**

- Gaussian Naive Bayes (GaussianNB)
- Works well with continuous numerical features and Assumes features follow a normal distribution
- Fast and efficient baseline classifier

## **Model Evaluation:**

The model is evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-score)

A 2D decision boundary visualization is also included using two selected features to illustrate class separation.

## **How to Run the Project:**

1. Install Dependencies
pip install numpy pandas matplotlib scikit-learn
2. Run the Notebook
Open the Jupyter Notebook
Then run the file:
Breast_Cancer_Classification.ipynb

## **Conclusion:**

Gaussian Naive Bayes achieved strong performance on the Breast Cancer dataset, providing a reliable baseline model for tumor classification.
The evaluation metrics indicate that the model effectively distinguishes between malignant and benign tumors with minimal preprocessing.

## **Project Type:**

Mini Project – suitable for practice, academic submission.
