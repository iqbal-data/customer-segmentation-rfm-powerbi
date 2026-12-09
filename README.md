# 📊 Customer Analytics Dashboard (RFM Analysis)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Analytics-blue)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> An interactive Power BI dashboard that shows **who the customers are**, **where the revenue comes from**, and **which customers to retain, grow or win back** using RFM segmentation.

<p align="center">
  <img src="https://github.com/iqbal-data/customer-segmentation-rfm-powerbi/blob/main/Images/Customer_analysis.png" width="433">
  <img src="https://github.com/iqbal-data/customer-segmentation-rfm-powerbi/blob/main/Images/Customer_segmentation.png" width="433">
</p>

---

## 📌 Introduction

Knowing your customers is the first step to growing a business. This project analyses roughly three years of online sales (July 2005 to July 2008) from the **Customer_data.xlsx**. It combines two views in one report:

1. **Customer profile analysis:** sales by gender, marital status, age band, country and product.
2. **RFM segmentation:** every customer is scored on **Recency**, **Frequency** and **Monetary value**, then placed into one of 11 behavioural segments, each with a recommended marketing action.

The result is a decision-ready dashboard that helps a marketing team to know How much spend its budget on the right customers.

---

## 📁 Dataset File

| File | Description | Source |
|---|---|---|
| `Customer_data.xlsx` | Sales, customer, product, geography, date and territory tables | In Datasets In Repository |
| `RFM Table.xlsx` | Two helper sheets: (1) RFM score-to-segment mapping, (2) segment descriptions and marketing actions | Created by me for this project |
| `Customer_Analytics.pbix` | The Power BI report | In This Repository |

---

## ❓ Question To Solve

> **"Who are our customers, how much does each group contribute to revenue, and which customer segments should the business retain, nurture or win back?"**

Sub-questions answered:

- How much revenue did we generate, and from how many customers?
- Which demographics (gender, marital status, age band) and countries drive sales?
- Which customers are the most valuable, and which valuable customers are slipping away?
- What marketing action fits each segment?

---

## 🛠️ Skills Used or Tools Used

| Category | Details |
|---|---|
| **Tool** | Microsoft Power BI Desktop |
| **Data Preparation** | Power Query (M): column selection, type changes, renaming, merging lookup tables |
| **Data Modelling** | Star-schema style model with one fact table, dimension tables and 6 relationships |
| **DAX** | Calculated columns (Age, Age Band, R/F/M scores, RFM score) and measures (Recency, Frequency, Monetary) |
| **Analytics Technique** | RFM segmentation using percentile (quintile) scoring |
| **Visualisation** | Cards, donut charts, bar charts, map, table, slicer, page navigation, custom backgrounds |
| **Dashboard Design** | Multi-page layout, navigation buttons, product slicer, help/description page |

---

## 🗂️ Dataset Contains

**Size:** 60,398 sales lines · 27,659 orders · 18,484 customers · 606 products · 655 geographies · Order dates 1 Jul 2005 to 31 Jul 2008

### Tables used in the model

| Table | Type | Key Columns Used |
|---|---|---|
| `FactInternetSales` | Fact | CustomerKey, ProductKey, SalesTerritoryKey, SalesOrderNumber, OrderQuantity, UnitPrice, SalesAmount, TotalProductCost, OrderDate |
| `DimCustomer` | Dimension | CustomerKey, FirstName, LastName, BirthDate, MaritalStatus, Gender, EmailAddress, Phone, GeographyKey, *Age*, *Age band* |
| `DimGeography` | Dimension | GeographyKey, City, Country |
| `DimProduct` | Dimension | ProductKey, Product |
| `DimSalesTerritory` | Dimension | SalesTerritoryKey, Region, Country, Group |
| `DimDate` | Dimension | Date, Year, Quarter, Month, Fiscal fields |
| `RFM_data` | Calculated | CustomerKey, Recency / Frequency / Monetary values and scores, RFM score |
| `Segment` | Lookup | Segment, Scores (e.g. 555), Segment order |
| `Description` | Lookup | Segment, Description, Marketing Action |
| `Age sort` | Lookup | Age band, Sort order |

---

## 🎯 KPI Headline

