QSAR Machine Learning Modeling for Human Aromatase Inhibitors
This repository features an end-to-end Quantitative Structure-Activity Relationship (QSAR) Machine Learning pipeline to predict the bioactivity (pIC50) of drug candidate molecules targeting the Human Aromatase enzyme (CYP19A1).

Aromatase is a critical pharmacological target in clinical oncology, particularly for treating estrogen receptor-positive Breast Cancer.

Machine Learning Workflow
1. Feature Engineering and Molecular Descriptors
Morgan Fingerprints: Generated 1024-bit circular fingerprints (radius=2, nBits=1024) via RDKit to represent 2D structural pharmacophores and chemical environments.

Lipinski Descriptors: Incorporated key physicochemical features:

Molecular Weight (MW)

Octanol-Water Partition Coefficient (LogP)

Hydrogen Bond Donors (HBD)

Hydrogen Bond Acceptors (HBA)

2. Data Splitting and Preprocessing
Split the dataset (4,318 compounds) into an 80% Training Set (3,454 compounds) and a 20% Test Set (864 compounds) using scikit-learn to ensure robust out-of-sample evaluation.

3. Model Performance Benchmark
Evaluated multiple machine learning algorithms for bioactivity regression (pIC50 prediction):

Random Forest (Baseline - Fingerprints Only): R² = 0.487, MSE = 1.137

XGBoost Regressor: R² = 0.462, MSE = 1.195

LightGBM Regressor: R² = 0.510, MSE = 1.087

Random Forest (Enhanced + Lipinski Descriptors): R² = 0.517, MSE = 1.071 (Best Model)

Physicochemical and Explainability Insights (XAI)
Feature importance analysis extracted from the optimized Random Forest model revealed key structural drivers of Aromatase binding affinity:

LogP (Lipophilicity): ~2.40% contribution - Reflects the hydrophobic nature of the Aromatase catalytic binding pocket.

Molecular Weight (MW): ~2.37% contribution - Governs molecular steric fit and size limits within the active site.

Morgan Fingerprints (Substructures): ~93.6% contribution - Captures specific active functional groups (e.g., azole rings and aromatic systems).

Tech Stack
Language: Python 3.x

Cheminformatics: RDKit

Machine Learning: Scikit-Learn, XGBoost, LightGBM

Data and Visualization: Pandas, NumPy, Matplotlib, Seaborn

Environment: Google Colab
