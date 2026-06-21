README

							Tehran Real Estate Feature-Based Classification: A Machine Learning Approach

Author: Fereshteh Zahra Hossain  
Owner of dataset:  Dr. Amirali Ghafourian Ghahraman

Objective: To develop a robust machine learning model for predicting property availability (whether a property is "Available" or "Not Available") based on a set of features in the Tehran real estate market.

1) Project Overview

This repository contains the complete code and analysis for my machine learning final project. The project focuses on building and comparing several classification algorithms to predict the availability of properties in Tehran. The goal was to move beyond simple price prediction and delve into the challenging realm of predicting a binary property status using various property characteristics.

The project demonstrates a full machine learning pipeline, from data cleaning and exploratory data analysis to the implementation of multiple models and their rigorous evaluation.

2) Key Skills & Technologies

This project showcases the following skills and technologies:

- Programming Language: Python
- Libraries:
    - Data Manipulation & Analysis: `pandas`, `numpy`
    - Data Visualization: `matplotlib`, `seaborn`
    - Machine Learning & Preprocessing:`scikit-learn` (for `train_test_split`, `StandardScaler`, `LabelEncoder`, `GridSearchCV`), `imblearn` (for handling class imbalance with `SMOTE` and 					`SMOTETomek`)

- Machine Learning Concepts:
    - Supervised Learning (Classification)
    - Data Preprocessing (Imputation, Encoding, Scaling)
    - Handling Imbalanced Datasets
    - Model Training, Tuning, and Evaluation
    - Understanding and interpreting key classification metrics (Precision, Recall, F1-score, Accuracy, Confusion Matrix)

3) Project Structure & Methodology

The project is structured as a sequential Jupyter Notebook, ensuring a logical and transparent workflow:

a.  Import Necessary Libraries: All required libraries are imported at the start.
b.  Exploratory Data Analysis (EDA):
    - Goal: To understand the dataset's structure, distribution, and potential issues.
    - Actions Taken:
        - Inspected basic information (`.info()`) and summary statistics (`.describe()`).
        - Identified and visualized the distribution of the target variable, `Availability`.
        - Analyzed unique values across all features to identify constant columns.
        - Visualized numerical feature distributions using histograms.
    - Key Takeaways: The dataset contains missing values in the 'Address' column and a slightly imbalanced target variable.

c.  Data Preprocessing Pipeline:
    - Imputation: Missing values in the 'Address' column were filled using the most frequent value (mode).
    - Encoding: Categorical variables (including 'Address' and boolean features) were label-encoded into numerical values.
    - Feature-Target Split: The dataset was split into features (`X`) and target (`y`).
    - Train-Test Split: The data was split into training and testing sets (70/30 split) while maintaining class proportions (`stratify=y`).
    - Feature Scaling: All numerical features were standardized using `StandardScaler` to ensure they are on a similar scale, which is crucial for distance-based algorithms like KNN.

d.  Model Implementation & Evaluation:

    - Custom KNN Implementation:
        - A custom K-Nearest Neighbors (KNN) classifier was built from scratch to gain a deep understanding of the algorithm.
        - Tuning: Iterated over `k` values from 1 to 15 to find the best k based on "Recall" for the positive class ('Available').
        - Model Chosen: KNN with `k=14` demonstrated the highest recall.
        - Interpretation: Recall was prioritized to minimize false negatives (properties that are available but are predicted as not available). A high recall is critical for use cases 			  like a real estate app that should not miss potential properties for a user.

    - Random Forest:
        - A Random Forest classifier was trained.
        - Tuning: `GridSearchCV` was used to find optimal hyperparameters (`max_depth`, `min_samples_split`, `n_estimators`).
        - Performance: A robust ensemble method providing a good balance between precision and recall.

    - Bagging with KNN:
        - A Bagging (Bootstrap Aggregating) classifier was used with KNN as the base estimator.
        - Purpose: To reduce the variance and increase the stability of the KNN model.

    - AdaBoost:
        - An AdaBoost classifier was trained.
        - Tuning: `GridSearchCV` was used to find the best learning rate and number of estimators.
        - Performance: Achieved the highest recall among all models.

e.  Model Comparison & Conclusion:
    - All models were compared based on their "Recall" score for the positive class.
    - The results were presented in a DataFrame and a line plot for easy visualization and comparison.
    - Summary: AdaBoost outperformed other models in terms of recall, making it the preferred choice for this specific problem where minimizing false negatives is crucial.

4) Real-World Applications & Why It Matters

This project aims to replicate a common problem in the real estate industry. The developed models can serve as a foundational component for:

- Real Estate Recommendation Systems: If a client is looking for available properties, a model with high recall ensures they don't miss suitable options. These recommendations can be integrated into online real estate platforms like Zillow or specific agency CRMs.
- Market Analysis Tools: Real estate agents and analysts can use such models to quickly filter through large databases of properties, identify "Available" units, and understand the key features that contribute to a property's status, informing their market strategies.
- Lead Prioritization: For sales teams, immediately identifying properties that are currently available for sale is critical. A classifier can help in filtering and prioritizing leads.

The skills demonstrated in this project are transferable to various other domains, such as:
- E-commerce: Product availability prediction.
- Inventory Management: Predicting stockout events.
- Healthcare: Patient readmission or treatment adherence prediction.

5) Results Summary

| Model Name     | Recall (for 'Available' Class) |
|----------------|--------------------------------|
| **AdaBoost**   | **0.7691**                     |
| Custom KNN     | 0.7193                         |
| Bagging KNN    | 0.6943                         |
| Random Forest  | 0.6628                         |

Conclusion: The AdaBoost model was the most effective in correctly identifying properties that are "Available," making it the optimal choice for this use case where the cost of a false negative is high.

6) How to Use This Repository

1.  Clone the repository.
2.  Ensure you have Python installed along with the required libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `imbalanced-learn`).
3.  The dataset (`House.csv`) is expected to be in the same directory as the notebook.
4.  Run the Jupyter Notebook `ML Project (Tehran Real Estate Feature-Based Classification)-Fereshteh Zahra Hossain.ipynb`.

License: Open for educational use only.