| KPI | Value |
|---|---|
| 💰 **Total Sales** | **$29.36M** |
| 👥 **Total Customers** | **18,484** |
| 🧾 **Total Orders** | 27,659 |
| 🛒 **Average Revenue per Customer** | ≈ $1,588 |
| 🏆 **Top Country by Sales** | United States ($9.39M, 32%) |
| 🎂 **Top Age Band by Sales** | 55–64 ($11.48M, 39%) |
| ⭐ **Top RFM Segment by Sales** | Champions (28% of sales from 9% of customers) |

> Total Sales and Total Customers appear as headline cards on the dashboard. The other figures are calculated from the same data model.

---

## 🔍 Analysis

### 1. Data preparation (Power Query)
- Loaded 7 tables from the Customer_data Excel workbook and 2 lookup sheets from the RFM workbook.
- Kept only the columns needed from `DimCustomer`, `DimGeography` and `DimProduct` to keep the model light.
- Renamed fields (e.g. `EnglishProductName` → `Product`, `EnglishCountryRegionName` → `Country`) and set correct data types, with key columns stored as text.

### 2. Data modelling
- Connected `FactInternetSales` to the customer, product and territory dimensions (many-to-one, single direction).
- Linked `DimCustomer` to `DimGeography`, `DimCustomer` to the `Age sort` table, and `Segment` to `Description`.

### 3. Feature engineering with DAX
- **Age** calculated from `BirthDate`, **Age band** in 10-year buckets (45–54, 55–64, 65–74, 75–84, 85–94, >94).
- **Recency** = days since the customer's last order. Formula Used `DATEDIFF([Last_Transcation_date],TODAY(),DAY)`
- **Frequency** = distinct count of orders. Formula Used `DISTINCTCOUNT(FactInternetSales[SalesOrderNumber])`
- **Monetary** = total sales per customer. Formula Used `CALCULATE(SUM(FactInternetSales[SalesAmount]),ALLEXCEPT(FactInternetSales,FactInternetSales[CustomerKey]))`
- **Quintile scoring (1 to 5)** for each metric using `PERCENTILE.INC` at the 20th, 40th, 60th and 80th percentiles, joined into a 3-digit **RFM score** (e.g. `555` = best).

### 4. Segmentation
- Each RFM score was mapped to one of **11 segments** (Champions, Loyal, Potential Loyalist, New Customers, Promising, Need Attention, About To Sleep, At Risk, Cannot Lose Them, Hibernating, Lost) using the `Segment` lookup table.

### 5. Dashboard design
Four pages with a shared navigation panel:

| Page | Purpose |
|---|---|
| **Analysis** | KPI cards, sales by gender, marital status, age band and country, plus a product slicer |
| **Segment** | Customers, sales, recency, frequency and monetary value by RFM segment |
| **Details** | Customer-level table (name, email, marital status, age, city, country, sales, segment) for targeting |
| **Description** | Explains R, F and M and lists each segment with its recommended marketing action *(hidden in view mode and opened with a help button)* |

---

## 📈 Every KPI Depth Explained and Insights

### 1) Total Sales: **$29.36M**
<p align="left">
  <img src="https://github.com/iqbal-data/customer-segmentation-rfm-powerbi/blob/main/Images/Total_sales.png" alt="Bank Loan KPI Summary" width="180">
</p>

- **What it is:** The sum of `SalesAmount` across all online orders.
- **Insight:** Sales are almost perfectly balanced between **Female ($14.81M, 50.5%)** and **Male ($14.55M, 49.5%)** customers, and between **Married ($15.19M, 51.7%)** and **Single ($14.17M, 48.3%)**. Gender or marital status alone is *not* a strong targeting lever. Behaviour (RFM) and age are far more useful.

### 2) Total Customers: **18,484**
<p align="left">
  <img src="https://github.com/iqbal-data/customer-segmentation-rfm-powerbi/blob/main/Images/Total_customer.png" alt="Bank Loan KPI Summary" width="180">
</p>

- **What it is:** The number of distinct customers who placed at least one order.
- **Insight:** The customer base is mature. Every customer is aged 45 or older, with a median age of about 63. The base is split almost evenly between males (9,351) and females (9,133).

### 3) Sales by Age Band
| Age Band | Sales | Share |
|---|---|---|
| 45–54 | $5.47M | 18.6% |
| **55–64** | **$11.48M** | **39.1%** |
| 65–74 | $8.09M | 27.6% |
| 75–84 | $3.38M | 11.5% |
| 85–94 | $0.90M | 3.1% |
| >94 | $0.04M | 0.1% |

