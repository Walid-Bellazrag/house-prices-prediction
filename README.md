# House Price Prediction

Predicts house sale prices from 79 characteristics (size, quality, location, age).

**Result:** RMSE on log price of **0.110** in 5-fold cross-validation, against **0.399** for a baseline that always predicts the average. The median error is about **5%** of the price.

| Model | RMSE (log) |
|---|---|
| Average of Ridge, Lasso and Gradient Boosting | 0.1100 |
| Lasso | 0.1122 |
| Ridge | 0.1149 |
| Gradient Boosting | 0.1152 |
| Random Forest | 0.1305 |
| Baseline (average price) | 0.3993 |

## Data
[Kaggle: House Prices, Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data). The data is not included. Download `train.csv` and `test.csv` into a `data/` folder.

## Method
- Log-transform of the target
- Missing values that mean "none" filled as such; other gaps filled inside the pipeline to avoid data leakage
- New features: total surface, total bathrooms, house age, years since renovation
- Models compared with 5-fold cross-validation

## Limits
- Two unusual training sales were removed. With them, the score is 0.1325 instead of 0.1100.
- The best model was chosen on the same cross-validation scores it reports, and its lead over Lasso is small.
- The model extrapolates badly on rare cases: one very large test house is predicted at about $1.3M, well above any training price.
- One town (Ames, Iowa), sales from 2006 to 2010.

## How to run
Requires **Python 3.12+** (tested on Python 3.14). Create a virtual environment and install the pinned packages:
```
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```
Then open `house_prices.ipynb` and run all cells (a few minutes).
