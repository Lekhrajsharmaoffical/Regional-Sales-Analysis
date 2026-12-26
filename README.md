# 📊 Regional Sales Analysis
### Python · Excel · Power BI | Exploratory Analysis, Insights & Interactive Dashboard

A complete regional sales analytics project that turns multi-year order, customer, product, and budget data into clear performance insights — from data cleaning and feature engineering through exploratory analysis to an interactive Power BI dashboard and executive presentation.

---

## 📌 Project Overview

This project analyses **64,104 sales orders** spanning **January 2014 – February 2018** across the United States. The analysis covers revenue, profit, channel mix, product performance, regional concentration, customer behaviour, and seasonal patterns.

**Pipeline summary:**
1. Multi-sheet Excel source (Sales Orders, Customers, Products, Regions, State Regions, 2017 Budgets)
2. Data cleaning, wrangling & feature engineering in Python (Jupyter)
3. Exploratory Data Analysis with statistical summaries and visualisations
4. Interactive Power BI sales dashboard
5. Executive PowerPoint report with key findings and recommendations

**Headline results:**
- **$1.236 billion** total revenue | **$461.8 million** total profit | **37.4%** overall profit margin
- **175 customers** | **30 products** | **47 states** | **4 US regions**
- West region leads revenue; California alone accounts for **18.5%** of total sales
- Wholesale dominates channels (54% of revenue); Export offers highest average margin

---

## 📁 Repository Structure

| File / Folder | Description |
|---------------|-------------|
| `data/Regional Sales Dataset.xlsx` | Original multi-sheet source workbook (Sales Orders, Customers, Products, Regions, State Regions, 2017 Budgets) |
| `data/Sales_data(EDA Exported).csv` | Cleaned & enriched analytical table (64,104 rows × 21 columns) used for all downstream analysis |
| `notebooks/Sales_Data_Analysis.ipynb` | Full Jupyter notebook — cleaning, feature engineering, EDA, visualisations, and key insights |
| `dashboard/SALES REPORT.pbix` | Interactive Power BI dashboard |
| `reports/Regional_Sales_Report.pptx` | Executive presentation of findings and recommendations |
| `README.md` | This file |

---

## 🗂️ Dataset Overview

### Source Sheets (Excel)

| Sheet | Content |
|-------|---------|
| Sales Orders | Transaction-level orders (order number, date, customer, channel, product, quantity, price, cost, state) |
| Customers | Customer master data |
| Products | Product catalogue |
| Regions / State Regions | Geographic hierarchy (state → US region) with lat/lon |
| 2017 Budgets | Budget targets (available for 2017 only) |

### Final Analytical Table (after cleaning & feature engineering)

| Column | Description |
|--------|-------------|
| `order_number` | Unique order identifier |
| `order_date` | Order date (2014-01-01 to 2018-02-28) |
| `customer_name` | Customer |
| `channel` | Wholesale / Distributor / Export |
| `product_name` | Product (30 distinct products) |
| `quantity` | Units ordered |
| `unit_price` | Selling price per unit |
| `revenue` | quantity × unit_price |
| `cost` | Unit cost |
| `total_cost` | quantity × cost |
| `profit` | revenue − total_cost |
| `profit_margin_pct` | (profit / revenue) × 100 |
| `state` / `state_name` | US state |
| `us_region` | West / South / Midwest / Northeast |
| `lat` / `lon` | Geographic coordinates |
| `budget` | 2017 budget (null for other years) |
| `order_month_name` / `order_month_num` / `order_month` | Time hierarchy for trend analysis |

---

## 🔧 Technical Pipeline

### 1. Data Loading & Profiling
- Loaded six related sheets from the Excel workbook
- Inspected shapes, data types, missing values, and sample rows for each entity

### 2. Data Cleaning & Wrangling
- Standardised column names and data types
- Handled missing budget values (present only for 2017)
- Ensured consistent geographic and product references across tables
- Created a single denormalised analytical table for EDA

### 3. Feature Engineering
```python
revenue            = quantity × unit_price
total_cost         = quantity × cost
profit             = revenue − total_cost
profit_margin_pct  = (profit / revenue) × 100
order_month        = order_date truncated to month
order_month_name / order_month_num   # for seasonal analysis
```

### 4. Exploratory Data Analysis (15+ analyses)
Key analyses performed in the notebook:
1. Monthly sales trend over time
2. Seasonality pattern (all years combined)
3. Top products by revenue
4. Top products by average profit margin
5. Sales by channel (distribution)
6. Average Order Value distribution
7. Regional revenue & profit contribution
8. State-level performance ranking
9. Profit margin by channel
10. Top / bottom customers by revenue
11. Customer segmentation (revenue vs margin)
12. Correlation analysis of numeric features
13. Budget vs actual comparison (2017)

### 5. Dashboard & Reporting
- Interactive Power BI dashboard with KPI cards, regional maps, product & channel breakdowns, and trend visuals
- Executive PowerPoint summarising findings and recommendations for stakeholders

---

## 🔑 Key Findings

