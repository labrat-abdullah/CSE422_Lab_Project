# CSE422 Final Project: Tree Sterility Prediction

## Overview

This project analyzes a dataset related to tree sterility using machine learning techniques. The goal is to predict whether a tree is sterile based on various physiological features. The analysis includes data preprocessing, exploratory data analysis (EDA), clustering, and classification model evaluation.

## Dataset

- **Source**: Tree Sterility Dataset (`Tree_Sterility_Dataset.csv`)
- **Target Variable**: `Sterile` (binary classification: sterile or not)
- **Features**:
  - `Light_ISF`: Light-induced stress factor
  - `AMF`: Arbuscular mycorrhizal fungi
  - `EMF`: Ectomycorrhizal fungi
  - `Phenolics`: Phenolic compounds
  - `Lignin`: Lignin content
  - `NSC`: Non-structural carbohydrates

## Methodology

1. **Data Preprocessing**:
   - Handling missing values using mean imputation
   - Feature scaling with StandardScaler
   - Label encoding for the target variable

2. **Exploratory Data Analysis (EDA)**:
   - Target distribution visualization
   - Feature distributions (histograms)
   - Correlation matrix heatmap
   - K-Means clustering with PCA visualization

3. **Machine Learning Models**:
   - K-Nearest Neighbors (KNN)
   - Decision Tree Classifier
   - Logistic Regression
   - Multi-Layer Perceptron (Neural Network)

4. **Model Evaluation**:
   - Accuracy scores
   - Confusion matrices
   - ROC curves and AUC values
   - Comparative bar plot of accuracies

## Requirements

- Python 3.x
- Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn

Install dependencies using:

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

## How to Run

1. Ensure the dataset file `Tree_Sterility_Dataset.csv` is in the `/content/` directory (or update the `file_path` variable).
2. Open the notebook `CSE422_FINAL_PROJECT.ipynb` in Jupyter Notebook or JupyterLab.
3. Run all cells in sequence to execute the analysis and generate visualizations.

## Results

The notebook generates several figures:

- Figure 1: Target Distribution
- Figure 2: Feature Distributions
- Figure 3: Correlation Matrix
- Figure 4: K-Means Clustering (PCA Reduced)
- Figure 5: Confusion Matrices for each model
- Figure 6: ROC Curve Comparison
- Figure 7: Model Accuracy Comparison

Model performances are evaluated and compared, with accuracies and AUC scores displayed.

## Author

[Md. Abdullah

## Course

CSE422 - AI and Machine Learning
