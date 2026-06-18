# 🏠 House Price Prediction — Xylofy AI Internship (Week 1)

**Intern Name:** Debojyoti Ghosh  
**Internship Program:** Xylofy AI — Week 1 Project  
**Assigned Date:** 17/06/2026 | **Submission Date:** 18/06/2026

---

## 🎯 Project Overview

Real estate buyers and sellers often rely on guesswork or outdated comparisons to estimate a property's fair value. This project builds a **Machine Learning regression model** that predicts house prices based on property features such as size, number of rooms, location indicators, and amenities — and identifies which features most strongly influence price.

---

## 📦 Dataset

- **Source:** [Kaggle — Housing Prices Dataset by Yasser H.](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset)
- **File:** `Housing.csv`
- **Rows:** 545 | **Columns:** 13
- **Target Variable:** `price`
- **Features:** `area`, `bedrooms`, `bathrooms`, `stories`, `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `parking`, `prefarea`, `furnishingstatus`

---

## ✅ Tasks Completed

| Task | Description | Status |
|------|-------------|--------|
| Task 1 | Data Loading & Exploration | ✅ Done |
| Task 2 | Data Cleaning & Encoding | ✅ Done |
| Task 3 | Model Building & Evaluation | ✅ Done |
| Task 4 | Visualizations (4 charts) | ✅ Done |
| Task 5 | Insights & Summary | ✅ Done |

---

## 🤖 Models Trained

| Metric | Linear Regression | Random Forest Regressor |
|--------|:-----------------:|:-----------------------:|
| **MAE** | $970,043 | $1,019,438 |
| **RMSE** | $1,329,290 | $1,412,419 |
| **R² Score** | **65.29%** | **60.83%** |

> ✅ **Linear Regression** outperformed Random Forest on this dataset, indicating strong linear relationships between the features and house price.

---

## 📊 Visualizations

All charts are saved in the `charts/` folder:

| Chart | Description |
|-------|-------------|
| `price_distribution.png` | Histogram of house price distribution (right-skewed) |
| `correlation_heatmap.png` | Correlation heatmap of all features vs. price |
| `actual_vs_predicted.png` | Scatter plot: Actual vs. Predicted prices (both models) |
| `price_vs_area.png` | Price vs. Area, color-coded by air conditioning & bedrooms |

---

## 💡 Key Insights

1. **Property size (area)** is the strongest predictor of house price (correlation: 0.55).
2. **Air conditioning** and **bathrooms** are high-value luxury features that command premium pricing.
3. **Hot water heating** has negligible impact on price (correlation: 0.09) — surprising!
4. Linear Regression outperformed Random Forest, proving this dataset has strong linear structure.
5. **Business recommendation:** Real estate developers should prioritize installing **air conditioning** and upgrading **bathrooms** for maximum valuation gains.

---

## 📁 Repository Structure

```
HousePricePrediction_DebojyotiGhosh/
├── analysis.ipynb          # Complete Jupyter Notebook (all 5 tasks)
├── Housing.csv             # Dataset used
├── summary.pdf             # 1-page professional PDF summary report
├── summary.docx            # 1-page Word document summary report
└── charts/
    ├── price_distribution.png
    ├── correlation_heatmap.png
    ├── actual_vs_predicted.png
    └── price_vs_area.png
```

---

## 🛠️ Tools & Libraries

| Tool | Purpose |
|------|---------|
| Python 3.x | Main programming language |
| Jupyter Notebook | Interactive code environment |
| Pandas | Data loading and cleaning |
| Scikit-learn | Regression models and evaluation |
| Matplotlib / Seaborn | Charts and visualization |
| ReportLab | PDF report generation |

---

*Submitted as part of the Xylofy AI Week 1 Internship Program.*
