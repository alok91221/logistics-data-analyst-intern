# Logistics Delivery Performance and Delay Prediction

## Project Overview

This project analyzes logistics delivery performance using a dataset containing **25,000 delivery records** and **15 variables**. The analysis focuses on identifying factors that influence delivery delays and building machine learning models to predict whether a delivery will be delayed.

The project covers data preprocessing, exploratory data analysis, data visualization, predictive modeling, and feature importance analysis.

---

## Project Objectives

- Assess the quality of the logistics dataset
- Analyze delivery performance across regions, delivery partners, vehicle types, weather conditions, delivery modes, and package types
- Identify major factors associated with delivery delays
- Prepare data for machine learning
- Build classification models to predict delivery delays
- Compare Logistic Regression and Random Forest models
- Identify the most important features influencing delivery delays

---

## Dataset

- **Total Records:** 25,000
- **Total Variables:** 15
- **Target Variable:** `delayed`

### Target Distribution

| Delivery Status | Records | Percentage |
|---|---:|---:|
| Not Delayed | 18,331 | 73.32% |
| Delayed | 6,669 | 26.68% |

---

# Project Workflow

## Week 1: Project Understanding and Initial Exploration

- Understanding the logistics dataset
- Exploring dataset structure
- Identifying variables and their data types
- Performing initial exploratory analysis

## Week 2: Data Collection, Cleaning and Preprocessing

- Checked data quality
- Identified missing values and duplicate records
- Converted timestamp-like delivery and expected time values into numerical hour values
- Prepared the dataset for further analysis

### Key Findings

- The dataset contains **25,000 delivery records**
- No missing values were identified
- No duplicate rows were identified
- Delivery time and expected time columns were successfully converted into numerical hour values

---

## Week 3: Exploratory Data Analysis and Visualization

The project analyzed delivery performance across multiple business dimensions.

### Key Analysis Areas

- Delivery performance by region
- Delivery performance by delivery partner
- Delivery performance by vehicle type
- Delivery delays by weather condition
- Delivery delays by delivery partner
- Delivery delays by vehicle type
- Delivery delays by delivery mode
- Delivery delays by package type
- Delivery delays by region

### Key Business Insights

- **Stormy weather** had the highest delivery delay rate at **41.45%**
- **Rainy weather** also showed a high delay rate of **37.35%**
- **Express delivery** had the highest delay rate at **73.78%**
- **Same-day delivery** had a delay rate of **32.54%**
- **Standard delivery** showed a **0% delay rate**
- **Xpressbees** had the highest delivery partner delay rate at **28.27%**
- **Delhivery** had the lowest delivery partner delay rate at **24.80%**
- Delay rates across vehicle types were relatively similar
- **Central region** had the highest delay rate at **27.25%**
- **East region** had the lowest delay rate at **25.80%**

---

# Week 4: Predictive Modeling

## Feature Engineering

- Selected **10 input features**
- Applied one-hot encoding to categorical variables
- Created a processed feature matrix with **43 features**

### Train-Test Split

- **Training Data:** 20,000 records
- **Testing Data:** 5,000 records
- Target distribution was maintained using stratified sampling

---

## Model 1: Logistic Regression

**Accuracy: 88.80%**

The Logistic Regression model performed strongly and achieved particularly high recall for delayed deliveries.

| Metric | Not Delayed | Delayed |
|---|---:|---:|
| Precision | 0.98 | 0.72 |
| Recall | 0.86 | 0.96 |
| F1-Score | 0.92 | 0.82 |

---

## Model 2: Random Forest

**Accuracy: 89.50%**

The Random Forest model achieved the highest overall accuracy and provided a more balanced performance across both delivery classes.

| Metric | Not Delayed | Delayed |
|---|---:|---:|
| Precision | 0.93 | 0.80 |
| Recall | 0.93 | 0.81 |
| F1-Score | 0.93 | 0.80 |

---

# Model Comparison

| Model | Accuracy |
|---|---:|
| Logistic Regression | 88.80% |
| Random Forest | 89.50% |

**Best Model: Random Forest**

Random Forest was selected as the better overall model because it achieved higher accuracy and more balanced performance.

---

# Top Features Influencing Delivery Delays

The most important features identified by the Random Forest model were:

1. Expected Time Hours
2. Express Delivery Mode
3. Delivery Cost
4. Distance in Kilometers
5. Standard Delivery Mode
6. Two-Day Delivery Mode
7. Package Weight
8. Same-Day Delivery Mode
9. Stormy Weather

---

# Key Conclusion

The analysis shows that **delivery mode, expected delivery time, delivery cost, distance, package weight, and weather conditions** are major factors influencing delivery delays.

The Random Forest model achieved an accuracy of **89.50%** and can be used as a predictive model for identifying potentially delayed deliveries. These insights can help logistics companies improve delivery planning, allocate resources efficiently, and reduce operational delays.

---

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Project File

- `Logistics_Delivery_Performance_and_Delay_Prediction.ipynb`

---

## Author

**Alok Ranjan**

Logistics Data Analyst Internship Project
