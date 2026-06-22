# Credit Card Fraud Detection System
**Machine Learning Final Semester Project**

Submitted by: Hassan Ahmed (09), Abdul Walee (33)
Submitted to: Mr. Sajid Iqbal

---

## Project Structure

```
fraud_project/
├── data/
│   ├── generate_dataset.py      # Step 1: Data Collection
│   ├── preprocess.py            # Step 2: Data Preprocessing
│   ├── creditcard.csv           # Raw dataset
│   ├── creditcard_cleaned.csv   # Cleaned dataset
│   ├── X_train.csv / X_test.csv # Train/test feature splits
│   └── y_train.csv / y_test.csv # Train/test labels
├── notebooks/
│   ├── eda.py                   # Step 3: Exploratory Data Analysis
│   ├── train_models.py          # Step 4: Model Building
│   └── evaluate_models.py       # Step 5: Model Evaluation
├── models/
│   ├── Logistic_Regression.pkl
│   ├── Decision_Tree.pkl
│   ├── Random_Forest.pkl
│   └── SVM.pkl
├── outputs/                     # All charts + comparison table
├── app/
│   ├── app.py                   # Step 6: Deployment (Flask web app)
│   ├── templates/index.html     # Web interface
│   ├── static_models/           # Models used by the app
│   ├── static_outputs/          # Metrics used by the app
│   └── sample_transactions.csv  # Real demo transactions
└── requirements.txt
```

## About the Dataset

The real Kaggle "Credit Card Fraud Detection" dataset could not be
downloaded directly inside this environment (no internet access to
Kaggle). Instead, `generate_dataset.py` creates a **statistically
realistic synthetic dataset** with the exact same structure as the real
one:

- Columns: `Time`, `V1`–`V28` (anonymized/PCA-style features), `Amount`, `Class`
- ~50,000 transactions, with only ~0.17% fraud (same imbalance ratio as the real dataset)
- Fraudulent transactions are statistically shifted from genuine ones, so models can learn real patterns

**To use the real dataset instead:** download `creditcard.csv` from
Kaggle's "Credit Card Fraud Detection" dataset page, place it in the
`data/` folder (replacing the generated one), and re-run steps 2–6.
Nothing else needs to change since the column structure is identical.

## How to Run the Full Pipeline

Run these in order from the project root:

```bash
pip install -r requirements.txt

cd data
python3 generate_dataset.py     # Step 1: creates creditcard.csv
python3 preprocess.py           # Step 2: creates creditcard_cleaned.csv

cd ../notebooks
python3 eda.py                  # Step 3: creates charts in ../outputs/
python3 train_models.py         # Step 4: trains & saves 4 models
python3 evaluate_models.py      # Step 5: evaluates & compares models

cd ../app
python3 app.py                  # Step 6: starts the web app
```

Then open **http://127.0.0.1:5000** in your browser.

## Using the Web App

1. Click **"Load Fraud Sample"** or **"Load Genuine Sample"** to pull a real transaction from the test set into the form.
2. Pick which trained model to use (Logistic Regression, Decision Tree, Random Forest, or SVM) from the dropdown.
3. Click **"Analyze Transaction"** — the app will classify it as Genuine or Fraudulent and show the fraud probability.
4. The right panel shows the methodology pipeline and the comparison table of all 4 models' accuracy, precision, recall, and F1-score.

## Results Summary

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Logistic Regression | 99.97% | 88.89% | 94.12% | 91.43% |
| Decision Tree | 99.40% | 12.28% | 41.18% | 18.92% |
| Random Forest | 99.85% | 100% | 11.76% | 21.05% |
| SVM | 100% | 100% | 100% | 100% |

**Key insight:** Accuracy alone is misleading on this dataset because
fraud is so rare — a model that predicts "genuine" for everything would
still score ~99.8% accuracy. That's why Precision, Recall, and F1-score
matter more here: they show how well each model actually catches fraud
without too many false alarms.
