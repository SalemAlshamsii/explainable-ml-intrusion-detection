# Explainable Machine Learning Intrusion Detection System

> A transparent machine learning framework for network intrusion
> detection using the CIC-IDS2017 dataset, combining comprehensive
> preprocessing, supervised machine learning, and SHAP explainability.

> **Note:** This README is a polished portfolio version based on the
> accompanying project report and notebook. It is intended to present
> the project professionally without altering the underlying research.

------------------------------------------------------------------------

##  Overview

Cyberattacks continue to increase in frequency and sophistication,
making Intrusion Detection Systems (IDS) a critical component of modern
cybersecurity. While machine learning significantly improves intrusion
detection accuracy, many high-performing models operate as black boxes,
making it difficult for analysts to understand why predictions are made.

This project develops an Explainable Machine Learning Intrusion
Detection System (IDS) that combines comprehensive preprocessing, five
supervised machine learning models, and SHAP (SHapley Additive
exPlanations) to deliver both high predictive performance and
interpretable decision-making.

##  Objectives

-   Build an accurate ML-based IDS.
-   Compare multiple supervised learning algorithms.
-   Address class imbalance using SMOTE.
-   Reduce dimensionality with PCA.
-   Improve interpretability using SHAP.
-   Support transparent cybersecurity decision-making.

##   Key Features

-   End-to-end ML pipeline
-   Missing value and infinite value handling
-   Feature scaling
-   SMOTE oversampling
-   ANOVA feature selection
-   PCA dimensionality reduction
-   Decision Tree, Random Forest, SVM, KNN, ANN
-   SHAP explainability
-   Comparative evaluation

##   Dataset

**Dataset:** CIC-IDS2017

Representative attack categories include:

-   DoS
-   DDoS
-   PortScan
-   Brute Force
-   Web Attacks
-   Botnet
-   Infiltration
-   Benign traffic

##   Data Preprocessing Pipeline

1.  Missing value handling
2.  Infinite value replacement
3.  Feature normalization
4.  SMOTE class balancing
5.  ANOVA feature selection
6.  PCA dimensionality reduction

##   System Architecture

``` text
Raw Network Traffic
        │
        ▼
Missing Value Handling
        │
        ▼
Infinite Value Replacement
        │
        ▼
Feature Scaling
        │
        ▼
SMOTE
        │
        ▼
ANOVA Feature Selection
        │
        ▼
PCA
        │
        ▼
Model Training
        │
        ▼
Performance Evaluation
        │
        ▼
SHAP Explainability
```

##   Models Evaluated

  Model
  ---------------------------
  Decision Tree
  Random Forest
  Support Vector Machine
  K-Nearest Neighbors
  Artificial Neural Network

##   Performance Highlights

  Metric           Best Result
  ------------ ---------------
  Best Model     Random Forest
  Accuracy              99.74%
  Precision             99.68%
  Recall                99.81%
  F1 Score              99.74%

##   Explainable AI

SHAP was integrated to provide:

-   Global feature importance
-   Local prediction explanations
-   Improved analyst trust
-   Transparent model reasoning

##   Research Contributions

-   End-to-end explainable IDS pipeline
-   Comprehensive preprocessing workflow
-   Comparative evaluation of five ML models
-   Integration of SHAP for interpretability
-   Demonstration that explainability can complement high predictive
    performance

##   Practical Applications

Potential applications include:

-   Financial institutions
-   Government networks
-   Healthcare
-   Telecommunications
-   Smart cities
-   Security Operations Centers (SOC)

##   UAE Relevance

The project discusses the potential value of explainable IDS for UAE
digital infrastructure and responsible AI adoption, including smart city
initiatives and critical infrastructure.

##   Limitations

-   Single benchmark dataset
-   Offline evaluation
-   No real-time deployment
-   Future datasets and architectures remain to be explored

##   Future Work

-   CNN/LSTM-based IDS
-   Additional benchmark datasets
-   Real-time deployment
-   Federated learning
-   SIEM integration
-   Enhanced explainability techniques

## Repository Structure

```text
explainable-ml-intrusion-detection/
├── notebook/
│   └── ml_ids_analysis.ipynb
│
├── paper/
│   └── explainable_ml_ids_report.pdf
│
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

##   Installation

``` bash
git clone https://github.com/<SalemAlshamsii>/explainable-ml-intrusion-detection.git
cd explainable-ml-intrusion-detection
pip install -r requirements.txt
jupyter notebook
```

Open:

``` text
notebook/ml_ids_analysis.ipynb
```

##   Usage

Run the notebook sequentially to reproduce the preprocessing, model
training, evaluation, and SHAP analysis described in the report.

##   Project Report

The accompanying report is located in:

``` text
paper/explainable_ml_ids_report.pdf
```

##   Reproducibility

Install the dependencies, obtain the CIC-IDS2017 dataset, update local
dataset paths if necessary, and execute the notebook from top to bottom.

##   Authors

This project was completed as a collaborative course project. Please
refer to the accompanying report for the complete list of authors.

This GitHub repository is maintained as part of a professional AI
portfolio.

##   Acknowledgements

-   Zayed University
-   ICS 351 -- Machine Learning
-   Canadian Institute for Cybersecurity
-   Scikit-learn
-   SHAP

##   Citation

Please cite the accompanying project report if referencing this work.

##   License

Released under the MIT License.

##   Contact

www.linkedin.com/in/salem-alshamsi-574ba82ba

------------------------------------------------------------------------

**Advancing trustworthy machine learning for cybersecurity through
explainable AI.**
