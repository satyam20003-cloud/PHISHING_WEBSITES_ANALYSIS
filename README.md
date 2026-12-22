# Phishing Website Detection ML Pipeline

An end-to-end machine learning project that detects phishing websites using supervised classification and unsupervised clustering on the UCI Phishing Websites benchmark dataset.

## Project Overview
Phishing sites imitate legitimate web pages to steal credentials and sensitive information. This pipeline loads and preprocesses 30 URL- and domain-based indicators, benchmarks multiple machine learning models, and includes an interactive triage widget for testing predictions in real time inside Google Colab or Jupyter.

## Dataset
* **Source:** UCI Phishing Websites Dataset
* **Features:** 30 numerical/categorical security attributes, including:
  * `SSLfinal_State` (SSL certificate validity and age)
  * `URL_of_Anchor` (anchor tag domain consistency)
  * `Prefix_Suffix` (hyphen usage in domain names)
* **Target:** Legitimate vs. Phishing website classification

## Models & Pipeline
1. **Data Loading & Preprocessing:** Loads the dataset, handles feature scaling, and prepares train/test splits.
2. **Supervised Classification:** Trains and compares **Logistic Regression** and **Random Forest** classifiers.
3. **Unsupervised Exploration:** Applies **K-Means Clustering** to examine underlying feature groupings.
4. **Evaluation & Visualization:** Compares model performance using evaluation metrics and diagnostic curves.
5. **Interactive Testing Interface:** Includes an `ipywidgets` testing harness for entering feature values and viewing live phishing risk predictions.

## Tech Stack
* **Language:** Python
* **Libraries:** `scikit-learn`, `pandas`, `numpy`, `matplotlib`, `ipywidgets`
* **Environment:** Google Colab / Jupyter Notebook

## How to Run
1. Open `phishing_website_detection.ipynb` in **Google Colab** (or clone this repo and launch it in Jupyter Notebook).
2. Install any missing dependencies if running locally:
   ```bash
   pip install scikit-learn pandas matplotlib ipywidgets
