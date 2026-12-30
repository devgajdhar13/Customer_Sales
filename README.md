# 📊 Customer Sales Intelligence Dashboard — Microsoft Excel

![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-Data%20Analytics-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Project](https://img.shields.io/badge/Project-Sales%20Analytics-12239E?style=for-the-badge)
![Transactions](https://img.shields.io/badge/Transactions-250-0F766E?style=for-the-badge)

## 🎯 Project overview

This academic Excel analytics project transforms customer transaction records into a structured sales dashboard. It explores revenue, product demand, payment preferences, regional sales, and repeat-purchase behavior using Excel formulas, PivotTables, PivotCharts, and a dashboard with formula-linked KPI cards.

The workbook follows a supplied reference layout and assignment dataset. The analysis focuses on translating data into understandable business information.

## 🖼️ Dashboard preview

![Customer Sales Intelligence Dashboard — workbook preview](assets/dashboard.png)

*Rendered preview of the most recently shared workbook, showing the corrected KPI values. Native slicers and chart rendering may differ in desktop Excel. Replace this asset with an Excel screenshot of the final dashboard after the latest enhancements.*

## 💼 Business objectives

- Monitor total sales, customer counts, and product performance.
- Identify high-performing categories and regional sales opportunities.
- Understand customer transactions, payment preferences, and repeat purchases.
- Present findings through an Excel dashboard that supports exploration and reporting.

## 📁 Dataset at a glance

| Attribute | Details |
|---|---|
| Data source | Provided Excel assignment dataset |
| Reporting period | 11 April 2024 – 11 April 2025 |
| Transaction records | 250 |
| Unique customers | 50 |
| Unique products | 10 |
| Product categories | 3 |
| Regions | 5 |
| Customer segments | 3 |
| Payment methods | 4 |

The data includes transaction IDs, purchase dates, customer and product IDs, product categories, quantities, unit prices, payment methods, regions, customer segments, customer-since dates, and transaction amounts. Currency was not specified in the source.

## 📈 Key performance indicators

| KPI | Verified result |
|---|---:|
| Total customers | 50 |
| Total transactions | 250 |
| Total products | 10 |
| Total sales revenue | 229,192.47 |
| Total units sold | 753 |
| Average transaction value | 916.77 |
| Most purchased category | Electronics |
| Most frequently used payment method | Cash |
| Repeat customers | 47 of 50 (94%) |

The five displayed KPI cards link to calculation cells in the Data analysis worksheet, instead of relying on manually entered dashboard numbers. These figures represent the full dataset.

## 💡 Business insights

- **Category performance:** Electronics generated 171,756.05, contributing approximately 74.9% of total revenue across 131 transactions.
- **Payment preferences:** Cash was used in 76 transactions (30.4%). Credit Card generated the most payment-method revenue, 61,447.96.
- **Product demand:** Bookshelf sold the most units (102 units); Laptop generated the highest product revenue (67,499.25).
- **Regional opportunity:** East led revenue at 59,288.39, while North recorded the highest transaction count (59).
- **Customer behavior:** 47 customers made more than one purchase in the observed period. This demonstrates repeat purchasing, not a measured churn rate.

## 🧰 Excel skills demonstrated

| Skill | Application |
|---|---|
| Data preparation | Separate raw records and working dataset |
| Aggregation | SUM, COUNTA, COUNTIF, COUNTIFS |
| Dynamic formulas | UNIQUE, FILTER, LET, ROWS |
| Lookups and rankings | INDEX, MATCH, MAX |
| Date and time | DAYS, YEAR, NOW |
| Formatting | TEXT, CHAR and conditional formatting |
| Grouped analysis | GROUPBY and native PivotTables |
| Visualization | Native PivotCharts, formula-linked KPI cards, and slicer objects |
| Exploratory analysis | LINEST and quantity × price what-if calculations |
| Data validation | Missing-value, duplicate-ID, amount-reconciliation and KPI checks |

The most recently shared workbook contains five native PivotTables, four PivotCharts, and newly created Category, Region and Customer Segment slicers connected to a PivotTable. Additional cross-PivotTable connections, monthly and regional visuals, and formatting improvements were subsequently reported by the project owner; verify these in the final workbook before publishing.

## 🔄 Analytics workflow

```mermaid
flowchart TD
    A["📥 Raw dataset<br/>250 customer transactions"] --> B["🧹 Data preparation<br/>Working dataset and validation"]
    B --> C["🧮 Formula-based analysis<br/>Customer, product, and sales KPIs"]
    B --> D["📊 PivotTables<br/>Grouped sales summaries"]
    C --> E["📋 Formula-linked KPI cards"]
    D --> F["📈 PivotCharts"]
    G["🎛️ Category, region, and segment slicers"] --> D
    E --> H["📊 Dashboard and reporting"]
    F --> H
    H --> I["💡 Verified sales and customer insights"]

    classDef source fill:#E6EEF8,stroke:#41658D,color:#12234A
    classDef calc fill:#DFF2EA,stroke:#217346,color:#16452C
    classDef viz fill:#E0E8FF,stroke:#12239E,color:#12239E
    classDef control fill:#FFF2D5,stroke:#B98729,color:#624710
    class A,B source
    class C,D calc
    class E,F,H viz
    class G control
    class I calc
```

## 🗂️ Workbook structure

| Worksheet | Role |
|---|---|
| `Raw_dataset` | Original assignment data |
| `Dataset` | Working records, filter, and conditional formatting |
| `Data analysis` | Calculations, grouping, KPI formulas, and exploratory analysis |
| `Pivot table` | PivotTable summaries and slicer connections |
| `Dashboard` | KPI cards and visual reporting |

## ✅ Data quality checks

- 250 distinct transaction IDs; no duplicate transaction IDs.
- No missing values across the 14 populated source fields.
- Transaction amounts reconcile to quantity × unit price.
- Working dataset matches the original source records.
- All five dashboard KPI formulas reconcile to the data.
- No Excel error values were detected in the saved cell results.

## 🚀 How to use the workbook

1. Open the file in desktop Microsoft Excel with dynamic-array function support.
2. Navigate to the **Dashboard** sheet to review the headline KPIs and charts.
3. Use the **Pivot table** sheet to inspect the source summaries.
4. Validate slicer **Report Connections**, then use Category, Region, and Customer Segment to explore compatible reports.
5. Review the **Data analysis** sheet to trace the underlying calculations.
6. Use **Data → Refresh All** after updating the source, and confirm that the summaries recalculate correctly.

## 📦 Repository structure

```text
customer-sales-intelligence-excel/
├── README.md
├── Final_Project_Your_Dataset.xlsx
└── assets/
    └── dashboard.png
```

Place the final Excel workbook in the repository root under the displayed filename. The dashboard preview uses the relative path `assets/dashboard.png`, so it renders directly in the GitHub README.

## 🔎 Scope and reproducibility

The dataset contains completed transactions and does not include confirmed churn labels, so this is a sales and transaction analytics project rather than a churn prediction model. The source and reference design were supplied for an Excel assignment. For public portfolio use, confirm that the workbook and template may be shared, anonymize customer names if they represent real individuals, and replace the preview with the final verified dashboard screenshot.

---

**Dev Gajdhar**  
Data Analytics · Microsoft Excel · Business Intelligence
