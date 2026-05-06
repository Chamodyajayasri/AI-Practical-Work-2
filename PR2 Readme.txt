# AI Practical Work 2: Diabetes Prediction Analysis

This repository contains the second practical assignment for the Machine Learning course. The project involves a complete data science pipeline—from pre-processing and exploratory data analysis to unsupervised clustering and supervised classification—using the **Orange Data Mining** tool.

## 📂 Project Structure

*   `diabetes.csv`: The primary dataset containing diagnostic measurements for 768 patients.
*   `assignment.ows`: The complete Orange tool workflow file including all pre-processing, visualization, and modeling widgets.

## 🛠️ Tools Used
*   **Orange Data Mining Tool**: For visual programming and model evaluation.
*   **Pima Indians Diabetes Dataset**: Sourced from the UCI Machine Learning Repository.

## 📋 Project Overview

### 1. Data Pre-processing & EDA
*   **Imputation**: Addressed hidden missing values (zero values in BMI, Glucose, etc.) using Average/Most Frequent imputation.
*   **Normalization**: Standardized all features to a mean of 0 and standard deviation of 1.
*   **Visualization**: Explored class separability using Scatter Plots (Glucose vs. BMI) and distribution analysis.

### 2. Unsupervised Learning (Clustering)
*   **Hierarchical Clustering**: Conducted experiments using Ward linkage and Euclidean distance to observe natural data groupings.
*   **K-Means Clustering**: Evaluated cluster quality using Silhouette coefficients for $k$ values 2 through 6. Identified $k=2$ as the most mathematically representative structure.

### 3. Supervised Learning (Classification)
The dataset was split into **70% Training** and **30% Testing** sets. Three algorithms were evaluated:
*   **Artificial Neural Network (ANN)**: Tested with varying hidden layer sizes.
*   **Random Forest**: Evaluated with different tree counts (10, 100, 500).
*   **Support Vector Machine (SVM)**: Tested using RBF, Linear, and Polynomial kernels.

**Final Result**: The **Random Forest** model achieved the highest Classification Accuracy (**76.1%**) on the unseen test data.

## 🚀 How to Use
1.  Download and install [Orange Data Mining](https://orangedatamining.com/).
2.  Clone this repository.
3.  Open `assignment.ows` in Orange.
4.  Ensure the `File` widget is pointing to the `diabetes.csv` in the same folder.

