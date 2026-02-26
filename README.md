# 📊 Sales & Demand Forecasting System

> An end-to-end Machine Learning project that forecasts retail sales for the next 3 months using historical transaction data — built to support real business decisions around inventory, staffing, and cash flow.

---

## 🔍 Overview

This project builds a complete sales forecasting pipeline on the **Superstore Retail Dataset** (9,994 transactions, 2014–2017). The goal isn't just model accuracy — it's producing forecasts that are **clear, explainable, and directly useful** for business planning.

Two models are implemented and compared:
- **Ridge Regression** — feature-rich ML model using engineered time features
- **AR(3) Time-Series** — autoregressive model capturing sales momentum

The better model is then used to forecast **January, February, and March 2018**, with results visualized in a Tableau dashboard.

---

## 📁 Repository Structure

```
sales-forecasting/
│
├── sales_forecasting.ipynb     ← Complete Jupyter Notebook (all steps)
├── superstore.csv              ← Raw dataset (Kaggle Superstore)
├── forecast_results.csv        ← Final 3-month forecast output
├── README.md
│
└── plots/
    ├── 01_eda_analysis.png         ← Trend, seasonality, category, region
    ├── 02_model_evaluation.png     ← Actual vs Predicted (both models)
    ├── 03_forecast.png             ← 3-month forecast with confidence band
    └── 04_model_comparison.png     ← MAE / RMSE / MAPE side-by-side
```

---

## ▶️ How to Run

```bash
# 1. Clone the repo
git clone https://github.com/shindelucky40-cmyk/FUTURE_ML_01
cd FUTURE_ML_01

# 2. Install dependencies
pip install pandas numpy scikit-learn matplotlib jupyter

# 3. Open the notebook
jupyter notebook sales_forecasting.ipynb
```

> No statsmodels, TensorFlow, or heavy dependencies needed. The AR model is built from scratch using NumPy.

---

## 🗂️ Project Walkthrough

The notebook follows a structured 10-step pipeline:

| Step | Description |
|------|-------------|
| 1 | **Data Loading & Cleaning** — parse dates, check nulls, verify integrity |
| 2 | **Monthly Aggregation** — roll 9,994 transactions into 48 monthly totals |
| 3 | **Exploratory Data Analysis** — trend, seasonality, category, regional breakdown |
| 4 | **Feature Engineering** — lags, cyclical encoding, rolling averages |
| 5 | **Train/Test Split** — time-based split, last 6 months held out as test |
| 6 | **Model 1: Ridge Regression** — uses all engineered features |
| 7 | **Model 2: AR(3) Time-Series** — autoregressive model with differencing |
| 8 | **Evaluation** — MAE, RMSE, MAPE on test period |
| 9 | **3-Month Forecast** — Jan–Mar 2018 with confidence bounds |
| 10 | **Business Interpretation** — plain-English recommendations |

---

## 🧠 Feature Engineering

These features were created from the raw date and sales columns to help the model understand sales behavior:

| Feature | What It Captures |
|---------|-----------------|
| `Month_Idx` | Linear growth trend over time |
| `Year`, `Month`, `Quarter` | Calendar context |
| `Sin_Month`, `Cos_Month` | Cyclical seasonality (Jan ≈ Dec continuity) |
| `Lag_1`, `Lag_2`, `Lag_3` | Recent sales momentum |
| `Lag_12` | Same month last year (annual pattern) |
| `Rolling_Mean_3` | Smoothed 3-month recent trend |

---

## 📊 Model Results

### Test Period Performance (Jul–Dec 2017)

| Metric | Ridge Regression | AR(3) Model |
|--------|:---------------:|:-----------:|
| MAE    | $14,854         | $32,682     |
| RMSE   | $18,109         | $39,284     |
| MAPE   | **18.0% ✅**    | 36.2%       |

**Ridge Regression wins on all three metrics.**

