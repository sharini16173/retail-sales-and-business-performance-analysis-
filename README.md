# 🛒 Retail Sales & Business Performance Analysis (Python & Streamlit)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white)
![Excel](https://img.shields.io/badge/Excel_Automation-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

---

## 🔗  Live Demo & Preview
🌐 **Live App:** [View Live Streamlit Dashboard](https://sales-data-analysis-and-business-insights-5yjtsyxwqypgfaxl5hgx.streamlit.app/)

---


## 📂 Repository Structure

    retail-sales-and-business-performance-analysis-/
    ├── Superstore_sales_Analysis.ipynb      # End-to-end EDA, KPI & automated reporting notebook
    ├── app.py                               # Interactive Streamlit dashboard application
    ├── data/
    │   └── Sample - Superstore.csv          # Raw retail dataset (9,994 records)
    ├── outputs/
    │   ├── cleaned_sales.csv                # Transformed dataset with engineered features
    │   ├── sales_analysis.xlsx              # Automated 8-sheet Excel workbook (openpyxl)
    │   └── sales_report_v2.pdf              # Automated executive PDF report (ReportLab)
    └── README.md                            # Complete project documentation

---

## 📌 Executive Summary
This end-to-end Retail Analytics project evaluates **9,994 transaction records** across **5,009 orders** and **793 customers** (2014–2017), representing **$2.30M in total revenue** and **$286.40K in net profit** (**12.47% profit margin**). Built in **Python** and deployed via an interactive **Streamlit** dashboard, the workflow also automates **multi-sheet Excel reporting (`openpyxl`)** and **executive PDF report generation (`ReportLab`)** to help retail stakeholders eliminate discount-driven losses, fix low-margin categories, and plan for Q4 demand surges.

---

## 🎯 Business Problem & Objectives
High sales volume does not guarantee profitability. Retail businesses frequently lose margin through aggressive discounting and underperforming product lines without realizing where profits are leaking.

### Key Business Questions Solved
1. **Overall Health:** What are the core revenue, profit, AOV, and customer retention benchmarks across the 4-year period?
2. **Discount Leakage:** At what exact discount threshold do orders turn unprofitable?
3. **Category & Sub-Category Profitability:** Which product lines drive profit versus drain margin despite strong sales?
4. **Regional & Segment Performance:** Which geographic regions and customer segments generate the highest returns?
5. **Seasonality & Growth:** Which months consistently drive peak revenue, and how do orders and customers fluctuate month-over-month?

---

## 🛠️ End-to-End Technical Contributions

### 1. Data Cleaning & Feature Engineering (Pandas)
- Audited **9,994 rows × 21 columns** for missing values (0 nulls), duplicates (0 duplicates), and invalid sales/quantity entries.
- Parsed string dates (`Order Date`, `Ship Date`) into datetime objects and engineered analytical features:
  - `Year`, `Month`, `Month Name`, and `Year-Month` for time-series and MoM growth tracking.
  - `Shipping Days` (`Ship Date - Order Date`) to measure fulfillment duration.
  - `Profit Status` (`Profit` vs. `Loss`) to isolate the **1,022 loss-making orders**.

### 2. Interactive Dashboard Deployment (Streamlit)
- Built and deployed an interactive **Streamlit** web application allowing stakeholders to dynamically filter sales, profit, and margin KPIs across years, regions, and product categories without touching code.

### 3. Exploratory Analysis & Visualization (Matplotlib & Seaborn)
- Conducted deep-dive EDA covering monthly sales trends, category/region comparisons, sub-category profitability, sales distribution, and discount-to-profit correlation.
- Evaluated customer retention in the latest year (**2017**), identifying **693 active customers** and **100 inactive/churned customers**.

### 4. Automated Multi-Format Reporting (Excel & PDF)
- **Automated Excel Workbook (`openpyxl`):** Programmatically exported an **8-sheet business workbook** (`Cleaned Data`, `KPIs`, `Category Analysis`, `Region Analysis`, `Monthly Sales`, `Subcategory Profit`, `Monthly KPIs`, and `Top Customers`).
- **Automated PDF Report (`ReportLab`):** Built a Python pipeline that compiles executive KPIs, embedded Matplotlib/Seaborn charts, key findings, and strategic recommendations directly into a stakeholder-ready PDF (`sales_report_v2.pdf`).

---

## 📈 Business Performance Benchmarks

### Core Executive KPIs

| KPI | Value |
| :--- | :---: |
| **Total Sales** | **$2,297,200.86** |
| **Total Profit** | **$286,397.02** |
| **Overall Profit Margin** | **12.47%** |
| **Total Orders** | **5,009** |
| **Total Units Sold** | **37,873** |
| **Average Order Value (AOV)** | **$458.61** |
| **Average Profit per Order** | **$57.18** |
| **Total Customers** | **793** *(693 Active in 2017 / 100 Inactive)* |
| **Loss-Making Orders** | **1,022** *(20.4% of all orders)* |

### Category Profitability Breakdown

| Category | Total Sales | Total Profit | Profit Margin | Units Sold |
| :--- | :---: | :---: | :---: | :---: |
| **Technology** | **$836,154.03** | **$145,454.95** | **17.40%** | 6,939 |
| **Office Supplies** | $719,047.03 | $122,490.80 | 17.04% | 22,906 |
| **Furniture** | $741,999.80 | $18,451.27 | **2.49%** | 8,028 |

### Regional Performance Breakdown

| Region | Total Sales | Total Profit |
| :--- | :---: | :---: |
| **West** | **$725,457.82** | **$108,418.45** |
| **East** | $678,781.24 | $91,522.78 |
| **Central** | $501,239.89 | $39,706.36 |
| **South** | $391,721.91 | $46,749.43 |

---

## 🔍 Deep-Dive Analytical Findings

### 1. The 30% Discount Cliff (Primary Profit Leak)
- Orders with **0% discount** generated **$320,987.60** in profit, and **20% discount** orders remained profitable (**$90,337.31**).
- However, **every discount tier of 30% or higher resulted in net losses**—including **30% (-$10.4K)**, **40% (-$23.1K)**, **50% (-$20.5K)**, **70% (-$40.1K)**, and **80% (-$30.5K)**.

### 2. High Revenue, Razor-Thin Margin in Furniture
- While **Furniture** was the second-highest revenue category (**$742.0K**), it delivered only **$18.45K in profit** (**2.49% margin**)—compared to **17.40%** in Technology and **17.04%** in Office Supplies.
- **Tables (-$17,725.48)**, **Bookcases (-$3,472.56)**, and **Supplies (-$1,189.10)** were the three loss-making sub-categories, whereas **Copiers ($55.6K)**, **Phones ($44.5K)**, and **Accessories ($41.9K)** drove the majority of profits.

### 3. Strong Q4 & September Seasonality
- Sales followed a clear recurring seasonal pattern, peaking in **September, November, and December** each year—hitting an all-time monthly high of **$118,447.83 in November 2017**—while **January and February** consistently recorded the lowest revenue.

### 4. Customer & Segment Concentration
- The **Consumer** segment led revenue (**$1.16M** sales, **$134.1K** profit), followed by **Corporate** (**$706.1K** sales, **$92.0K** profit) and **Home Office** (**$429.7K** sales, **$60.3K** profit).
- **Central** region generated **$109.5K more sales** than the **South**, yet produced **$7.0K less profit**, indicating heavier discounting or unfavorable product mix in Central.

---

## 💡 Strategic Business Recommendations

| Focus Area | Actionable Recommendation | Expected Business Impact |
| :--- | :--- | :--- |
| **Discount Governance** | Cap standard promotional discounts at **20%** and require manager approval for any discount above 20%. | Immediately eliminates the largest source of loss across the **1,022** unprofitable orders. |
| **Furniture Pricing Audit** | Reprice or renegotiate supplier costs for **Tables** and **Bookcases**; bundle them with high-margin Chairs/Furnishings. | Lifts Furniture profit margin above its current **2.49%** floor. |
| **High-Margin Growth** | Shift marketing spend toward **Technology** (Copiers, Phones, Accessories) and **Office Supplies** (17%+ margins). | Accelerates net profit growth without relying on heavy discounting. |
| **Seasonal Inventory Planning** | Pre-stock top-selling SKUs (e.g., *Canon imageCLASS 2200 Copier*) ahead of **September and Q4** peaks; run targeted retention campaigns for the **100 inactive customers** during Q1 slumps. | Maximizes Q4 revenue capture and smooths Q1 cash flow. |

---

## 🚀 How to Run This Project
1. Clone this repository and install dependencies:
   `pip install pandas matplotlib seaborn streamlit openpyxl reportlab`
2. **Run the Analysis & Automated Reports:** Open `Superstore_sales_Analysis.ipynb` in **Jupyter Notebook** and run all cells to regenerate the cleaned CSV, 8-sheet Excel workbook (`outputs/sales_analysis.xlsx`), and executive PDF report (`outputs/sales_report_v2.pdf`).
3. **Launch the Interactive Dashboard:** Run `streamlit run app.py` in your terminal (or open the live Streamlit link at the top of this README).

---



## 👤 Author
**Sharini G.**  
Aspiring Data Analyst | SQL • Python • Power BI • Tableau • Excel  
🔗 [GitHub Profile](https://github.com/sharini16173)


- 💼 LinkedIn: [linkedin.com/in/sharini-g-571546382](https://www.linkedin.com/in/sharini-g-571546382)
- 📧 Email: [g.sharini1601@gmail.com](mailto:g.sharini1601@gmail.com)
- 🐙 GitHub: [github.com/sharini16173](https://github.com/sharini16173)

