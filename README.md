# FUTURE_ML_02
# Support Ticket Classification System

## Project Overview

This project focuses on automating customer support ticket classification using Natural Language Processing (NLP) and Machine Learning. The system analyzes ticket descriptions and classifies them into predefined categories, helping support teams reduce manual effort and improve response efficiency.

## Objectives

* Classify customer support tickets into categories.
* Apply NLP techniques for text preprocessing.
* Convert text data into numerical features using TF-IDF.
* Train and evaluate a machine learning model.
* Generate insights that can improve support operations.

## Tools & Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NLTK
* Scikit-learn
* Matplotlib

## Dataset Information

The dataset contains 8,469 customer support tickets with information such as:

* Ticket Type
* Ticket Subject
* Ticket Description
* Ticket Status
* Customer Satisfaction Rating
* Response and Resolution Times

## Methodology

### 1. Data Preprocessing

* Converted text to lowercase
* Removed punctuation and special characters
* Removed stopwords using NLTK

### 2. Feature Extraction

* Applied TF-IDF Vectorization
* Generated 5,000 text features

### 3. Model Building

* Split data into training and testing sets
* Trained a Logistic Regression classifier

### 4. Model Evaluation

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix

## Results

* Total Records: 8,469
* Training Records: 6,775
* Testing Records: 1,694
* Features Generated: 5,000
* Model Used: Logistic Regression
* Accuracy Achieved: 20%

## Ticket Categories

* Billing Inquiry
* Cancellation Request
* Product Inquiry
* Refund Request
* Technical Issue

## Business Impact

This system can help organizations:

* Automatically route support tickets
* Reduce manual sorting efforts
* Improve response times
* Enhance customer support efficiency

## Project Deliverables

* Jupyter Notebook (.ipynb)
* Dataset (.csv)
* Confusion Matrix
* Ticket Distribution Visualization
