# Summary Report: Customer Data Preprocessing

## 1. Theory
Data preprocessing cleans raw data and makes it suitable for a Machine Learning model. This is a binary classification problem: `purchased` (1 = bought, 0 = not bought).

## 2. Techniques Used
- **Data loading:** CSV, JSON, SQL (SQLite) and API, merged on `customer_id` and `product_id`.
- **EDA:** histograms, skewness, profiling, correlation, boxplot, pairplot, heatmap.
- **Missing values:** Simple, Most Frequent, Missing Indicator + Random Sample, KNN, MICE, Complete Case.
- **Outliers:** Z-score, IQR, Percentile, Winsorization.
- **Features:** date features, mixed ID split, Label / One Hot / Ordinal encoding, binning, binarization.
- **Scaling and transforms:** 5 scalers, ColumnTransformer, FunctionTransformer, PowerTransformer.

## 3. Observations

### 3.1 Biggest Issues with the Raw Data
- Missing values (out of 100 customers): income 12, city 6, age 5, gender 5.
- `price` is highly skewed (4.26) and has outliers. Box-Cox / Yeo-Johnson reduced the skew to -0.03.
- Mixed IDs (`CUST001`) and dates stored as text.
- API details cover only 30 users, so they were dropped from the final CSV.

### 3.2 Which Imputation Worked Best?
Some real income values were hidden (15%, 50 runs) and RMSE was measured (lower is better): MICE 12486, Median 12499, KNN 13445, Random 17425. **MICE and Median performed almost equally.** Median was used in the final data because it is simpler.

### 3.3 Which Scaling Worked Best?
Logistic Regression, 5-fold (grouped by customer), features age, income, price, quantity: MaxAbs 0.684, MinMax 0.682, Robust 0.672, Standard 0.670, Normalizer 0.528. **MaxAbs and MinMax were slightly ahead**, but the difference is very small. Normalizer performed poorly because it scales each row, so income dominates the other values.

## 4. Limitations
- The data is sample data created for practice, and `purchased` was linked to income.
- `last_purchase_date`, `days_since_last_purchase`, `total_purchases`, `purchase_per_day` and `frequent_buyer` are derived from the target and must not be used as model features (data leakage).
- Imputation and scaling in the final CSV were fitted on the full data. For modelling, fit them on training data only.
