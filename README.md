<p align="center">
  <img src="adidas_logo.png" alt="Adidas logo" width="140">
</p>
 
<h1 align="center">SWYNEX – Interactive Dashboard</h1>
 
<p align="center">
  <b>Adidas US Sales Analysis | Power BI</b><br>
  Task 3 – Data Analyst Internship, SWYNEX Technologies
</p>
 
<p align="center">
  <img src="https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Data-Excel-217346?logo=microsoftexcel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/Internship-SWYNEX-black" alt="SWYNEX">
</p>
 
---
 
## Dashboard Preview
 
![Adidas Sales Analysis Dashboard](dashboard_preview.png)
 
---
 
## Project Overview
 
This project is an interactive **Power BI dashboard** built on the Adidas US Sales dataset (January 2020 – December 2021). It turns 9,648 sales transactions into a single-page view of sales, profit, products, retailers, regions and states, so a business user can quickly see what is selling, where, and when.
 
The dashboard uses the cleaned dataset from **Task 1** and builds on the insights found in **Task 2 (Exploratory Data Analysis)**.
 
## Objectives
 
- Present the most important sales KPIs at a glance.
- Show sales trends over time.
- Compare performance across region, state, product and retailer.
- Let users filter the whole dashboard by **Region** and **Invoice Date**.
 
## Dataset
 
| Item | Details |
|------|---------|
| Source file | `Adidas_US_Sales_Datasets.xlsx` (sheet: `Data Sales Adidas`) |
| Records | 9,648 transactions |
| Period | 1 Jan 2020 – 31 Dec 2021 |
| Columns | Retailer, Retailer ID, Invoice Date, Region, State, City, Product, Price per Unit, Units Sold, Total Sales, Operating Profit, Operating Margin, Sales Method |
 
## Dashboard Features
 
**Filters (slicers)**
- Region dropdown
- Invoice Date range
 
**KPI cards**
| KPI | Value (all data) |
|-----|------------------|
| Total Sales | $900M |
| Operating Profit | $332M |
| Units Sold | 2.5M (shown as 2M on the card) |
| Price per Unit | $45.22 (average) |
| Operating Margin | 42.3% (average of the margin column) |
 
**Visuals**
| Visual | Purpose |
|--------|---------|
| Sales by Month (area chart) | Seasonality across the year |
| Sales by State (map) | Geographic concentration of sales |
| Sales by Region (donut chart) | Share of sales per region |
| Sales by Product (bar chart) | Best and worst product categories |
| Sales by Retailer (bar chart) | Retailer ranking |
 
## Key Insights
 
1. **Total sales reached about $900M** with $332M in operating profit.
2. **West is the largest region (30% of sales)**, followed by Northeast (20.7%), Southeast (18.13%), South (16.08%) and Midwest (15.09%).
3. **Sales peak in July ($95M) and August ($92M)** and are lowest in March ($57M). December is also strong ($86M).
4. **Men's Street Footwear is the top product ($208.83M)**, followed by Women's Apparel ($179.04M). Women's Athletic Footwear is the lowest ($106.63M).
5. **West Gear ($242.96M) and Foot Locker ($220.09M)** are the leading retailers, while Walmart is the smallest ($74.56M).
6. **New York, California, Florida and Texas** are the strongest states on the map.
 
> The monthly chart groups sales by calendar month across both years (for example, all Januaries combined), so it shows seasonality rather than year-over-year growth.
 
## Metric Definitions
 
- **Total Sales:** sum of `Total Sales`.
- **Operating Profit:** sum of `Operating Profit`.
- **Units Sold:** sum of `Units Sold`.
- **Price per Unit:** average of `Price per Unit`.
- **Operating Margin (card):** average of the row-level `Operating Margin` column (42.3%). The overall weighted margin, total profit divided by total sales, is lower at about **36.9%**. The two numbers answer different questions, so it is worth stating which one is meant when reporting.
 
## Data Quality Note
 
During Task 2, 3,886 rows (about 40%) were found where `Total Sales` equals 10x `Price per Unit × Units Sold`, mostly in in-store sales. This suggests `Units Sold` may be recorded on a different scale for part of the data. The values were kept as provided and flagged, so figures related to units and sales method should be confirmed with the data owner.
 
## How to Use
 
1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `dashboard/Adidas_US_Sales.pbix`.
3. If Power BI asks for the data source, point it to `data/Adidas_US_Sales_Datasets.xlsx`.
4. Use the **Region** dropdown and **Invoice Date** range to filter the dashboard. Clicking a bar, slice or state also highlights related values in the other visuals.
 
## Repository Structure
 
```
SWYNEX-Interactive-Dashboard/
├── README.md
├── dashboard_preview.png           # dashboard screenshot used in this README
├── adidas_logo.png
├── dashboard/
│   ├── Adidas_US_Sales.pbix        # Power BI report
│   └── Adidas_US_Sales.pdf         # PDF export of the dashboard
└── data/
    └── Adidas_US_Sales_Datasets.xlsx
```
 
## Tools Used
 
- Power BI Desktop
- Microsoft Excel
- Python (Pandas) for cleaning and EDA in Tasks 1 and 2
 
## Related SWYNEX Tasks
 
- Task 1: Data Cleaning & Preparation (`SWYNEX-Data-Cleaning-Preparation`)
- Task 2: Exploratory Data Analysis (`SWYNEX-Exploratory-Data-Analysis`)
- **Task 3: Interactive Dashboard (this repository)**
 
## Author
 
**Shahbaz Junaid**
Data Analyst Intern, SWYNEX Technologies
 
LinkedIn: [linkedin.com/in/shahbaz-junaid](https://www.linkedin.com/in/shahbaz-junaid)
 
---
 
*Adidas names and logo are the property of their respective owner and are used here for educational purposes only.*
 
