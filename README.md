# 🌲 Forest Cover Type Prediction

## 📌 Project Overview
This Machine Learning project predicts forest cover types using environmental and geographical features.

The objective is to classify forest areas into seven different cover types using machine learning algorithms.

## 📊 Dataset Information
- Dataset: Forest.csv
- Total Records: 15,120
- Total Features: 56
- Target Classes: 7
- Missing Values: None
- Target classes are balanced.

## 🛠️ Technologies Used
- Python
- Pandas
- Machine Learning
- Jupyter Notebook

## ⚙️ Machine Learning Models
Three classification algorithms were evaluated:

1. Decision Tree Classifier
2. Random Forest Classifier
3. Extra Trees Classifier

## 📈 Model Performance

**Best Performing Model: Extra Trees Classifier**

**Accuracy: 86.7%**

The model performance was evaluated using:
- Classification Report
- Confusion Matrix
- Feature Importance Analysis

## 🔍 Key Findings
- The dataset contained no missing values.
- Target classes were balanced.
- Extra Trees Classifier achieved the highest accuracy of 86.7%.
- Feature importance analysis identified Elevation and Horizontal Distance to Roadways among the important features.

## 📁 Project Files
- `forest type cover pred (1).ipynb` – Jupyter Notebook containing the complete analysis and model implementation.
- `Forest.csv` – Dataset used for model training and evaluation.

## 🏁 Conclusion
The Extra Trees Classifier achieved 86.7% accuracy in predicting forest cover types across seven classes. Based on the evaluated models, it was the best-performing model in this project.
