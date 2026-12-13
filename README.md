# Fashion Retail Data Quality Audit & Exploratory Data Analysis

## 1. Project Overview

This project focuses on analysing fashion retail transaction data through data quality checks, data cleaning, and exploratory data analysis (EDA).

The objective is to identify data quality issues, prepare a reliable dataset, analyse sales and profit patterns, and communicate meaningful findings using Python.

**Note:** The dataset is simulated and should not be interpreted as actual business performance.

## 2. Project Objectives

- Identify and handle duplicate records.
- Check missing values and numerical data quality.
- Validate dates and financial calculations.
- Identify and investigate potential outliers.
- Analyse revenue, profit, products, categories, and payment methods.
- Generate business insights from the cleaned dataset.

## 3. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- VS Code

## 4. Dataset Information

The project uses a simulated fashion retail transaction dataset.

| File | Description |
|---|---|
| `Fashion_Retail_3Years.csv` | Original dataset |
| `Fashion_Retail_3Years_Cleaned.csv` | Cleaned dataset after duplicate removal |
| `Fashion_Retail_Analysis.ipynb` | Data quality audit and EDA notebook |

The original dataset contains 20,418 rows and 12 columns.

After removing duplicate records, the cleaned dataset contains 20,140 rows.

## 5. Data Quality Checks

The following checks were performed:

- Missing value analysis.
- Duplicate record identification and removal.
- Numerical data validation.
- Review rating analysis.
- Date validation.
- Financial consistency checks.
- Outlier detection using the IQR method.
- High-revenue transaction analysis.

### Key Data Quality Findings

- 278 duplicate records were identified and removed.
- No missing values were found in the dataset.
- No negative values were identified in the main numerical fields checked.
- 1,923 records contained zero review ratings.
- Financial calculations showed small rounding differences of up to £1 in some records.
- Potential high-value transactions were investigated and retained for analysis.

## 6. Exploratory Data Analysis

The EDA covered:

- Key business metrics.
- Revenue by category.
- Profit by category.
- Top 10 most purchased products.
- Payment method analysis.
- Monthly revenue trends.
- Yearly revenue analysis.
- Review rating analysis.

## 7. Key Business Insights

- Clothing generated the highest revenue and profit among the product categories.
- Belt was the most frequently purchased product.
- Credit Card was the most commonly used payment method.
- November 2024 recorded the highest monthly revenue.
- 2024 recorded the highest yearly revenue.
- The average review rating was approximately 2.71.

These findings describe the simulated dataset and do not represent actual retail business performance.

## 8. Project Structure

```text
Fashion-Retail-Data-Analysis/
│
├── Fashion_Retail_Analysis.ipynb
├── Fashion_Retail_3Years.csv
├── Fashion_Retail_3Years_Cleaned.csv
└── README.md
```

## 9. How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open `Fashion_Retail_Analysis.ipynb` in Jupyter Notebook or VS Code.
4. Run all notebook cells to reproduce the analysis.

## 10. Conclusion

This project demonstrates a practical data analyst workflow, from inspecting raw data and identifying quality issues to cleaning data, performing exploratory analysis, and communicating business findings.

It provides hands-on experience with Python-based data cleaning, validation, analysis, and visualisation.
