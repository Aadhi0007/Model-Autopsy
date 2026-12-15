# Model Autopsy – Predicting When an AI Model Is About to Fail

## Overview

Model Autopsy is an AI model monitoring project designed to identify early warning signs of machine learning model degradation before significant performance drops occur.

The project uses a credit card fraud detection model and a separate monitoring system to evaluate model behaviour, detect data drift, and assess model health over time.

## Project Architecture

The project consists of two main components:

### 1. Fraud Detection Model
- Built using Random Forest Classifier.
- Trained on a credit card fraud detection dataset.
- Predicts whether a transaction is legitimate or fraudulent.

### 2. Model Monitoring System
- Monitors model predictions and behaviour across data windows.
- Evaluates confidence, prediction distribution, and uncertainty.
- Detects potential data drift and changes in input distributions.
- Calculates a model health score to identify potential warning signs.

## Key Features

- **Data Drift Detection:** Uses the Kolmogorov–Smirnov (KS) test to identify distribution changes.
- **PSI Analysis:** Uses Population Stability Index to measure changes in feature distributions.
- **Multiple Testing Correction:** Applies Benjamini–Hochberg False Discovery Rate (FDR) correction.
- **Confidence Monitoring:** Tracks prediction confidence.
- **Entropy Analysis:** Measures prediction uncertainty.
- **Prediction Distribution Monitoring:** Tracks changes in predicted classes.
- **Model Health Score:** Combines monitoring indicators to assess model condition.
- **Streamlit Dashboard:** Provides an interactive interface for uploading data and exploring monitoring results.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- SciPy
- Matplotlib
- Seaborn
- Streamlit
- Machine Learning
- Statistical Analysis

## Repository Structure

```text
Model-Autopsy/
│
├── 01_Model_Development.ipynb
├── 02_Model_Monitoring.ipynb
├── 03_Streamlit_Application.ipynb
│
├── README.md
└── requirements.txt
```

## Dataset

The project uses a credit card fraud detection dataset containing transaction information and anonymized features.

The original dataset contains:
- Time
- Amount
- V1 to V28

The dataset is not included in this repository. Obtain it separately and configure the appropriate file path before running the notebooks.

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/Aadhi0007/Model-Autopsy.git
```

2. Navigate into the project directory:

```bash
cd Model-Autopsy
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open the notebooks in Jupyter Notebook, JupyterLab, or Google Colab.

5. Run the notebooks in the appropriate order:
   - Model Development
   - Model Monitoring
   - Streamlit Application

6. Configure the dataset and model artifact paths according to your local environment.

## Project Objective

Traditional machine learning evaluation often focuses on performance metrics measured during training and testing. However, model behaviour can change when it encounters new data.

Model Autopsy explores how statistical monitoring techniques and model behaviour indicators can help identify potential problems earlier, supporting more reliable machine learning systems.

## Author

**Adhithyan A.**

AI/ML Engineer | Data Science

GitHub: [Aadhi0007](https://github.com/Aadhi0007)
