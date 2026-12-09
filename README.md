# customer-churn-analysis
Exploratory Data Analysis of customer churn using Python, Pandas and Matplotlib.

# 📊 Customer Churn Analysis

## 📌 Project Overview

Customer churn occurs when customers stop using a company's products or services. Understanding why customers leave helps businesses improve customer satisfaction and retention.

This project focuses on analyzing customer data to identify patterns and factors associated with customer churn using Python and Exploratory Data Analysis (EDA).

## 🎯 Project Objectives

- Analyze customer churn and retention rates.
- Identify patterns in customer subscription cancellations.
- Study the relationship between contract types and churn.
- Analyze customer tenure and payment methods.
- Examine how monthly charges relate to churn.
- Provide recommendations to improve customer retention.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Google Colab** – Development environment
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization

## 📂 Dataset Description

The project uses `telecom_customers.csv`, containing 7,043 customer records and 16 columns.

Important features include:

- Customer ID
- Gender
- Senior Citizen
- Partner and Dependents
- Tenure Months
- Contract Type
- Internet Service
- Payment Method
- Monthly Charges
- Total Charges
- Churn Status

## 🔍 Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Preprocessing
3. Missing Value and Duplicate Analysis
4. Overall Churn Rate Calculation
5. Customer Segmentation
6. Exploratory Data Analysis
7. Data Visualization
8. Key Findings and Business Recommendations

## 📈 Key Findings

Based on the analysis:

- **Total Customers:** 7,043
- **Churned Customers:** 1,855
- **Retained Customers:** 5,188
- **Overall Churn Rate:** 26.34%
- **Retention Rate:** 73.66%

### Important Observations

**1. Contract Type**

Customers with month-to-month contracts have a churn rate of 41.92%, compared with 3.76% for customers with two-year contracts.

**2. Customer Tenure**

Customers in their first 12 months have a churn rate of 42.75%, while customers with 49–72 months of tenure have a churn rate of 8.05%.

**3. Monthly Charges**

Customers in the highest monthly-charge group have a churn rate of 37.48%, compared with 10.22% in the lowest-charge group.

**4. Payment Method**

Customers using manual net banking have a churn rate of 30.95%, while UPI AutoPay customers have a churn rate of 22.36%.

## 💡 Business Recommendations

- Encourage long-term subscriptions through suitable discounts and loyalty benefits.
- Improve customer onboarding and support during the first year.
- Offer affordable plans and transparent billing.
- Monitor customer engagement and identify customers who may be at risk of leaving.

These recommendations are based on observed patterns and should be tested before implementation.

## 📊 Project Visualizations

The project includes visualizations for:

- Churn by Contract Type
- Churn by Customer Tenure
- Churn by Payment Method
- Churn by Monthly Charges

## 📁 Repository Structure

```text
customer-churn-analysis/
│
├── Customer_Churn_Analysis.ipynb
├── contract_churn.png
├── tenure_churn.png
├── payment_churn.png
├── monthly_charges_churn.png
├── contract_analysis.csv
├── tenure_analysis.csv
├── payment_analysis.csv
├── charges_analysis.csv
├── factor_summary.csv
└── README.md
```

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open `Customer_Churn_Analysis.ipynb` in Google Colab.
3. Upload the `telecom_customers.csv` dataset when prompted.
4. Run the notebook cells in sequence.
5. Explore the analysis results and visualizations.

## 👩‍💻 Author

**AIML Student**

Project Domain: Data Analytics