<p align="left">
  <img src="https://github.com/iqbal-data/customer-segmentation-rfm-powerbi/blob/main/Images/Total_sale_age_band.png" alt="Bank Loan KPI Summary" width="340">
</p>


- **Insight:** Customers aged **55 to 74 generate about two-thirds (67%) of revenue**. Sales fall sharply after 75.

### 4) Sales by Country
| Country | Sales | Customers | Revenue per Customer |
|---|---|---|---|
| United States | $9.39M | 7,819 | ≈ $1,201 |
| **Australia** | **$9.06M** | 3,591 | **≈ $2,523** |
| United Kingdom | $3.39M | 1,913 | ≈ $1,773 |
| Germany | $2.89M | 1,780 | ≈ $1,626 |
| France | $2.64M | 1,810 | ≈ $1,461 |
| Canada | $1.98M | 1,571 | ≈ $1,259 |

<p align="left">
  <img src="https://github.com/iqbal-data/customer-segmentation-rfm-powerbi/blob/main/Images/sale_country.png" alt="Bank Loan KPI Summary" width="270">
</p>

- **Insight:** The US and Australia together bring in **about 63% of sales**. Australia has less than half the customers of the US but nearly the same revenue, because each Australian customer spends about **2x** as much.

### 5) RFM Segmentation (Recency · Frequency · Monetary)

| Segment | Customers | % of Customers | % of Sales |
|---|---|---|---|
| Champions | 1,694 | 9.2% | **28.3%** |
| At Risk | 1,846 | 10.0% | **24.7%** |
| Loyal | 1,798 | 9.7% | 21.1% |
| Cannot Lose Them | 2,048 | 11.1% | 13.3% |
| Promising | 2,577 | 13.9% | 10.0% |
| About To Sleep | 1,124 | 6.1% | 1.2% |
| Potential Loyalist | 977 | 5.3% | 0.4% |
| New Customers | 3,238 | **17.5%** | 0.4% |
| Hibernating | 1,455 | 7.9% | 0.2% |
| Lost | 1,440 | 7.8% | 0.2% |
| Need Attention | 287 | 1.6% | 0.1% |

<p align="center">
  <img src="https://github.com/iqbal-data/customer-segmentation-rfm-powerbi/blob/main/Images/frequency%20value.png" width="30%" alt="Frequency Value by Segment" />
  <img src="https://github.com/iqbal-data/customer-segmentation-rfm-powerbi/blob/main/Images/Recency%20value.png" width="30%" alt="Monetary Value by Segment" />
  <img src="https://github.com/iqbal-data/customer-segmentation-rfm-powerbi/blob/main/Images/Monetary%20value.png" width="30%" alt="Recency Value by Segment" />
</p>

> Segment figures were recalculated from the model's RFM scores and the score-to-segment table. Small differences from the dashboard visuals are possible where one score appears in two segments (see [Challenges Faced](#-challenges-faced)).

- **Insight:** Four segments (Champions, At Risk, Loyal, Cannot Lose Them) make up **40% of customers but about 87% of revenue**. The sales pipeline of tomorrow, **New Customers**, is the biggest group by headcount (17.5%) but contributes only 0.4% of sales, so converting them into repeat buyers is the main growth opportunity.

---

## 💡 Key Insights

1. **Revenue is concentrated.** About 40% of customers generate about 87% of sales.
2. **Champions are the engine.** Only 9% of customers deliver 28% of revenue and need protecting with rewards and early access.
3. **"At Risk" is the biggest threat.** This group holds **24.7% of revenue** but is showing declining engagement, so it needs urgent retention effort.
4. **Repeat purchase is the biggest gap.** About **63% of customers bought only once**, and the large "New Customers" group adds almost nothing to sales yet.
5. **Age matters more than gender or marital status.** Customers aged 55 to 74 drive about 67% of revenue, while male/female and married/single splits are almost equal.
6. **Australia is the highest-value market per customer** (≈ $2,523 each), while the US wins on volume and Canada lags on both.

---

## 🧗 Challenges Faced

