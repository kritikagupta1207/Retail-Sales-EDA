# Retail Sales Exploratory Data Analysis (EDA)

An Exploratory Data Analysis (EDA) project completed during a college Data Analytics workshop. This project analyzes retail transaction data using Python to clean missing values, compute key business metrics, and visualize sales performance across departments, regions, payment methods, and discount tiers.

## 📊 Dataset Overview
The dataset (`sales_data.csv`) contains **1,000 retail transactions** across **11 columns** spanning from **January 1, 2023, to February 11, 2023**:
- **Transaction Details:** `Transaction_ID`, `Date`
- **Product & Pricing:** `Department`, `Units_Sold`, `Unit_Price`, `Discount_Percent`, `Total_Amount`, `Final_Amount`
- **Customer & Location:** `Payment_Method`, `Region`, `Customer_Rating`

## 🛠️ Tech Stack
- **Language:** Python 3
- **Libraries:** 
  - `pandas` (Data manipulation, cleaning, and aggregation)
  - `matplotlib` & `seaborn` (Data visualization)
  - `Jupyter Notebook` (Interactive analysis)

## 🔍 Analysis Workflow & Key Insights

### 1. Data Cleaning & Feature Engineering
- Handled **15 missing values** in the `Payment_Method` column by imputing them as `'Unknown'`.
- Verified zero duplicate records across the dataset.
- Converted `Date` to `datetime64` format and extracted a `Month` feature (`2023-01` and `2023-02`) for time-based comparison.

### 2. Key Performance Indicators (KPIs)
- **Total Transactions:** 1,000
- **Total Units Sold:** 4,986 units
- **Total Revenue (Final Amount):** ₹15,333,617.50
- **Average Order Value (AOV):** ₹15,333.62
- **Average Customer Rating:** 3.69 / 5.0

### 3. Visual Explorations
- **Department-wise Sales:** **Clothing** (₹4.22M) and **Electronics** (₹4.17M) lead revenue generation, followed by Home & Kitchen, Books, and Beauty.
- **Regional Distribution:** **South** recorded the highest transaction volume (227 orders), followed by North (203) and Central (198).
- **Payment Preferences:** **Net Banking** (217 transactions) is the most popular payment mode, closely followed by Cash (198) and UPI (196).
- **Discount Impact:** Nearly **40%** of orders (399 transactions) occurred at 0% discount, while 10% was the most common promotional discount tier (220 transactions).
- **Monthly Comparison:** January 2023 generated ₹12.11M compared to ₹3.22M in the partial month of February 2023.

## 📁 Repository Structure
```text
├── saleseda.ipynb      # Main Jupyter Notebook with code, outputs, and charts
├── sales_data.csv      # Raw dataset used for analysis
└── README.md           # Project documentation
