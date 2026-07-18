# Stock Pattern Predictor with Orange Data Mining

An Orange Data Mining workflow for predicting short-horizon stock direction from candlestick-engineered features using intraday NASDAQ-style market data. The workflow builds `body`, `upper_wick`, and `lower_wick` features, creates a binary `NextDayMove` target, and compares multiple classification models inside Orange. In the current results, Logistic Regression is the strongest model, with AUC 0.996, accuracy 0.978, F1 0.978, and MCC 0.955 [web:198][file:153].

## Overview

This project explores whether simple candlestick-derived numerical features can help predict whether the next move is **Up** or **Down**. The complete pipeline was built visually in Orange Data Mining using File, Formula, Python Script, Test & Score, Confusion Matrix, ROC Analysis, Save Data, and Save Model widgets [web:190][web:199][web:198].

## Dataset

The workflow uses intraday market data loaded from `15m_data.csv`, with 206,703 rows and no missing values reported in the Orange file loader [file:157]. The raw columns visible in Orange are `Open`, `High`, `Low`, `Close`, `Volume`, `TickVol`, and `DateTime` as a meta attribute [file:157].

## Feature Engineering

The following engineered candlestick features were created in Orange's Formula widget [file:156]:

- `body = abs(Close - Open)`
- `upper_wick = High - max(Open, Close)`
- `lower_wick = min(Open, Close) - Low`

The Python Script widget then generated the target variable `NextDayMove` with two classes: `Down` and `Up`, and built the final processed dataset used for evaluation [file:155][file:154]. After processing, the Orange data table shows 206,702 instances, 10 features, a target variable with 2 values, and 1 meta attribute [file:154].

## Orange Workflow

The final Orange pipeline can be arranged like this:

```text
File → Formula → Python Script → Test & Score
                       │
                       ├──→ Save Data
                       │        └── processed_stock_data.csv
                       │
                       └──→ Logistic Regression ───→ Save Model
                                                    └── logistic_regression_stock_model.pkcls
```

Additional evaluation connections:

```text
Tree ────────────────┐
Random Forest ───────┤
Neural Network ──────┤
Logistic Regression ─┤→ Test & Score → Confusion Matrix
SVM ─────────────────┘                └→ ROC Analysis
```

Orange workflows can be saved as `.ows` files for reuse and sharing, while trained models can be exported with Save Model and datasets with Save Data [web:190][web:197][web:198][web:199].

## Models Evaluated

The following models were compared in Orange Test & Score [file:153]:

- SVM
- Tree
- Random Forest
- Neural Network
- Logistic Regression

## Results

### Test & Score Summary

| Model | AUC | CA | F1 | Precision | Recall | MCC |
|---|---:|---:|---:|---:|---:|---:|
| SVM | 0.501 | 0.504 | 0.502 | 0.502 | 0.504 | 0.002 |
| Tree | 0.536 | 0.534 | 0.533 | 0.533 | 0.534 | 0.064 |
| Random Forest | 0.572 | 0.552 | 0.551 | 0.551 | 0.552 | 0.100 |
| Neural Network | 0.898 | 0.807 | 0.807 | 0.807 | 0.807 | 0.614 |
| Logistic Regression | 0.996 | 0.978 | 0.978 | 0.978 | 0.978 | 0.955 |

These results come directly from the Orange Test & Score widget with 5-fold cross-validation visible in the shared screenshot [file:153].

### Confusion Matrix Highlights

#### Logistic Regression

- True Down predicted as Down: 106,795 [file:149]
- True Down predicted as Up: 1,196 [file:149]
- True Up predicted as Down: 3,447 [file:149]
- True Up predicted as Up: 95,264 [file:149]

#### Neural Network

- True Down predicted as Down: 89,608 [file:152]
- True Down predicted as Up: 18,383 [file:152]
- True Up predicted as Down: 21,447 [file:152]
- True Up predicted as Up: 77,264 [file:152]

#### Random Forest

- True Down predicted as Down: 65,370 [file:151]
- True Down predicted as Up: 42,621 [file:151]
- True Up predicted as Down: 49,942 [file:151]
- True Up predicted as Up: 48,769 [file:151]

#### SVM

- True Down predicted as Down: 61,719 [file:150]
- True Down predicted as Up: 46,272 [file:150]
- True Up predicted as Down: 56,229 [file:150]
- True Up predicted as Up: 42,482 [file:150]

### ROC Analysis

