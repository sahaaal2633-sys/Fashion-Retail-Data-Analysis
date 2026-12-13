# Fashion Retail Data Quality Audit & Exploratory Data Analysis

## 1. Project Overview

This project analyses fashion retail transaction data through data quality checks, data cleaning, and exploratory data analysis (EDA) using Python.

The objective is to identify data quality issues, prepare a reliable dataset, analyse sales and profit patterns, and communicate findings through clear visualisations.

**Dataset note:** This is a simulated dataset. The results demonstrate an analytical workflow and should not be interpreted as actual business performance.

## 2. Project Objectives

- Identify and remove exact duplicate records.
- Check missing values and validate numerical fields.
- Examine review ratings, dates, and financial consistency.
- Investigate potential outliers and high-revenue transactions.
- Explore revenue and profit across categories and products.
- Analyse payment methods, monthly and yearly trends, and review ratings.
- Communicate findings with charts and business insights.

## 3. Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook
- Visual Studio Code

## 4. Dataset Information

The project uses a simulated fashion retail transaction dataset with 20,418 original rows and 12 columns.

| File | Description |
|---|---|
| `Fashion_Retail_3Years.csv` | Original transaction dataset |
| `Fashion_Retail_3Years_Cleaned.csv` | Dataset after exact duplicate removal |
| `Fashion_Retail_Analysis.ipynb` | Data quality audit and EDA notebook |

After removing 278 exact duplicate rows, the cleaned dataset contains 20,140 rows.

## 5. Data Quality Audit

The notebook examines:

- Missing values.
- Exact duplicate records and duplicate removal.
- Numerical values and review ratings.
- Date consistency.
- Financial consistency.
- Potential outliers using the IQR method.
- High-revenue transactions and their distribution.

### Key data quality findings

- 278 exact duplicate rows were removed.
- No missing values were found in the dataset.
- No negative values were found in the main numerical fields checked.
- 1,923 records had a review rating of zero.
- Some financial calculations differed by up to £1, consistent with rounding differences.
- Potential high-value transactions were investigated and retained rather than automatically removed.

## 6. Exploratory Data Analysis

The EDA includes:

- Key business metrics.
- Revenue and profit by category.
- Top 10 most purchased products.
- Payment method analysis.
- Monthly and yearly revenue trends.
- Review rating analysis.

## 7. Visualisations

The following charts are generated from the notebook:

### Revenue by Category
![Revenue by Category](images/revenue-by-category.png)

### Profit by Category
![Profit by Category](images/profit-by-category.png)

### Top 10 Products
![Top 10 Products](images/top-10-products.png)

### Payment Method Analysis
![Payment Method Analysis](images/payment-method-analysis.png)

### Monthly Revenue Trend
![Monthly Revenue Trend](images/monthly-revenue-trend.png)

### Yearly Revenue Analysis
![Yearly Revenue Analysis](images/yearly-revenue-analysis.png)

### Review Rating Analysis
![Review Rating Analysis](images/review-rating-analysis.png)

## 8. Key Business Insights

Within this simulated dataset:

- Clothing generated the highest revenue and profit among product categories.
- Belt was the most frequently purchased product.
- Credit Card was the most commonly used payment method.
- November 2024 recorded the highest monthly revenue.
- 2024 recorded the highest yearly revenue.
- The average review rating was approximately 2.71.

These are observations about the generated dataset, not evidence of real-world retail behaviour or performance.

## 9. Project Structure

```text
Fashion-Retail-Data-Analysis/
├── Fashion_Retail_Analysis.ipynb
├── Fashion_Retail_3Years.csv
├── Fashion_Retail_3Years_Cleaned.csv
├── README.md
└── images/
    ├── revenue-by-category.png
    ├── profit-by-category.png
    ├── top-10-products.png
    ├── payment-method-analysis.png
    ├── monthly-revenue-trend.png
    ├── yearly-revenue-analysis.png
    └── review-rating-analysis.png
```

## 10. How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open `Fashion_Retail_Analysis.ipynb` in Jupyter Notebook or VS Code.
4. Run the notebook cells from top to bottom.

## 11. Conclusion

This project demonstrates a practical data analyst workflow: inspecting raw data, identifying and addressing data quality issues, validating fields, performing exploratory analysis, and communicating findings through visualisations.

**Limitation:** The dataset is simulated. The patterns and findings are intended to demonstrate the analysis process and should not be treated as actual retail business results.
