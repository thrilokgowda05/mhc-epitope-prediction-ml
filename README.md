# mhc-epitope-prediction-ml
Machine learning pipeline for MHC-I epitope prediction using public datasets.

# MHC-I Epitope Prediction using Machine Learning

This project aims to build a reproducible machine learning pipeline for predicting MHC-I peptide binding using public immunology datasets.

## Project Goal

The goal is to classify peptides as potential binders or non-binders based on sequence-derived features and publicly available peptide-MHC binding data.

## Why This Project Matters

Epitope prediction is important in immunology, vaccine development, infectious disease research, and cancer immunotherapy. This project is designed as a portfolio-safe educational implementation and does not use confidential workplace data.

## Planned Workflow

1. Collect public peptide-MHC binding data
2. Clean peptide sequences and HLA allele labels
3. Convert binding affinity values into binder/non-binder labels
4. Engineer sequence-based features
5. Train baseline machine learning models
6. Evaluate model performance using ROC-AUC, PR-AUC, F1-score, and confusion matrix
7. Document results and limitations

## Planned Models

- Logistic Regression
- Random Forest
- XGBoost or LightGBM
- Simple Neural Network, optional

## Tools

- Python
- pandas
- numpy
- scikit-learn
- matplotlib
- Biopython

## Status

Project initialized. Dataset selection and exploratory analysis will be added next.