| # | Finding | Headline Number |
|---|---------|-----------------|
| 1 | Total business scale | **$1.236 B** revenue · **$461.8 M** profit · **37.4%** margin across 64,104 orders |
| 2 | Regional concentration | **West** leads all regions; **California** alone = **18.5%** of total revenue (~$229 M) |
| 3 | Channel mix is concentrated | Wholesale **54%** · Distributor **31%** · Export **15%** of revenue |
| 4 | Export is the most profitable channel | Export avg margin **37.9%** (slightly ahead of Distributor 37.6% and Wholesale 37.1%) |
| 5 | Product performance is highly skewed | Product 26 (**$117 M**) and Product 25 (**$109 M**) dominate; clear mid-tier and lower-tier clusters |
| 6 | Revenue is stable year-over-year | 2014–2017 revenue stayed in a tight **$294–$298 M** band; early-2017 dip is the main anomaly |
| 7 | Price (not volume) drives revenue | Unit price ↔ revenue correlation **0.91**; quantity ↔ revenue only **0.34** |
| 8 | Margins are remarkably consistent | Most customers and products sit in a **35–40%** margin band — evidence of disciplined cost-plus pricing |
| 9 | Top customers are high-value | Leading accounts generate **$11–13 M** each with solid 38–40% margins |
| 10 | Geographic opportunity remains | Northeast is the smallest region by revenue — potential growth territory |

---

## 💡 Recommendations

1. **Protect and grow the California / West franchise** — it already delivers nearly one-fifth of total revenue; defend share and explore adjacent state expansion.
2. **Scale the Export channel** — it currently contributes only 15% of revenue but posts the highest average margin. Targeted international marketing and partner development can improve both growth and profitability.
3. **Focus product strategy on the top tier and selected mid-tier items** — Products 26 & 25 are clear stars; mid-tier products ($68–75 M) are the next best candidates for growth pilots.
4. **Investigate the early-2017 revenue dip** — a one-time drop to ~$21 M warrants root-cause analysis (market, promotion timing, or supply issues).
5. **Maintain pricing discipline** — the tight margin bands across channels and customers show that cost-plus pricing is working; avoid broad discounting that would erode the 37%+ overall margin.
6. **Review lower-margin customer accounts** — several mid-sized customers sit below 34% margin; targeted commercial reviews can improve contribution.

---

## 🛠️ Tools & Technologies

| Tool | Role in the Project |
|------|---------------------|
| **Python (pandas, numpy, matplotlib, seaborn)** | Data loading, cleaning, feature engineering, EDA, statistical summaries, visualisations |
| **Jupyter Notebook** | Interactive analysis workspace with narrative insights |
| **Excel** | Original multi-table source data and initial exploration |
| **Power BI** | Interactive sales dashboard (KPIs, maps, trends, product & channel views) |
| **PowerPoint** | Executive summary presentation of findings and recommendations |

---

## 📐 Analytical Concepts Demonstrated

| Category | Techniques Used |
|----------|-----------------|
| Data Engineering | Multi-sheet Excel ingestion, joins across Customers / Products / Regions, denormalised analytical table |
| Data Cleaning | Missing-value handling, type conversion, standardisation |
| Feature Engineering | Revenue, total cost, profit, profit margin %, time hierarchy columns |
| Exploratory Analysis | Time-series trends, seasonality, ranking, distribution analysis, correlation heatmap |
| Business Metrics | AOV, channel mix, regional contribution, customer segmentation (revenue vs margin) |
| Visualisation | Line charts, bar rankings, pie charts, scatter (customer segments), correlation heatmap, geographic views |
| BI Delivery | Power BI interactive dashboard + executive PowerPoint report |

---

## 🚀 How to Reproduce

1. Place the source Excel file in the `data/` folder.
2. Open `notebooks/Sales_Data_Analysis.ipynb` and run all cells (cleaning → feature engineering → EDA).
3. The notebook exports / uses the enriched CSV (`Sales_data(EDA Exported).csv`) for analysis.
4. Open `dashboard/SALES REPORT.pbix` in Power BI Desktop (connect to the cleaned data if needed).
5. Review `reports/Regional_Sales_Report.pptx` for the executive narrative.

---

## 📈 Project Highlights for Recruiters

- **Scale** — 64,000+ orders, $1.2 B revenue, multi-year, multi-region analysis.
- **End-to-end ownership** — Source Excel → Python cleaning & EDA → Power BI dashboard → executive presentation.
- **Business focus** — Every analysis maps to a concrete commercial recommendation (channel mix, product focus, regional priority, margin protection).
- **Clear storytelling** — Notebook contains explicit “INSIGHTS” sections after each visual; findings are synthesised into a shortlist of actionable recommendations.
- **Reproducible** — Fully documented Jupyter notebook and cleaned CSV so any analyst can re-run or extend the work.

---

## 📄 Resume Bullet (Ready to Copy)

**Regional Sales Analysis — Python, Excel & Power BI**  
Analysed 64,104 sales orders ($1.24 B revenue, $462 M profit) across 47 US states, 4 regions, 3 channels and 30 products (2014–2018). Performed data cleaning, feature engineering and 15+ exploratory analyses in Python; identified California as 18.5% of total revenue, Wholesale as 54% of channel mix, and Export as the highest-margin channel (37.9%). Built interactive Power BI dashboard and executive presentation with prioritised recommendations on regional growth, channel diversification and product focus.

---

## 🤝 Connect

If you have questions about the methodology, want to discuss the findings, or are interested in collaborating — feel free to reach out via GitHub Issues or LinkedIn.

---

*Regional Sales Analysis Project | Python · Excel · Power BI | 64,104 orders · $1.24 B revenue · 2014–2018 | EDA + Interactive Dashboard + Executive Report*
