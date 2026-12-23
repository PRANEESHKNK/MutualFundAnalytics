# Mutual Fund Analytics & Recommendation System

A data-driven mutual fund analytics project built using **Python, SQL, Pandas and SQLite** to analyse mutual fund performance, evaluate investment risk, and generate rule-based recommendations.

## Overview

The Mutual Fund Analytics & Recommendation System analyses mutual fund NAV (Net Asset Value) data and investor transaction records to derive meaningful insights into fund performance, risk and investment trends.

The project combines data engineering, financial analytics and SQL-based data modelling to transform raw financial data into structured insights that can support informed investment decisions.

## Key Features

- **Fund Performance Analysis:** Analyse NAV trends and compare mutual fund schemes.
- **Risk Analysis:** Evaluate investment risk using financial metrics such as Sharpe Ratio and Value at Risk (VaR), where implemented.
- **Investor Analytics:** Explore investor transaction patterns and SIP-related trends.
- **AUM and SIP Analysis:** Examine assets under management and systematic investment plan inflows.
- **Recommendation Engine:** Generate rule-based fund recommendations using risk grades and Sharpe Ratio.
- **Data Warehousing:** Organise financial data using a relational star-schema design.

## Dataset

The project works with:

| Data component | Approximate volume |
|---|---:|
| Mutual fund schemes | 40 |
| NAV records | 46,000+ |
| Investor transactions | 32,000+ |

The data supports fund-level performance analysis and investor-level analytical queries.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data processing and analytics |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical computations |
| SQL | Analytical queries and aggregations |
| SQLite | Relational database |
| SQLAlchemy | Database connectivity and operations |
| Matplotlib / Seaborn | Data visualisation |

## Data Warehouse Design

The project uses a **Star Schema** to organise financial data for analytical querying.

The database separates transactional and descriptive information into fact and dimension tables.

This structure helps simplify analytical queries and supports reporting across different dimensions, such as fund schemes and investor transactions.

## Analytical Workflow

1. **Data Collection:** Load mutual fund NAV, scheme and investor transaction data.
2. **Data Cleaning:** Handle missing values, inconsistent records and data types.
3. **Data Transformation:** Prepare structured datasets for financial analysis.
4. **Database Modelling:** Store the processed data in SQLite using a star-schema structure.
5. **Exploratory Data Analysis:** Examine NAV trends, fund performance and transaction patterns.
6. **Risk and Performance Evaluation:** Calculate relevant financial metrics.
7. **Recommendation Generation:** Apply risk-based rules to identify suitable fund schemes.

## Recommendation Methodology

The recommendation component uses a rule-based approach to identify potentially suitable mutual fund schemes.

It considers factors such as:

- Investor risk grade
- Fund performance
- Sharpe Ratio

Recommendations are intended as analytical suggestions, not personalised financial advice or guaranteed investment outcomes.

## Key Learning Outcomes

- Working with structured financial datasets.
- Applying Python and SQL to real-world analytical problems.
- Designing relational databases using star-schema concepts.
- Performing exploratory data analysis and financial metric calculations.
- Translating analytical results into rule-based recommendations.
- Understanding how data modelling supports downstream analytics.

## Project Structure

```text
Mutual-Fund-Analytics/
│
├── data/
│   ├── nav_data/
│   ├── scheme_data/
│   └── transaction_data/
│
├── notebooks/
│   └── analysis.ipynb
│
├── src/
│   ├── data_cleaning.py
│   ├── analytics.py
│   └── recommendation.py
│
├── database/
│   └── mutual_fund.db
│
├── requirements.txt
└── README.md
```

*The structure above is a suggested organisation; adjust it to match the actual repository.*

## Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd Mutual-Fund-Analytics
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the analysis

Open the relevant Jupyter Notebook or run the project scripts according to the repository structure.

## Future Improvements

- Develop a more advanced recommendation engine.
- Incorporate additional investor profiling features.
- Build an interactive analytics dashboard.
- Add automated data validation and pipeline monitoring.
- Evaluate recommendation quality using suitable metrics.

## Disclaimer

This project is developed for educational and analytical purposes. Its outputs should not be treated as financial or investment advice.
