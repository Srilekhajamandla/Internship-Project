## Gender Prediction Project | Excel • Statistics • Machine Learning Logic

This project predicts gender based solely on the last letter of a name, using a complete workflow built with Excel, statistical analysis, and machine-learning style logic.

The goal of this project is to demonstrate how simple linguistic features and probability-based modeling can produce strong classification accuracy without using traditional ML libraries.

All project details, logic, and results are documented in the PowerPoint included in this folder. 
genderprediction ppt

### 📘 Project Overview

- Dataset contains 3000 names with corresponding gender labels.

- Extracted the last letter of each name using Excel’s RIGHT() function.

- Performed a stratified 70:30 train–validation split to maintain the same female–male ratio in both datasets (to avoid sampling bias).

- Built a pivot table model to calculate gender probabilities based on last letters.

- Used VLOOKUP() to predict gender for validation data.

- Final predictions were evaluated using standard ML metrics.

## 🛠️ Excel Techniques Used
#### 1️⃣ Feature Engineering

- Created a new column:

      Last Letter = RIGHT(Name,1)

#### 2️⃣ Dataset Splitting

- 70% Training data

- 30% Validation data

- Maintained gender ratio across both splits.

#### 3️⃣ Model Building (Pivot-table-based ML Logic)

- Constructed a pivot table from the training dataset:

- Count of Male & Female by last letter

- Probability of each gender for each last letter

#### 4️⃣ Prediction

- Used:

          VLOOKUP(last_letter, pivot_table, column, FALSE)

- Compared predicted vs actual gender using:

          IF(predicted = actual, TRUE, FALSE)

#### 5️⃣ Model Evaluation Metrics

- From your validation dataset:

       Metric	Female	Male
       Precision	79.35%	87.86%
       Recall	89.32%	76.65%
       F1-Score	83.97%	81.79%
       Overall Accuracy: 82.78%


### 🎯 Key Insights

- High recall for females → model identifies female names more consistently.

- Higher precision for males → male predictions are more reliable when predicted.

- Balanced F1-scores show stable performance for both classes.

- An accuracy of ~83% proves that even simple features like last letter can carry strong predictive power.

- Useful demonstration of linguistic pattern analysis without traditional ML algorithms.

## 📁 Files Included

- Gender_Prediction_Project.pptx — Full project explanation and visualization

- README.md — Documentation and project summary

## 🌱 Future Enhancements

- Build the same model using Python (e.g., Naive Bayes, Logistic Regression).

- Add more features:

- Name length

- Vowel count

- Phonetic encoding

- Compare Excel vs ML-model performance.

- Deploy an interactive gender-prediction UI.

## ⭐ Why This Project Stands Out

- Demonstrates how Excel can be used for machine learning-style predictions.

- No code required — pure logic, probability modeling, and Excel functions.

- Great showcase of data analysis, feature engineering, probability-based modeling, and evaluation metrics.
