# Spotify Music Analysis – Machine Learning Capstone Project

## Students
- Mai Yasser
- Nada Hagag

## Course
Machine Learning

## Project Overview
This project applies three machine learning techniques to the Spotify Tracks Dataset:

1. **Regression:** Predicting track popularity using Linear Regression.
2. **Classification:** Predicting explicit content using a Decision Tree Classifier.
3. **Clustering:** Grouping music tracks using K-Means.

## Dataset Description
- Original dataset: 114,000 rows and 21 columns.
- Cleaned dataset: 113,550 rows and 20 columns.
- Dataset file: `dataset.csv`

## Dataset Source
[Spotify Tracks Dataset – Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)

## Data Preprocessing
- Checked missing values and duplicates.
- Removed duplicate records.
- Removed unnecessary columns.
- Encoded categorical features.
- Applied feature scaling.
- Split supervised data into training and testing sets.

## Models and Results

### 1. Regression – Linear Regression
- MSE: 376.9033
- RMSE: 19.4140
- R² Score: 0.2463

### 2. Classification – Decision Tree
- Accuracy: 91.98%
- Class 0 Precision: 0.93
- Class 0 Recall: 0.99
- Class 1 Precision: 0.59
- Class 1 Recall: 0.21

### 3. Clustering – K-Means
- Number of clusters: 7
- Silhouette Score: 0.1769

## Project Structure
```text
ML-Capstone-Project/
├── data/
├── notebooks/
├── results/
├── README.md
└── project_report.pdf
```

## Tools and Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Google Colab Notebook
[Open Project Notebook](https://colab.research.google.com/drive/1T1MFB4va077c8ogt1YvZY2SOCaDAizW0?usp=sharing
