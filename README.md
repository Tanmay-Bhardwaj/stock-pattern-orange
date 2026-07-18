<div align="center">

# 📈 NASDAQ‑100 Candlestick Pattern Predictor (Orange ML)

**Can simple candlestick features predict NASDAQ‑100 direction?**

[![Dataset](https://img.shields.io/badge/Kaggle-NASDAQ%20100%20(NAS100)%20Historical%20Price%20Data-22c55e?style=for-the-badge&logo=kaggle)](https://www.kaggle.com/datasets/novandraanugrah/nasdaq-100-nas100-historical-price-data)
[![Built with](https://img.shields.io/badge/Built%20with-Orange%203-ff7f0e?style=for-the-badge)]()
[![Best Model](https://img.shields.io/badge/Best%20Model-Logistic%20Regression%20(AUC%200.996)-0ea5e9?style=for-the-badge)]()
[![Made by Tanmay Bhardwaj](https://img.shields.io/badge/Made%20by-Tanmay%20Bhardwaj-6366f1?style=for-the-badge)]()

> *Student research workflow on NASDAQ‑100 (NAS100) index OHLCV data, using Orange Data Mining to test whether engineered candlestick features can predict short‑horizon Up/Down moves.*

</div>

---

## 📸 Preview

> Screenshots from the actual Orange workflow (keep these files in your repo root or in a `screenshots/` folder and adjust paths if needed).

![Test & Score](tests_and_scores.png)

---

## 🔍 Research Question

**Can a small set of interpretable candlestick‑derived numerical features (body, upper wick, lower wick) extracted from NASDAQ‑100 OHLCV data predict the next movement direction (Up/Down) better than naïve baselines?**

This repository contains an **Orange Data Mining** workflow that:

- Uses NASDAQ‑100 (NAS100) multi‑timeframe OHLCV data from Kaggle as the primary source.
- Engineers candlestick features from OHLC data.
- Creates a binary `NextDayMove` target (Down / Up).
- Compares multiple supervised ML models inside Orange.
- Evaluates performance via Test & Score, Confusion Matrix, and ROC Analysis.

---

## 🧾 Dataset

The data comes from the Kaggle dataset:

> **NASDAQ 100 (NAS100) Historical Price Data**  
> by **Novandra Anugrah** — NAS100 index multi‑timeframe OHLCV data.  

Kaggle link:  
[https://www.kaggle.com/datasets/novandraanugrah/nasdaq-100-nas100-historical-price-data](https://www.kaggle.com/datasets/novandraanugrah/nasdaq-100-nas100-historical-price-data)

In the Orange workflow:

- The CSV is loaded via the **File** widget.
- Columns used include typical OHLCV fields (`Open`, `High`, `Low`, `Close`, `Volume`, etc.).
- `DateTime` is treated as a meta attribute.

---

## 🧩 Feature Engineering

Candlestick‑style numerical features are created in Orange’s **Formula** widget:

```text
body       = abs(Close - Open)
upper_wick = High - max(Open, Close)
lower_wick = min(Open, Close) - Low
```

Then the **Python Script** widget:

- Builds the target variable: `NextDayMove` ∈ {`Down`, `Up`}.
- Outputs the final processed dataset that includes:
  - Original OHLCV columns.
  - Engineered features: `body`, `upper_wick`, `lower_wick`.
  - Target: `NextDayMove`.
  - Meta: `DateTime`.

---

## 🧱 Orange Workflow

High‑level pipeline:

```text
File → Formula → Python Script → Test & Score
                       │
                       ├──→ Save Data
                       │        └── processed_stock_data.csv
                       │
                       └──→ Logistic Regression ───→ Save Model
                                                    └── logistic_regression_stock_model.pkcls
```

Evaluation setup:

```text
Tree ────────────────┐
Random Forest ───────┤
Neural Network ──────┤
Logistic Regression ─┤→ Test & Score → Confusion Matrix
SVM ─────────────────┘                └→ ROC Analysis
```

Key widgets:

- **File** – loads NASDAQ‑100 CSV from Kaggle.
- **Formula** – computes candlestick features.
- **Python Script** – constructs `NextDayMove` and final table.
- **Test & Score** – 5‑fold cross‑validation over multiple learners.
- **Confusion Matrix / ROC Analysis** – visual diagnostics.
- **Save Data** – saves `processed_stock_data.csv`.
- **Save Model** – saves `logistic_regression_stock_model.pkcls`.

---

## 📊 Models & Results

### Models

- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- Neural Network
- Logistic Regression

### Test & Score Summary

(From `tests_and_scores.png` — 5‑fold CV)

| Model              | AUC   | CA    | F1    | Precision | Recall | MCC   |
|--------------------|------:|------:|------:|----------:|-------:|------:|
| SVM                | 0.501 | 0.504 | 0.502 | 0.502     | 0.504  | 0.002 |
| Tree               | 0.536 | 0.534 | 0.533 | 0.533     | 0.534  | 0.064 |
| Random Forest      | 0.572 | 0.552 | 0.551 | 0.551     | 0.552  | 0.100 |
| Neural Network     | 0.898 | 0.807 | 0.807 | 0.807     | 0.807  | 0.614 |
| Logistic Regression| **0.996** | **0.978** | **0.978** | **0.978** | **0.978** | **0.955** |

> **Logistic Regression** is the strongest model in this workflow, significantly outperforming tree‑based and SVM baselines.

---

## 🧪 Confusion Matrices & ROC Curves

Place these PNGs at the repo root (or in `screenshots/` and adjust paths).

### Confusion Matrices

- Logistic Regression  
  ![Logistic Regression confusion matrix](confusion_matrix_logistic_regression.png)

- Neural Network  
  ![Neural Network confusion matrix](confusion_matrix_neural_networks.png)

### ROC Curves

- ROC – Up class  
  ![ROC Analysis Up](ROC_Analysis_up.png)

- ROC – Down class  
  ![ROC Analysis Down](ROC_Analysis_down.png)

---

## 🧠 Methodology (Research‑Style)

1. **Data Source**  
   NASDAQ‑100 (NAS100) index OHLCV data from Kaggle (multi‑timeframe).

2. **Preprocessing & Feature Engineering**  
   - Select a time frame (e.g., intraday candles).  
   - Compute `body`, `upper_wick`, `lower_wick` via Formula.  
   - Create `NextDayMove` labels in Python Script.

3. **Model Comparison**  
   - Train SVM, Tree, Random Forest, Neural Network, and Logistic Regression in Orange.
   - Use consistent cross‑validation configuration across models.

4. **Evaluation & Interpretation**  
   - Compare AUC, accuracy (CA), F1, precision, recall, MCC.
   - Inspect confusion matrices and ROC curves for each model.
   - Observe that simple Logistic Regression performs best on this feature/label setup.

---

## ⚠️ Limitations & Future Work

This is a **student research workflow**, not a production trading system.

Limitations:

- Possible **data leakage** or temporal split issues (random CV on time‑series can inflate metrics).
- Only a limited set of candlestick features is used.
- No explicit regime segmentation (bull/bear markets, volatility clusters).

Future improvements:

- Use **time‑ordered splits** or rolling window validation.
- Add more features (multi‑candle patterns, volatility, trend indicators).
- Test robustness on other indices and timeframes.
- Export models to Python and evaluate out‑of‑sample on unseen periods.

---

## 🗃️ Repository Structure (Suggestion)

You can keep it simple:

```text
stock-pattern-orange/
├── README.md
├── stock_pattern_predictor.ows
├── processed_stock_data.csv
├── logistic_regression_stock_model.pkcls
├── confusion_matrix_logistic_regression.png
├── confusion_matrix_neural_networks.png
├── ROC_Analysis_up.png
├── ROC_Analysis_down.png
└── tests_and_scores.png
```

---

## ⚙️ Reproducing the Workflow

### Requirements

- Orange Data Mining installed (Orange 3).
- NASDAQ‑100 dataset CSV from Kaggle.

### Steps

1. Open `stock_pattern_predictor.ows` in Orange.
2. Relink the **File** widget to your NAS100 CSV if Orange asks.
3. Confirm the **Formula** widget has `body`, `upper_wick`, `lower_wick`.
4. Confirm the **Python Script** widget creates `NextDayMove`.
5. Open **Test & Score**, **Confusion Matrix**, and **ROC Analysis** to reproduce results.
6. Use **Save Data** for `processed_stock_data.csv` and **Save Model** for `logistic_regression_stock_model.pkcls` if needed.

---

## 🌐 GitHub Setup

Basic commands to push this repo:

```bash
git init
git add .
git commit -m "Initial Orange NASDAQ-100 pattern predictor"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/stock-pattern-orange.git
git push -u origin main
```

If GitHub already has a default README and you get a “fetch first” error:

```bash
git pull origin main --rebase
git push -u origin main
```

---

## 👤 Author

**Tanmay Bhardwaj**

- 💼 LinkedIn: https://www.linkedin.com/in/tanmay-bhardwaj-448481334/
- 📧 Email: tanmaybhardwaj.jha@gmail.com

<div align="center">

Made with 📊 and 🧠 by Tanmay Bhardwaj  

*Research‑style Orange ML workflow on NASDAQ‑100 candlestick features.*

</div>