A MAPE of 18% means the forecast is off by roughly $1 in every $5.50 of sales — acceptable for a 3-month strategic planning horizon in retail (industry benchmark is <20%).

### Why Ridge Over AR?

Ridge Regression captures more signals — year-over-year patterns, month of year, and growth trend — while AR(3) only sees recent momentum. When Q4 spikes arrive, Ridge recognises the seasonal pattern from previous years; AR(3) simply extrapolates the last 3 months and drifts.

---

## 🔮 3-Month Forecast (Q1 2018)

| Month | Forecast | Low Estimate | High Estimate |
|-------|:--------:|:------------:|:-------------:|
| January 2018  | $43,799 | $38,543 | $49,055 |
| February 2018 | $40,227 | $35,400 | $45,054 |
| March 2018    | $59,698 | $52,534 | $66,862 |
| **Q1 Total**  | **$143,724** | | |

Confidence bounds are ±12% around the point forecast.

---

## 📈 Visualisations

### EDA — Trend, Seasonality, Category & Region
![EDA Analysis](plots/01_eda_analysis.png)

### Actual vs Predicted (Test Period)
![Model Evaluation](plots/02_model_evaluation.png)

### 3-Month Sales Forecast
![Forecast](plots/03_forecast.png)

### Model Comparison
![Model Comparison](plots/04_model_comparison.png)

---

## 🏢 Business Insights

**What the forecast tells us:**

Sales follow a predictable annual cycle. Q4 (November–December) is always the peak, driven by year-end spending. Q1 is the weakest quarter — January and February consistently dip before recovering in March. The business has grown roughly 30% year-over-year from 2014 to 2017.

**What the business should do with this:**

**Inventory** — Reduce new stock orders in January–February by 20–25%. Use the slow period to clear any excess holiday inventory with promotions. Start restocking for the spring demand recovery from mid-February.

**Staffing** — Schedule employee training and leave approvals in January–February. Begin hiring ramp-up in March ahead of Q2.

**Cash Flow** — Q1 will bring lower revenue — reserve a portion of Q4 surplus to cover Q1 operating costs. The slower period is ideal for negotiating better supplier payment terms.

**Promotions** — Run targeted promotions in February (Valentine's Day) to soften the seasonal dip. Launch a spring sale in mid-March to accelerate the recovery.

---

## 📊 Tableau Dashboard

<img width="1196" height="745" alt="Screenshot 2026-02-26 190511" src="https://github.com/user-attachments/assets/5dae687f-91d3-4b75-85a8-99679752bef9" />

**🔗 [View Live Dashboard →]https://public.tableau.com/app/profile/lucky.shinde/viz/SuperstoreSalesDemandForecastDashboard2018/Dashboard1?publish=yes

It includes four panels:
- **Q1 2018 Forecast** — 3 forecast bars with KPI strip (Total 2017 Sales, Q1 Forecast, Model accuracy)
- **Monthly Sales Trend 2014–2017** — line chart with average reference line
- **Sales by State** — choropleth map with intensity by revenue
- **Revenue by Category & Sub-Category** — sorted horizontal bar chart

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| Pandas | Data cleaning & aggregation |
| NumPy | Feature engineering, AR model implementation |
| Scikit-learn | Ridge Regression, evaluation metrics |
| Matplotlib | All analysis plots |
| Jupyter Notebook | Development environment |
| Tableau Public | Business dashboard |

---

## 📂 Dataset

**Superstore Sales Dataset** — a widely-used retail dataset representing a fictional US office supplies store.

- 9,994 order-level transactions
- Date range: January 2014 – December 2017
- Features: Order Date, Sales, Profit, Category, Sub-Category, Region, Segment
- Source: [Kaggle — Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

---

## 👤 Author

**Lucky Shinde**
- Tableau Public: [lucky.shinde](https://public.tableau.com/app/profile/lucky.shinde)
- GitHub: [lucky.shinde](https://github.com/shindelucky40-cmyk)

---

*Built as part of an ML for Business course project | February 2026*