- **Recency based on `TODAY()`:** The data ends in July 2008, so recency measured against today's date gives values around 6,900 days. The *ranking* of customers still works for scoring, but the absolute number is not meaningful. A fixed reference date (the last order date in the data) would be better.
- **Age based on `TODAY()`:** Using today's date makes every customer look older than they were in the data period (a minimum age of 45 and a maximum of 116), which created an odd ">94" band.
- **Skewed frequency scores:** Because most customers bought only once, the percentile cut-offs collapsed. Frequency scores came out as only 1, 4 and 5 instead of an even 1 to 5 spread.
- **Overlapping segment rules:** Scores 231, 241 and 251 appear under both *About To Sleep* and *Hibernating* in the lookup table, so the mapping had to be reviewed to avoid ambiguity.
- **Many-to-one relationships on text keys:** Keys were stored as text to avoid type mismatches, which required careful handling in Power Query.
- **Dashboard usability:** Fitting 4 pages, navigation, a product slicer and a detailed explanation page into a clean layout took several design iterations.

---

## ✅ Recommendations to Improve

### Business recommendations
| Segment | Recommended Action |
|---|---|
| **Champions** | Launch a VIP/loyalty programme, early product access and referral rewards. |
| **At Risk & Cannot Lose Them** | Run personal outreach, exclusive offers and "we miss you" campaigns. Together they hold about 38% of revenue. |
| **New Customers & Promising** | Send welcome emails and a second-purchase incentive (e.g. discount valid for 30 days) to lift repeat rate. |
| **Potential Loyalists & Need Attention** | Offer recommendations and bundles to build habit and frequency. |
| **Hibernating & Lost** | Use low-cost win-back email and survey campaigns, and cap the spend because their revenue share is under 1%. |
| **Markets** | Study what drives high spend in Australia and test it in the US and Canada. |
| **Age targeting** | Prioritise messaging and product mix for the 55 to 74 audience. |

### Technical improvements to this project
- Replace `TODAY()` with a **fixed analysis date** (last order date + 1) for Recency and Age.
- Rework frequency scoring (e.g. rank-based or custom bins) to handle many one-time buyers.
- Remove the duplicate score mappings in the `Segment` table.
- Add a **date slicer, YoY trend and profit margin** (cost data is already in the model).
- Add **Average Order Value** and **repeat-purchase rate** as headline KPIs.
- Connect to a database or a relative file path so the report refreshes without editing paths.

---

## 🏁 Conclusion

This project turns raw sales data into clear customer-focused decisions. The analysis shows that a small group of customers drives most of the revenue, that a large share of that revenue is **at risk**, and that most new customers never come back for a second purchase. Combining demographic insight with RFM segmentation gives marketing teams a practical roadmap: **reward the best, rescue the slipping, nurture the new, and spend sparingly on the lost.**

It also demonstrates an end-to-end Power BI workflow covering data cleaning, modelling, DAX, segmentation and dashboard design.

---

## 💻 How to Download and Use the Project

1. **Install Power BI Desktop** (free) from the [Microsoft website](https://powerbi.microsoft.com/desktop/). It runs on Windows.
2. **Clone or download this repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
   Or click **Code → Download ZIP** on GitHub and extract it.
3. **Place the data files** (`AdventureWorksDW.xlsx` and `RFM Table.xlsx`) in a folder on your computer.
4. **Open `Customer_Analytics.pbix`** in Power BI Desktop.
5. **Update the data source paths**
   - Go to **Home → Transform data → Data source settings**.
   - Click **Change Source…** and point each file to your local copy.
   - Click **Close & Apply**.
6. **Refresh** the report (**Home → Refresh**) and explore the pages using the navigation panel on the left.
7. Use the **Product slicer** to filter, and open the **Description** page via the help button for definitions of RFM and the marketing actions.

> 💡 **Tip:** If you only want a quick look, open the `.pbix` file without refreshing. The data is already stored inside the report.

---

## 👤 About Me

Hi, I'm **[Your Name]**, an aspiring **Data Analyst** who enjoys turning data into clear stories and business decisions. I work with **Power BI, SQL, Excel and Python**, and I'm focused on building dashboards that people actually use.

- 🎓 **Background:** [Your degree / course / certification]
- 🔧 **Skills:** Power BI · DAX · Power Query · SQL · Excel · Data Visualisation
- 🌱 **Currently learning:** [e.g. Python, Statistics, Advanced DAX]
- 📍 **Based in:** [Your city, country]

**Let's connect:**
- 💼 LinkedIn: [your-linkedin-url]
- 📧 Email: [your-email]
- 🌐 Portfolio: [your-portfolio-url]

⭐ *If you found this project useful, please consider giving it a star!*
