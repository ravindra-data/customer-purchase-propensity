# Customer Purchase Propensity

A data cleaning and feature engineering pipeline that prepares customer purchase data for a binary classification problem: **will the customer buy the product?**

Target column: `purchased` (1 = bought, 0 = not bought)

## Files

| File | Description |
|---|---|
| `DataPreprocessing.ipynb` | Complete pipeline, Step 1 to Step 10 |
| `customers.csv` | Customer demographics (100 customers) |
| `transactions.json` | Transaction records |
| `products.sql` | Product table, loaded with SQLite |
| `processed_customer_data.csv` | Final output (500 rows, 57 columns) |
| `EDA_Report.html` | Automated profiling report |
| `Summary_Report.md` | Theory and observations |

Additional user details come from the API: https://dummyjson.com/users

## Pipeline

1. Project planning and problem framing
2. Data import and merging (`customer_id`, `product_id`)
3. Exploratory data analysis: univariate, bivariate, multivariate
4. Missing data: Simple, Most Frequent, Random Sample, KNN, MICE, Complete Case
5. Outliers: Z-score, IQR, Percentile, Winsorization
6. Date/time and mixed variables
7. Encoding: Label, One Hot, Ordinal, Binning
8. Scaling: Standard, MinMax, MaxAbs, Robust, Normalizer, ColumnTransformer
9. Feature construction and transformation
10. Comparison and final export

## How to Run

Use Python 3.13 or lower.

```bash
pip install pandas numpy requests matplotlib seaborn scikit-learn fg-data-profiling jupyter
jupyter notebook DataPreprocessing.ipynb
```

Then click **Run All**. An internet connection is needed for the API.

## Key Results

- `price` was highly skewed (4.26); Box-Cox and Yeo-Johnson reduced it to -0.03.
- Imputation error on `income` (RMSE): MICE 12486 and Median 12499 were almost equal.
- Scaling accuracy (Logistic Regression): MaxAbs 0.684 and MinMax 0.682 were slightly ahead.

## Limitations

- The data is sample data created for practice, and `purchased` was linked to income.
- `last_purchase_date`, `days_since_last_purchase`, `total_purchases`, `purchase_per_day` and `frequent_buyer` are derived from the target. Do not use them as model features.
- Imputation and scaling were fitted on the full data. For modelling, fit them on training data only.