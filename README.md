# Credit Card Fraud Detection Using Machine Learning

This repository contains an implementation of various Machine Learning algorithms to detect credit card fraud. The goal is to compare the performance of different models on the Credit Card Fraud Detection dataset.

## Dataset

The dataset used is `creditcard.csv`, which can be downloaded from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud). It contains transactions made by credit cards in September 2013 by European cardholders. It presents transactions that occurred in two days, where we have 492 frauds out of 284,807 transactions. The dataset is highly unbalanced, the positive class (frauds) account for 0.172% of all transactions.

## Algorithms Implemented

The following algorithms have been implemented and analyzed in separate Jupyter Notebooks:

1.  **Logistic Regression**: `Credit Card Fraud Detection - Logistic Regression.ipynb`
2.  **Decision Tree Classifier**: `Credit Card Fraud Detection - Decision Tree.ipynb`
3.  **K-Nearest Neighbors (KNN)**: `Credit Card Fraud Detection - K-Nearest Neighbor.ipynb`
4.  **Support Vector Machines (SVM)**: `Credit Card Fraud Detection - Support Vector Machines.ipynb`

## Dependencies

To run the notebooks, you need the following Python libraries:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter

## Setup and Usage

1.  Download the dataset:
    - Visit the dataset page on [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).
    - Download `creditcard.csv`.
    - Place the `creditcard.csv` file in the root directory of this project.
2.  Install the required packages:
    ```bash
    pip install -r requirements.txt
    ```
3.  Launch Jupyter Notebook:
    ```bash
    jupyter notebook
    ```
4.  Open any of the `.ipynb` files to explore the analysis and models.

## Results

Each notebook contains the training, testing, and evaluation of the respective model. Metrics such as accuracy, confusion matrix, and classification reports are used to evaluate performance, with a focus on handling the imbalanced nature of the dataset (e.g., using undersampling in some approaches).
