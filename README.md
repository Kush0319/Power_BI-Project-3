<div align="center">

<img src="Assets/HDFC-logo.jpg" alt="HDFC Bank Logo" width="260"/>

# 🏦 HDFC Bank — Enterprise Retail Banking & Portfolio Analytics Dashboard

[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Data Modeling](https://img.shields.io/badge/Architecture-Star%20Schema-004C8F?style=for-the-badge&logo=databricks&logoColor=white)](#️-data-model--star-schema-architecture)
[![DAX](https://img.shields.io/badge/Analytics-DAX%20Measures-ED232A?style=for-the-badge&logo=microsoft&logoColor=white)](#-core-dax-measures--kpi-definitions)
[![Dataset Scale](https://img.shields.io/badge/Records-769K%2B%20Rows-004C8F?style=for-the-badge&logo=files&logoColor=white)](#-dataset-dictionary--schema-overview)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-28A745?style=for-the-badge)](#)

*An end-to-end, multi-page executive Business Intelligence solution built in Microsoft Power BI to monitor nationwide deposit mobilization, retail & commercial loan portfolio risk (NPA), and branch network operational efficiency across 500 HDFC Bank branches.*

---

[📋 Executive Summary](#-executive-summary) • [🖼️ Dashboard Showcase](#️-dashboard-showcase--page-walkthrough) • [🗂️ Dataset Dictionary](#️-dataset-dictionary--schema-overview) • [🏗️ Star Schema](#️-data-model--star-schema-architecture) • [📐 DAX Measures](#-core-dax-measures--kpi-definitions) • [💡 Key Insights](#-key-analytical-insights) • [🚀 Setup Guide](#-how-to-run--explore)

</div>

---

## 📋 Executive Summary

The **HDFC Bank Retail Banking & Portfolio Analytics Dashboard** (`Dashboard-PR3.pbix`) transforms over **769,000+ raw banking records** across 7 relational tables into an interactive, drill-down executive command center. Designed with HDFC Bank's signature corporate palette (`#004C8F` Deep Navy & `#ED232A` Crimson Red), the report empowers regional heads, credit risk officers, and branch managers to track performance across **5 geographic regions** and **500 branches** spanning **FY 2022–23 through FY 2025–26** (Data snapshot as on **30 Apr 2025**).

### 🎯 Core Business Objectives
* **Deposit Mobilization Tracking:** Measure actual deposit inflows (`₹715.00 Cr`) against branch-level monthly targets (`₹49.32K Cr`), tracking YoY growth (`49.05%`) and product mix across Savings, Current, Salary, and Fixed Deposits.
* **Credit Risk & Loan Portfolio Monitoring:** Evaluate the active loan book (`₹32.23 Cr` across `77,775` active loans), EMI collections (`₹382.67 Cr`), and Non-Performing Asset (`NPA %` at `10.44%`) exposure by product category and geography.
* **Branch Network Benchmarking:** Rank all `500` branches across Metro, Urban, and Semi-Urban tiers by transaction volume (`500K` transactions / `₹125.09B` total throughput), average ticket size (`₹2,50,174.36`), and revenue contribution.

---

## 🖼️ Dashboard Showcase & Page Walkthrough

The report features a unified left-hand navigation rail with active state indicators, global slicers (**FinancialYear**, **Quarter**, **Month**, **Region**, **Zone**, **ProductCategory**), and a one-click **Clear Filters** reset button.

### 1️⃣ Page 1: Deposits VS Targets Dashboard
> **Focus:** Liability mobilization, target attainment variance, product mix, and regional deposit growth.

<div align="center">
  <img src="Output/Deposits VS Targets.png" alt="HDFC Bank - Deposits VS Targets Dashboard" width="100%"/>
</div>

* **Executive KPI Cards:**
  * **Total Deposits (Cr):** `₹715.00 Cr` across all deposit-bearing accounts.
  * **Deposit Target (Cr):** `₹49.32K Cr` cumulative branch target.
  * **Achievement %:** `0.01` (`1.45%` actual-to-target attainment ratio).
  * **YoY Deposit Growth %:** `+49.05%` year-over-year expansion.
* **Analytical Visuals:**
  * **Actual Deposits (Cr) VS Target (Monthly):** Clustered column comparison highlighting monthly target gaps across the timeline.
  * **Deposit Trend:** Quarterly fiscal trajectory (`Q1 FY 2022-23` to `Q4 FY 2025-26`) tracking seasonal mobilization peaks.
  * **Deposit by Product Type:** Donut breakdown showing balanced distribution across **Current** (`₹180.93 Cr` / `25.30%`), **Fixed Deposit** (`₹178.86 Cr` / `25.02%`), **Savings** (`₹177.95 Cr` / `24.89%`), and **Salary** (`₹177.26 Cr` / `24.79%`).
  * **Geographic Deposit Distribution:** Filled choropleth map of India visualizing regional deposit concentration.
  * **Regional Performance Matrix:** Expandable hierarchy (`Region → Zone → City → Branch`) detailing Total Deposits, Target, Variance (`-₹48,606.03 Cr`), Achievement %, and YoY Growth %.

---

### 2️⃣ Page 2: Loan Portfolio Breakdown
> **Focus:** Asset book composition, EMI repayment velocity, delinquency/NPA risk, and regional credit exposure.

<div align="center">
  <img src="Output/Loan Portfolio.png" alt="HDFC Bank - Loan Portfolio Breakdown" width="100%"/>
</div>

* **Executive KPI Cards:**
  * **Total Loan Book (Cr):** `₹32.23 Cr` active principal exposure.
  * **Active Loans:** `77,775` live loan accounts.
  * **EMI Collection (Cr):** `₹382.67 Cr` cumulative installment recoveries.
  * **NPA %:** `10.44%` portfolio-wide Non-Performing Asset ratio.
* **Analytical Visuals:**
  * **Loan Portfolio by Product (CR):** Treemap sizing credit lines across **Business Loan** (`₹7.83 Cr`), **Personal Loan** (`₹7.56 Cr`), **Home Loan** (`₹6.54 Cr`), **Education Loan** (`₹5.45 Cr`), and **Vehicle Loan** (`₹4.84 Cr`).
  * **Outstanding Loan Amount by Product (CR):** Horizontal bar comparison ranking product-level unpaid balances.
  * **EMI Collection Trend (CR):** Monthly repayment line chart tracking collection consistency across fiscal quarters.
  * **Loan Status Distribution (CR):** Donut chart segmenting portfolio health into **Current** (`₹27.95 Cr` / `86.7%`), **NPA** (`₹3.36 Cr` / `10.44%`), and **Closed** (`₹0.91 Cr` / `2.8%`).
  * **Loan Exposure by Geography & Matrix:** Bubble map paired with a regional matrix comparing Loan Book, EMI Collection, Outstanding Balance (`₹19,480.88 Cr`), and `NPA %` (ranging from `4.42%` in West to `18.22%` in Central).

---

### 3️⃣ Page 3: Branch Performance Dashboard
> **Focus:** Operational throughput, channel mix, branch tier efficiency, and top-performing branch identification.

<div align="center">
  <img src="Output/Branch Performance.png" alt="HDFC Bank - Branch Performance Dashboard" width="100%"/>
</div>

* **Executive KPI Cards:**
  * **Total Branches:** `500` operational branches nationwide.
  * **Total Transactions:** `500K` recorded customer transactions (displayed as `1M` combined activity metric / `500,000` in matrix).
  * **Avg Transaction Value:** `₹2,50,174.36` per transaction.
  * **Best Performing Branch:** **Bengaluru** (ranked #1 in composite deposit & transaction performance).
* **Analytical Visuals:**
  * **Branch Network Performance Map:** Proportional bubble map plotting branch footprint across major Indian financial hubs (Mumbai, Delhi, Bengaluru, Hyderabad, Ahmedabad, Pune, Chennai, Surat).
  * **Revenue by Branch Hierarchy:** Horizontal bar ranking regional deposit generation led by **North** (`₹165.50 Cr`), **South** (`₹149.81 Cr`), **West** (`₹140.22 Cr`), **Central** (`₹134.09 Cr`), and **East** (`₹125.37 Cr`).
  * **Transactions Trend:** Monthly transaction count trajectory monitoring customer footfall and digital volume stability.
  * **Branch Type Performance:** Clustered column chart comparing **Total Deposits (Cr)** vs. **Total Loan Book (Cr)** across **Urban** (`₹366.26 Cr` / `₹15 Cr`), **Metro** (`₹265.89 Cr` / `₹13 Cr`), and **Semi-Urban** (`₹82.85 Cr` / `₹4 Cr`) tiers.
  * **Transaction Type Distribution:** Donut chart illustrating omnichannel payment parity across **EMI** (`14.39%`), **ATM** (`14.35%`), **RTGS** (`14.31%`), **NEFT** (`14.27%`), **Withdrawal** (`14.25%`), **UPI** (`14.22%`), and **Deposit** (`14.20%`).
  * **Regional Branch Matrix:** Drill-down leaderboard displaying Deposits, Loan Book, Total Transactions, Achievement %, and Branch Rank.

---

## 🗂️ Dataset Dictionary & Schema Overview

The `Datasets/` directory contains **7 structured CSV files** totaling **769,606 records** (~42 MB uncompressed) representing a simulated enterprise retail banking warehouse:

| Table Name | Type | Row Count | Primary Key | Foreign Keys | Description & Key Attributes |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **`FactTransactions.csv`** | Fact | `500,000` | `TransactionID` | `DateKey`, `AccountID`, `BranchID`, `ProductCode` | Core banking ledger capturing deposits, withdrawals, UPI, NEFT, RTGS, ATM, and EMI transactions (`Amount` in INR). |
| **`FactLoanRepayments.csv`** | Fact | `150,000` | `RepaymentID` | `DateKey`, `AccountID`, `BranchID`, `ProductCode` | Loan installment schedules tracking `EMIAmount` and remaining `OutstandingBalance` across active loan accounts. |
| **`BranchDepositTargets.csv`** | Fact / Budget | `18,000` | Composite (`BranchID`, `Year`, `Month`) | `BranchID` | Monthly deposit mobilization quotas (`DepositTarget`) assigned to all 500 branches across 36 months (`2023–2025`). |
| **`DimAccount.csv`** | Dimension | `100,000` | `AccountID` | `BranchID`, `ProductCode` | Customer account master linking `AccountID` (`ACC0000001`–`ACC0100000`) to home branch, product, and `CustomerName`. |
| **`DimBranch.csv`** | Dimension | `500` | `BranchID` | — | Branch directory (`BR0001`–`BR0500`) with `BranchName`, `City`, `Region`, `Zone`, and Branch Tier classification. |
| **`DimDate.csv`** | Dimension | `1,096` | `DateKey` | — | Continuous calendar table (`2023-01-01` to `2025-12-31`) supporting Indian Financial Year (`FY`), `Quarter`, `Month`, and `MonthName`. |
| **`DimProduct.csv`** | Dimension | `10` | `ProductCode` | — | Retail banking product catalog spanning **Deposits** (`SAV001`, `CUR001`, `SAL001`, `FD001`), **Loans** (`HL001`, `PL001`, `VL001`, `EL001`, `BL001`), and **Cards** (`CC001`). |

---

## 🏗️ Data Model & Star Schema Architecture

The Power BI semantic model is engineered as a **multi-fact Galaxy / Star Schema** where shared conformed dimensions (`DimDate`, `DimBranch`, `DimProduct`, `DimAccount`) filter three distinct fact tables without circular dependencies:

```text
                        ┌──────────────────────┐
                        │       DimDate        │
                        │  (DateKey, FY, Qtr)  │
                        └──────────┬───────────┘
                                   │ 1 : *
        ┌──────────────────────────┼──────────────────────────┐
        ▼                          ▼                          ▼
┌───────────────────┐    ┌───────────────────┐    ┌───────────────────┐
│ FactTransactions  │    │FactLoanRepayments │    │BranchDepositTarget│
│   (500,000 rows)  │    │   (150,000 rows)  │    │   (18,000 rows)   │
└─────────┬─────────┘    └─────────┬─────────┘    └─────────┬─────────┘
          │ * : 1                  │ * : 1                  │ * : 1
          ├────────────────────────┤                        │
          ▼                        ▼                        │
┌───────────────────┐    ┌───────────────────┐              │
│    DimProduct     │    │    DimAccount     │              │
│  (10 Products)    │    │ (100,000 Accts)   │              │
└───────────────────┘    └─────────┬─────────┘              │
                                   │ * : 1                  │
                                   ▼                        │
                         ┌───────────────────┐              │
                         │     DimBranch     │◄─────────────┘
                         │  (500 Branches)   │
                         └───────────────────┘
```

### Key Modeling Practices Applied
* **Conformed Dimensions:** `DimBranch` and `DimDate` enable seamless cross-filtering between Deposit Achievement, Loan NPA %, and Branch Transaction Volume on a single page.
* **Custom Navigation & Visual Polish:** Built with 17 custom-styled vector icons (`Assets/*.png`) and official HDFC Bank branding (`HDFC-logo.jpg`) for intuitive visual scanning.
* **Indian Financial Year (FY) Alignment:** Date hierarchies map calendar months (`Apr–Mar`) into Indian fiscal quarters (`Q1–Q4`) and fiscal years (`FY 2022-23` to `FY 2025-26`).

---

## 📐 Core DAX Measures & KPI Definitions

Key business logic implemented in the Power BI data model:

```dax
// 1. Total Deposits (in Crores)
Total Deposits (Cr) = 
DIVIDE(
    CALCULATE(
        SUM(FactTransactions[Amount]),
        FactTransactions[TransactionType] = "Deposit"
    ),
    10000000,
    0
)

// 2. Deposit Target (in Crores)
Deposit Target (Cr) = 
DIVIDE(SUM(BranchDepositTargets[DepositTarget]), 10000000, 0)

// 3. Target Variance & Achievement %
Variance (Cr) = [Total Deposits (Cr)] - [Deposit Target (Cr)]

Achievement % = 
DIVIDE([Total Deposits (Cr)], [Deposit Target (Cr)], 0)

// 4. Year-over-Year (YoY) Deposit Growth %
YoY Deposit Growth % = 
VAR CurrentDeposits = [Total Deposits (Cr)]
VAR PrevYearDeposits = CALCULATE([Total Deposits (Cr)], SAMEPERIODLASTYEAR(DimDate[Date]))
RETURN
DIVIDE(CurrentDeposits - PrevYearDeposits, PrevYearDeposits, 0)

// 5. Loan Book, EMI Collections & NPA %
Total Loan Book (Cr) = 
DIVIDE(SUM(FactLoanRepayments[OutstandingBalance]), 10000000, 0)

EMI Collection (Cr) = 
DIVIDE(SUM(FactLoanRepayments[EMIAmount]), 10000000, 0)

NPA % = 
DIVIDE(
    CALCULATE([Total Loan Book (Cr)], DimAccount[LoanStatus] = "NPA"),
    [Total Loan Book (Cr)],
    0
)

// 6. Branch Operational Metrics
Total Transactions = COUNTROWS(FactTransactions)

Avg Transaction Value = AVERAGE(FactTransactions[Amount])
```

---

## 💡 Key Analytical Insights

1. **Strong YoY Deposit Momentum vs. Aggressive Branch Quotas:**
   * While overall deposits grew by **+49.05% YoY** to reach **₹715.00 Cr**, cumulative branch targets were set at **₹49.32K Cr**, revealing substantial headroom for quota recalibration across regions.
   * **North Region** leads deposit mobilization at **₹165.50 Cr**, followed by **South** (**₹149.81 Cr**) and **West** (**₹140.22 Cr**).
2. **Regional Credit Risk Divergence (NPA Concentration):**
   * Portfolio-wide **NPA % stands at 10.44%** (`₹3.36 Cr` out of `₹32.23 Cr` active loan book), with **86.7% (`₹27.95 Cr`)** classified as **Current**.
   * **Central Region** exhibits the highest delinquency rate at **18.22% NPA**, whereas **West Region** maintains the healthiest credit quality at **4.42% NPA**.
3. **Commercial & Unsecured Lending Dominance:**
   * **Business Loans (`₹7.83 Cr`)** and **Personal Loans (`₹7.56 Cr`)** account for nearly **48%** of the total retail loan book, outpacing Home (`₹6.54 Cr`), Education (`₹5.45 Cr`), and Vehicle (`₹4.84 Cr`) portfolios.
4. **Urban & Metro Branch Dominance:**
   * **Urban** (`₹366.26 Cr` deposits) and **Metro** (`₹265.89 Cr` deposits) branches generate **88.4%** of total bank deposits, with **Bengaluru** emerging as the #1 top-performing branch across the 500-branch network.

---

## 📁 Repository Folder Structure

```text
Power-Bi-PR3/
├── 📂 Assets/                        # Custom KPI icons, navigation buttons & HDFC Bank logo
│   ├── HDFC-logo.jpg                 # Official HDFC Bank header brand mark
│   ├── branch.png, bullseye.png      # Custom card & navigation iconography (17 PNGs)
│   └── rupee-symbol.png, trophy.png  # Currency & ranking visual assets
├── 📂 Datasets/                      # Raw CSV data warehouse tables (769K+ total rows)
│   ├── BranchDepositTargets.csv      # Monthly branch deposit targets (18,000 rows)
│   ├── DimAccount.csv                # Customer account dimension (100,000 rows)
│   ├── DimBranch.csv                 # Branch hierarchy & geography (500 rows)
│   ├── DimDate.csv                   # Fiscal & calendar date table (1,096 rows)
│   ├── DimProduct.csv                # Banking product catalog (10 rows)
│   ├── FactLoanRepayments.csv        # Loan EMI & outstanding balances (150,000 rows)
│   └── FactTransactions.csv          # Core banking transaction ledger (500,000 rows)
├── 📂 Output/                        # High-resolution exported dashboard snapshots
│   ├── Deposits VS Targets.png       # Page 1 preview
│   ├── Loan Portfolio.png            # Page 2 preview
│   └── Branch Performance.png        # Page 3 preview
├── 📊 Dashboard-PR3.pbix             # Complete Power BI Desktop report & data model (22.2 MB)
└── 📄 README.md                      # Project documentation
```

---

## 🚀 How to Run & Explore

1. **Prerequisites:**
   * Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows 10/11, latest version recommended).
2. **Clone or Extract the Project:**
   ```bash
   git clone [https://github.com/Kush0319/Power-Bi-PR3.git](https://github.com/Kush0319/Power-Bi-PR3.git)
   cd Power-Bi-PR3
   ```
3. **Open the Report:**
   * Double-click `Dashboard-PR3.pbix` to launch the interactive dashboard.
4. **Re-link Data Sources (Optional):**
   * If refreshing raw CSVs locally, navigate to **Home → Transform data → Data source settings**, update the folder path to your local `Datasets/` directory, and click **Refresh**.

---

<div align="center">

**Built with ❤️ for Data Analytics & Business Intelligence**  
*HDFC Bank Retail Analytics Case Study • Power BI Desktop*

</div>
````[cite: 1]
