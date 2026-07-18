<div align="center">

# 📈 NASDAQ‑100 Candlestick Pattern Predictor (Orange ML)

**Can simple candlestick features predict NASDAQ‑100 direction?**

[![Dataset](https://img.shields.io/badge/Kaggle-NASDAQ%20100%20(NAS100)%20Historical%20Price%20Data-22c55e?style=for-the-badge&logo=kaggle)](https://www.kaggle.com/datasets/novandraanugrah/nasdaq-100-nas100-historical-price-data)
[![Built with](https://img.shields.io/badge/Built%20with-Orange%203-ff7f0e?style=for-the-badge&logo=python)]()
[![ML Evaluation](https://img.shields.io/badge/Best%20Model-Logistic%20Regression%20(AUC%200.996)-0ea5e9?style=for-the-badge)]()
[![Made by Tanmay Bhardwaj](https://img.shields.io/badge/Made%20by-Tanmay%20Bhardwaj-6366f1?style=for-the-badge)]()

> *A research‑style visual ML workflow that uses engineered candlestick features on NASDAQ‑100 (NAS100) index OHLCV data to study how different classifiers predict short‑horizon up/down moves.*

</div>

---

## 📸 Preview

> Orange workflow and evaluation screenshots (place these images in `screenshots/`)

![Orange Workflow Overview](./screenshots/tests_and_scores.jpg)

---

## 🔍 Research Question

> **Can a small set of interpretable candlestick‑derived numerical features (body, upper wick, lower wick) extracted from NASDAQ‑100 OHLCV data predict the next move (Up/Down) better than naïve baselines?**

This repository contains an **Orange Data Mining** workflow that:

- Loads multi‑timeframe OHLCV data for the **NASDAQ‑100 (NAS100)** index from Kaggle [web:261].
- Engineers candlestick‑style features from OHLC data.
- Constructs a binary `NextDayMove` target (Up vs Down).
- Compares multiple supervised learning models inside Orange (SVM, Tree, Random Forest, Neural Network, Logistic Regression).
- Evaluates performance with Test & Score, Confusion Matrix, and ROC Analysis widgets [web:190][web:198][web:257].

---

## 🧾 Dataset

The workflow uses the Kaggle dataset:

> **NASDAQ 100 (NAS100) Historical Price Data** — multi‑timeframe OHLCV for the NAS100 index [web:261][web:258].

- Kaggle source:  
  [NASDAQ 100 (NAS100) Historical Price Data](https://www.kaggle.com/datasets/novandraanugrah/nasdaq-100-nas100-historical-price-data) [web:258][web:259]
- Data type: NAS100 index historical OHLCV (Open, High, Low, Close, Volume) across multiple timeframes [web:261][web:260].
- In the Orange workflow snapshot:
  - ~206,703 rows loaded in the main table.
  - Columns used: `Open`, `High`, `Low`, `Close`, `Volume`, `TickVol`, and `DateTime` as meta [file:157].

> ⚠️ Note: Only a subset of the Kaggle dataset is used in this student experiment (e.g., a specific timeframe); this repo focuses on the ML workflow rather than full time‑series modeling.

---

## 🧩 Feature Engineering

Candlestick‑style features are created in Orange’s **Formula** widget:

```text
body       = abs(Close - Open)
upper_wick = High - max(Open, Close)
lower_wick = min(Open, Close) - Low
```

These features aim to capture:

- **body** – the absolute range between open and close.
- **upper_wick** – how far price extended above the candle body.
- **lower_wick** – how far price extended below the candle body. [file:156][file:154]

The **Python Script** widget then:

- Builds the target variable: `NextDayMove ∈ {Down, Up}`.
- Optionally labels simple **Pattern** categories (e.g., hammer‑like, doji‑like) for interpretability.
- Outputs a processed table with:
  - 206,702 instances,
  - 10 features,
  - 1 target variable (`NextDayMove`),
  - 1 meta attribute (`DateTime`) [file:154][file:155].

---

## 🧱 Orange Workflow

The core Orange pipeline:

```text
File → Formula → Python Script → Test & Score
                       │
                       ├──→ Save Data
                       │        └── processed_stock_data.csv
                       │
                       └──→ Logistic Regression ───→ Save Model
                                                    └── logistic_regression_stock_model.pkcls
```

Evaluation connections:

```text
Tree ────────────────┐
Random Forest ───────┤
Neural Network ──────┤
Logistic Regression ─┤→ Test & Score → Confusion Matrix
SVM ─────────────────┘                └→ ROC Analysis
```

- **File**: loads the NAS100 OHLCV CSV from Kaggle.
- **Formula**: computes `body`, `upper_wick`, `lower_wick`.
- **Python Script**: creates `NextDayMove` and final feature set.
- **Test & Score**: runs 5‑fold cross‑validation over multiple learners.
- **Confusion Matrix / ROC Analysis**: visualize misclassifications and ROC curves.
- **Save Data**: exports `processed_stock_data.csv` [web:257][web:219].
- **Save Model**: exports `logistic_regression_stock_model.pkcls` for reuse [web:198][web:197].

---

## 📊 Models & Results

### Models Compared

- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- Neural Network
- Logistic Regression [file:153]

### Test & Score Summary (5‑fold CV)

| Model             | AUC   | CA    | F1    | Precision | Recall | MCC   |
|------------------|------:|------:|------:|----------:|-------:|------:|
| SVM              | 0.501 | 0.504 | 0.502 | 0.502     | 0.504  | 0.002 |
| Tree             | 0.536 | 0.534 | 0.533 | 0.533     | 0.534  | 0.064 |
| Random Forest    | 0.572 | 0.552 | 0.551 | 0.551     | 0.552  | 0.100 |
| Neural Network   | 0.898 | 0.807 | 0.807 | 0.807     | 0.807  | 0.614 |
| Logistic Regression | **0.996** | **0.978** | **0.978** | **0.978** | **0.978** | **0.955** |

These metrics are taken directly from the Orange **Test & Score** widget [file:153].

### Confusion Matrix Highlights

#### Logistic Regression

- True Down → Down: 106,795  
- True Down → Up: 1,196  
- True Up → Down: 3,447  
- True Up → Up: 95,264 [file:149]

#### Neural Network

- True Down → Down: 89,608  
- True Down → Up: 18,383  
- True Up → Down: 21,447  
- True Up → Up: 77,264 [file:152]

#### Random Forest

- True Down → Down: 65,370  
- True Down → Up: 42,621  
- True Up → Down: 49,942  
- True Up → Up: 48,769 [file:151]

#### SVM

- True Down → Down: 61,719  
- True Down → Up: 46,272  
- True Up → Down: 56,229  
- True Up → Up: 42,482 [file:150]

### ROC Analysis (Up & Down)

The ROC curves show:

- **Logistic Regression** closest to the top‑left corner for both classes.
- **Neural Network** second‑best.
- Tree, Random Forest, and SVM near the diagonal (weak discriminative performance). [file:147][file:148][file:153]

---

## 🧪 Screenshots

Put these inside `screenshots/` so the links render on GitHub:

- Dataset loader:  
  ![NAS100 dataset loader](./screenshots/Nasdaq_dataset.jpg)

- Feature engineering (Formula):  
  ![Formula widget](./screenshots/formulas.jpg)

- Python Script logic:  
  ![Python Script widget](./screenshots/Python_script.jpg)

- Processed data table:  
  ![Processed data table](./screenshots/data_table_formula_applied.jpg)

- Test & Score summary:  
  ![Test and Score results](./screenshots/tests_and_scores.jpg)

- Confusion matrices:  
  ![Logistic Regression confusion matrix](./screenshots/confusion_matrix_logistic_regression.jpg)  
  ![Neural Network confusion matrix](./screenshots/confusion_matrix_neural_networks.jpg)  
  ![Random Forest confusion matrix](./screenshots/confusion_matrix_random_forest.jpg)  
  ![SVM confusion matrix](./screenshots/confusion_matrix_SVM.jpg)

- ROC curves:  
  ![ROC analysis Up](./screenshots/ROC_Analysis_up.jpg)  
  ![ROC analysis Down](./screenshots/ROC_Analysis_down.jpg)

---

## 🧠 Methodology (Research‑Style)

1. **Data Source**  
   - NASDAQ‑100 index OHLCV data from Kaggle NAS100 dataset [web:261][web:258].

2. **Preprocessing & Feature Engineering**  
   - Filter to a chosen timeframe and sampling interval (e.g., 15‑minute candles).  
   - Compute `body`, `upper_wick`, `lower_wick` via Formula.  
   - Construct `NextDayMove` labels using Python Script (Up/Down).

3. **Model Selection**  
   - Baseline tree‑based and kernel‑based models (Tree, Random Forest, SVM).  
   - Nonlinear Neural Network.  
   - Linear Logistic Regression as a benchmark.

4. **Evaluation**  
   - 5‑fold cross‑validation with Test & Score.  
   - Confusion Matrix and ROC Analysis for interpretability and diagnostics.

5. **Interpretation**  
   - Logistic Regression substantially outperforms other models on AUC, accuracy, F1, and MCC.  
   - Tree/Random Forest/SVM perform only slightly above random on this setup.  
   - Suggests that, under this labeling and feature definition, the decision boundary may be largely linear in the engineered feature space — but this requires further validation.

---

## ⚠️ Limitations & Future Work

Although the results for Logistic Regression look extremely strong, financial prediction is highly sensitive to:

- **Data leakage risk** (e.g., using overlapping windows or future information in features).
- **Temporal validation design** (rolling/forward‑chaining vs random shuffles).
- **Non‑stationarity** of markets across regimes.

Future research directions:

- Time‑ordered train/validation/test splits instead of random CV.
- Stress‑testing across different NASDAQ‑100 time periods.
- Comparing additional feature sets (multi‑candle patterns, volatility regimes, macro signals).
- Testing robustness on other indices (e.g., NIFTY, S&P 500) and asset classes.

---

## 🗃️ Repository Structure

Recommended layout:

```text
stock-pattern-orange/
├── README.md
├── stock_pattern_predictor.ows
├── logistic_regression_stock_model.pkcls
├── processed_stock_data.csv
├── raw_data_sample.csv
└── screenshots/
    ├── Nasdaq_dataset.jpg
    ├── formulas.jpg
    ├── Python_script.jpg
    ├── data_table_formula_applied.jpg
    ├── tests_and_scores.jpg
    ├── confusion_matrix_logistic_regression.jpg
    ├── confusion_matrix_neural_networks.jpg
    ├── confusion_matrix_random_forest.jpg
    ├── confusion_matrix_SVM.jpg
    ├── ROC_Analysis_up.jpg
    └── ROC_Analysis_down.jpg
```

---

## ⚙️ Reproducing the Workflow

### Prerequisites

- [Orange Data Mining](https://orangedatamining.com/) installed.
- Access to the Kaggle NASDAQ‑100 dataset CSV [web:258][web:261].

### Steps

1. **Open the workflow**

   - Launch Orange.
   - Open `stock_pattern_predictor.ows`. [web:190]

2. **Relink the dataset**

   - If prompted, point the File widget to your NAS100 CSV from Kaggle.

3. **Run the pipeline**

   - Check `Formula` for `body`, `upper_wick`, `lower_wick`.
   - Inspect the `Python Script` widget to confirm `NextDayMove` creation.
   - Open **Test & Score**, **Confusion Matrix**, and **ROC Analysis** widgets.

4. **Export artifacts**

   - Use **Save Data** to generate `processed_stock_data.csv`. [web:257]  
   - Use **Save Model** on Logistic Regression to export `logistic_regression_stock_model.pkcls`. [web:198]

---

## 🌐 GitHub & Deployment (Optional)

If you want this repo to function as a **research artifact**:

### Create & Push Repo

```bash
git init
git add .
git commit -m "Initial Orange NASDAQ-100 pattern predictor"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/stock-pattern-orange.git
git push -u origin main
```

If you see a “fetch first” error because GitHub already has a default README, run:

```bash
git pull origin main --rebase
git push -u origin main
```

---

## 👤 Author

**Tanmay Bhardwaj**

- 💼 [LinkedIn](https://www.linkedin.com/in/tanmay-bhardwaj-448481334/)
- 📧 [tanmaybhardwaj.jha@gmail.com](mailto:tanmaybhardwaj.jha@gmail.com)

---

<div align="center">

Made with 📊 & 🧠 by Tanmay Bhardwaj  

*Student research workflow on NASDAQ‑100 candlestick features using Orange Data Mining.*

</div>