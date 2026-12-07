# Week 8 – Capstone: End-to-End Business Analysis

## Project overview
A housing-price case study demonstrating business problem framing, data cleaning, EDA, statistical analysis, regression modeling, visualization, reporting, and recommendations.

**Dataset disclaimer:** 800 synthetic educational records, not actual real-estate transactions. Do not use model output for real valuations.

## Business question
How are property area, bedrooms, age, and location associated with sale price, and how well does a baseline regression model predict held-out practice records?

## Setup (Windows PowerShell)
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook
```
Run notebooks in order: `notebooks/1_data_cleaning.ipynb`, `notebooks/2_eda.ipynb`, `notebooks/3_analysis.ipynb`. Or run `capstone_analysis.ipynb`.

## Structure
- `data/raw_data.csv` and `data/cleaned_data.csv` – 800 rows each
- `notebooks/` – cleaning, EDA, and modeling
- `capstone_analysis.ipynb` – combined workflow
- `reports/executive_summary.pdf` – executive summary
- `reports/technical_report.pdf` – detailed methods and interpretation
- `reports/model_evaluation_report.md` – model metrics
- `presentation/business_presentation.pptx` – project slides
- `visualizations/` – six charts
- `requirements.txt` – dependencies

## Techniques
Exploratory data analysis, group comparisons by location, numeric correlation, one-hot encoding, 80/20 train-test split, Linear Regression, MAE, RMSE, and R-squared.

## Implementation plan
Obtain verified licensed transaction data; document quality rules; establish baseline; pilot with human review; monitor error and bias by geography and price band; retrain only after review.