The ROC plots for both target classes show Logistic Regression closest to the top-left corner, with Neural Network clearly second and the remaining models much closer to the diagonal [file:147][file:148]. This matches the Test & Score table and supports the conclusion that Logistic Regression is the strongest model in the current workflow [file:153].

## Saved Outputs

To make this repository complete and reusable, save the following files from Orange:

- `stock_pattern_predictor.ows` — the full Orange workflow [web:190]
- `processed_stock_data.csv` — the processed dataset exported from the Python Script output through Save Data [web:199]
- `logistic_regression_stock_model.pkcls` — the trained Logistic Regression model exported through Save Model [web:198][web:197]

## How to Generate the Saved Files

### 1. Save the Orange workflow

In Orange, go to **File → Save** and save the workflow as:

```text
stock_pattern_predictor.ows
```

Orange workflows save the widget structure and settings, but the original data file should also be kept alongside the workflow for reproducibility [web:190].

### 2. Save `processed_stock_data.csv`

Connect:

```text
Python Script → Save Data
```

Then open **Save Data**, choose CSV format, and save the file as:

```text
processed_stock_data.csv
```

The Save Data widget exports the dataset received on its input channel to a file such as CSV [web:199][web:219].

### 3. Save `logistic_regression_stock_model.pkcls`

Connect:

```text
Python Script → Logistic Regression → Save Model
```

Then open **Save Model** and save the trained model as:

```text
logistic_regression_stock_model.pkcls
```

Save Model stores the trained model so it can be loaded again in Orange or reused later [web:198][web:197][web:200].

## Repository Structure

Use this folder structure before pushing to GitHub:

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

## Image Links

If the screenshots are placed inside a `screenshots/` folder, the following Markdown image links will work directly on GitHub:

### Dataset loader

![Nasdaq dataset loader](screenshots/Nasdaq_dataset.jpg)

### Formula widget

![Formula widget](screenshots/formulas.jpg)

### Python Script widget

![Python Script widget](screenshots/Python_script.jpg)

### Processed data table

![Processed data table](screenshots/data_table_formula_applied.jpg)

### Test and Score results

![Test and Score results](screenshots/tests_and_scores.jpg)

### Logistic Regression confusion matrix

![Logistic Regression confusion matrix](screenshots/confusion_matrix_logistic_regression.jpg)

### Neural Network confusion matrix

![Neural Network confusion matrix](screenshots/confusion_matrix_neural_networks.jpg)

### Random Forest confusion matrix

![Random Forest confusion matrix](screenshots/confusion_matrix_random_forest.jpg)

### SVM confusion matrix

![SVM confusion matrix](screenshots/confusion_matrix_SVM.jpg)

### ROC analysis for Up

![ROC analysis Up](screenshots/ROC_Analysis_up.jpg)

### ROC analysis for Down

![ROC analysis Down](screenshots/ROC_Analysis_down.jpg)

## How to Push to GitHub

### Option 1: Browser upload

1. Create a new public repository on GitHub named `stock-pattern-orange` [web:210].
2. Open the repository and click **Add file → Upload files** [web:207].
3. Drag your full folder contents into the upload area.
4. Commit the files with a message like `Initial Orange workflow upload` [web:207].

### Option 2: Git commands

Open terminal in your project folder and run:

```bash
git init
git add .
git commit -m "Initial Orange workflow upload"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/stock-pattern-orange.git
git push -u origin main
```

This is the standard way to push an existing local folder to a new GitHub repository [web:204][web:205][web:212].

## Reproducibility Notes

The workflow currently uses intraday data and engineered candlestick features to predict `NextDayMove`, but the unusually strong Logistic Regression result should still be interpreted carefully until the workflow is tested for leakage and temporal-split robustness [file:153]. In financial ML, strong cross-validation results can sometimes be inflated if future information is accidentally encoded into the features or validation design, so further out-of-sample testing is a sensible next step [file:153].

## Opening the Project in Orange

1. Install Orange Data Mining.
2. Open `stock_pattern_predictor.ows`.
3. Make sure the data file path is correct if Orange asks you to relink the CSV.
4. Run the workflow.
5. Open Test & Score, Confusion Matrix, and ROC Analysis to inspect results.

## Project Summary

This repository contains an Orange Data Mining workflow for stock-direction prediction using candlestick-style feature engineering on intraday NASDAQ data. Among the tested models, Logistic Regression performed best, followed by Neural Network, while Random Forest, Tree, and SVM performed much worse on the current setup [file:153].
