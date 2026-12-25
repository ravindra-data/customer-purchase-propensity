# 🛒 Customer Purchase Propensity

![Python](https://img.shields.io/badge/Python-3.13_or_lower-blue)
![Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Preprocessing-f7931e)

An end-to-end data cleaning and feature engineering pipeline that prepares customer purchase data for predicting **whether a customer will buy a product**.

## 📌 Table of Contents
- [Problem Statement](#-problem-statement)
- [Project Structure](#-project-structure)
- [Data Sources](#-data-sources)
- [Pipeline](#-pipeline)
- [Key Results](#-key-results)
- [Getting Started](#-getting-started)
- [Limitations](#-limitations)

## 🎯 Problem Statement
This is a **binary classification** problem. The target column is `purchased` (1 = bought, 0 = not bought). This project covers data preparation; it does not deliver a final trained model.

## 📂 Project Structure
```
customer-purchase-propensity/
│
├── Customer_Purchase_Propensity.ipynb   # Complete pipeline (Step 1-10)
├── customers.csv                        # Customer demographics
├── transactions.json                    # Transaction records
├── products.sql                         # Product table (SQLite)
├── processed_customer_data.csv          # Final processed output
├── EDA_Report.html                      # Automated profiling report
├── Summary_Report.md                    # Theory and observations
├── README.md                            # Project documentation
└── .gitignore                           # Files excluded from Git
```

## 🗃️ Data Sources
| Source | Format | Content |
|---|---|---|
| `customers.csv` | CSV | 100 customers |
| `transactions.json` | JSON | 500 transactions |
| `products.sql` | SQL | 20 products |
| [DummyJSON Users](https://dummyjson.com/users) | API | Additional user details (30 users) |

Datasets are merged on `customer_id` and `product_id`.

## ⚙️ Pipeline
| Step | Stage | Techniques |
|---|---|---|
| 1 | Problem Framing | Data analysis and project planning |
| 2 | Data Import | CSV, JSON, SQL, API, merging |
| 3 | EDA | Univariate, bivariate, multivariate, profiling |
| 4 | Missing Data | Simple, Mode, Random Sample, KNN, MICE, Complete Case |
| 5 | Outliers | Z-score, IQR, Percentile, Winsorization |
| 6 | Date and Mixed Variables | Datetime features, ID splitting |
| 7 | Encoding | Label, One Hot, Ordinal, Binning |
| 8 | Scaling | Standard, MinMax, MaxAbs, Robust, Normalizer |
| 9 | Feature Construction | Function and Power Transformers, binarization |
| 10 | Final Output | Method comparison and CSV export |

## 📊 Key Results
| Area | Finding |
|---|---|
| Skewness | `price` reduced from 4.26 to -0.03 (Box-Cox, Yeo-Johnson) |
| Imputation (RMSE on `income`) | MICE 12486 and Median 12499, almost equal |
| Scaling (Logistic Regression accuracy) | MaxAbs 0.684 and MinMax 0.682, slightly ahead |

See [Summary_Report.md](Summary_Report.md) for details.

## 🚀 Getting Started
```bash
git clone https://github.com/ravindra-data/customer-purchase-propensity.git
cd customer-purchase-propensity
pip install pandas numpy requests matplotlib seaborn scikit-learn fg-data-profiling jupyter
jupyter notebook Customer_Purchase_Propensity.ipynb
```
Click **Run All**. An internet connection is required for the API.

## ⚠️ Limitations
- The data is sample data created for practice, and `purchased` was linked to income.
- `last_purchase_date`, `days_since_last_purchase`, `total_purchases`, `purchase_per_day` and `frequent_buyer` are derived from the target and must not be used as model features.
- Imputation and scaling were fitted on the full data. For modelling, fit them on training data only.
