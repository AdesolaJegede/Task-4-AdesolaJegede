# Power BI Orders Dashboard — Orders Dataset
### Week 4 | Decode Lab Internship

## Project Overview
Interactive Power BI dashboard built on a cleaned 1,200-row
orders dataset. The dashboard visualises all key findings
from the Excel EDA (Week 2) and SQL Analysis (Week 3) in
a two-page interactive report with a green colour theme.
The dashboard follows the SCR (Situation, Complication,
Resolution) storytelling framework.

**Tool:** Microsoft Power BI Desktop
**Dataset:** 1,200 rows · 14 columns · Jan 2023 – Jun 2025
**Internship:** Decode Lab | Training: TS Academy

---

## Dashboard Pages

### Page 1 — Main Dashboard
Interactive single-page dashboard with action titles,
KPI cards, charts and a year slicer.

### Page 2 — Narrative (SCR Framework)
Data narrative structured using the SCR format:
- **S — Situation:** Establish the baseline state
- **C — Complication:** Introduce the conflict in the data
- **R — Resolution:** Data-driven recommendations

---

## SCR Data Narrative

### Situation
Between January 2023 and June 2025, Decode Lab processed
1,200 orders generating **$1,264,761.96** in total revenue
across 7 product categories and 5 referral channels, with
an average order value of **$1,053.97.**

### Complication
Despite healthy revenue figures, only **19.25% of orders
were successfully delivered.** A combined **41.4% were
either cancelled or returned** — meaning nearly half of
all orders generated no actual value for the business.
Simultaneously, revenue declined **13% from 2023 to 2024**
suggesting a worsening trend that risks long-term growth.

### Resolution
The business should immediately investigate the root causes
of its cancellation and return pipeline as a priority.
Alongside this, doubling down on digital payment
infrastructure aligns with the observed customer shift away
from Cash toward Online and Debit payments. The even revenue
distribution across products suggests no single product needs
urgent attention, but the declining order volume signals a
need to strengthen customer acquisition and retention
strategies, particularly through Instagram which leads all
referral channels.

---

## Dashboard Preview
*(See screenshots above)*

---

## Action Titles Used

| Chart | Action Title |
|---|---|
| Revenue by Product | No Clear Winner — Revenue Spread Evenly Across All Products |
| Order Status | 41% of Orders Lost to Cancellations & Returns |
| Revenue Trend | Revenue Peaked June 2024, Now Recovering |
| Payment Method | Customers Are Shifting to Digital Payments |
| Referral Source | Instagram Drives the Most Orders |

---

## Dashboard Features

### KPI Cards
| Metric | Value | Label |
|---|---|---|
| Total Revenue | $1,264,761.96 | Across 30 months |
| Avg Order Value | $1,053.97 | Above $1K per order |
| Total Orders | 1,200 | Jan 2023 – Jun 2025 |
| Total Quantity | 3,535 | Sum of Quantity |
| Delivery Rate | 19.25% | ⚠️ Only 1 in 5 delivered |

### Visuals Included
| Visual | Type | Key Insight |
|---|---|---|
| Revenue by Product | Horizontal Bar Chart | Chair & Printer lead at ~$195K |
| Order Status Distribution | Bar Chart | 41.4% cancelled or returned |
| Revenue Trend Over Time | Line Chart | Peak June 2024 at $68K |
| Revenue by Payment Method | Column Chart | Even distribution ~20% each |
| Sales by Referral Source | Horizontal Bar Chart | Instagram leads at 259 orders |

### Interactive Features
- **Year Slicer** — filter all visuals by 2023, 2024 or 2025
- **Cross filtering** — clicking any visual filters all
  others automatically

---

## Design Decisions
- **Colour theme:** Green (#15803D) on white background
- **Two page layout** — dashboard + narrative
- **Action titles** — every chart title states the
  conclusion, not just the chart topic
- **SCR narrative** — structured storytelling framework
  used to present findings to stakeholders
- **Consistent formatting** — matching fonts, borders
  and chart colours throughout
- **Data labels** on bar charts for precise value reading

---

## Key Business Insights

1. **Revenue is evenly distributed** across all 7 products
   (~$151K–$196K) — no single product dominates

2. **41.4% of orders were cancelled or returned** — only
   19.25% were successfully delivered, the biggest
   operational concern in the dataset

3. **Payment preferences shifted** — Cash dominated in 2023
   but Debit Card and Online Transfer took over by 2024,
   reflecting a move toward digital payments

4. **Instagram drives the most orders** (259) but all 5
   referral channels are within a tight 37-order range —
   a well-diversified marketing mix

5. **Revenue peaked in June 2024** ($68K) and declined
   ~13% from 2023 to 2024, though 2025 is trending upward

6. **Mean ($1,053.97) > Median ($823.62)** confirms a
   right-skewed distribution driven by 8 high-value bulk
   orders above $3,330

---

## Tools Used
- Microsoft Power BI Desktop
- DAX for measures and calculations
- Power Query for data transformation

---

## Project Progression
This dashboard is the final stage of a 4-week analytics
project:

| Week | Task | Tool |
|---|---|---|
| Week 1 | Data Cleaning | Excel |
| Week 2 | Exploratory Data Analysis | Excel |
| Week 3 | SQL Analysis | SQL Server |
| Week 4 | Dashboard | Power BI |

🔗 [Excel Data Cleaning Repository](https://github.com/JegedeAdesola/Excel-Data-Cleaning)
🔗 [Excel EDA Repository](https://github.com/JegedeAdesola/Excel-EDA-Orders-Analysis)
🔗 [SQL Analysis Repository](https://github.com/JegedeAdesola/SQL-Orders-Analysis)

---

## Author
**Adesola Jegede**
Data Analytics Intern — Decode Lab
Student — TS Academy
🔗 [LinkedIn]([https://www.linkedin.com/in/your-linkedin-url](https://www.linkedin.com/in/jegede-adesola-562398244))
