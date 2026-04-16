# 🍽️ Cognifyz Technologies ML Internship

This repository contains my work completed during the **Machine Learning Internship at Cognifyz Technologies**, where I worked on a real-world restaurant dataset to solve multiple business problems using data science and machine learning techniques.

The project demonstrates an end-to-end machine learning pipeline including data preprocessing, feature engineering, model building, evaluation, and intelligent system design.

---

## 🚀 Project Overview

The goal of this project is to apply machine learning techniques to solve real-world problems in the restaurant domain. The key objectives include:

- Predicting restaurant ratings  
- Recommending similar restaurants  
- Classifying cuisines  
- Performing location-based analysis  

---

## 📌 Tasks and Implementation

---

## ⭐ 1. Restaurant Rating Prediction

### 📖 Problem
Predict the **aggregate rating** of a restaurant based on its features.

### 🧠 Theory
- This is a **Supervised Learning (Regression)** problem  
- The target variable is continuous (rating)  
- The goal is to minimize prediction error  

### ⚙️ Model Used
- **XGBoost Regressor**
  - Gradient boosting algorithm  
  - Handles non-linear relationships  
  - Provides high performance  

### 🔧 Workflow
- Data Cleaning → Feature Selection → Encoding → Train-Test Split → Model Training (XGBoost) → Evaluation

### 📊 Evaluation Metrics
- Mean Absolute Error (MAE)  
- Mean Squared Error (MSE)  
- R² Score  

### 🎯 Outcome
- Successfully predicted restaurant ratings  
- Identified key factors influencing ratings  

---

## 🍽️ 2. Restaurant Recommendation System

### 📖 Problem
Recommend similar restaurants based on content features.

### 🧠 Theory
- Based on **Content-Based Filtering**
- Uses item features instead of user behavior  
- Recommends items similar to the selected item  

### ⚙️ Techniques Used
- Natural Language Processing (NLP)  
- TF-IDF Vectorization  
- Cosine Similarity  

### 📌 Key Concepts
- **TF-IDF** converts text into numerical vectors  
- **Cosine Similarity** measures similarity between vectors  
- Higher similarity score → more similar restaurants  

### 🔧 Workflow
- Data Cleaning → Cuisine Processing → Combined Feature Creation → TF-IDF Vectorization → Cosine Similarity → Recommendation Generation

### 🎯 Outcome
- Built a system that recommends restaurants based on:
  - Cuisine  
  - Cost  
  - Rating  
  - City  
- Provides personalized recommendations  

---

## 🧠 3. Cuisine Classification

### 📖 Problem
Classify restaurants into cuisine categories.

### 🧠 Theory
- This is a **Supervised Learning (Classification)** problem  
- The model learns patterns from labeled data  
- Used for categorization and organization  

### ⚙️ Model Used
- **Random Forest Classifier**
  - Ensemble learning technique  
  - Combines multiple decision trees  
  - Reduces overfitting  

### 🔧 Workflow
- Data Cleaning → Label Creation → Encoding → Train-Test Split → Model Training (Random Forest) → Evaluation

### 📊 Evaluation Metrics
- Accuracy  
- Confusion Matrix  
- Precision & Recall  

### 🎯 Outcome
- Successfully classified cuisines  
- Improved data structure and usability  

---

## 📍 4. Location-Based Analysis

### 📖 Problem
Analyze restaurant trends across different locations.

### 🧠 Theory
- Based on **Exploratory Data Analysis (EDA)**  
- Helps discover patterns and relationships in data  

### 🔧 Workflow
- Data Cleaning → Visualization → Insights Extraction

### 📊 Analysis Performed
- Average cost comparison across cities  
- Rating distribution  
- Most popular cuisines  
- Restaurant density  

### 🎯 Outcome
- Identified key trends across locations  
- Provided valuable business insights  

---

## 🛠️ Technologies Used

- Python 🐍  
- Pandas & NumPy  
- Scikit-learn  
- XGBoost  
- Natural Language Processing (NLP)  
- TF-IDF Vectorizer  
- Cosine Similarity  
- Matplotlib / Seaborn  

---

## 📊 Key Learnings

- Handling real-world datasets  
- Feature engineering techniques  
- Building recommendation systems using NLP  
- Applying regression and classification models  
- Extracting insights using visualization  

---

## 🎯 Conclusion

This project demonstrates how machine learning can be effectively applied in the restaurant domain for:

- Rating prediction  
- Personalized recommendations  
- Cuisine classification  
- Location-based insights  

It highlights the practical use of ML techniques in solving real-world business problems.

---

## 👨‍💻 Author

**Burhanuddin Husain**  
Machine Learning Intern @ Cognifyz Technologies  

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!
