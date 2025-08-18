# PowerBI_Practical_Exam-Patrick-
Business Intelligence Summer Semester Assessment
# Sales Analysis Power BI Project

## Overview
This project involves building a Power BI report to analyze company sales performance.  
The objective is to create a clean **star schema model**, apply **DAX measures** for insights, fix data quality issues, and design interactive dashboards that provide sales, product, and customer insights.  

---

## Data Preparation

### Data Sources
- **Sales Data** – Includes transaction details such as `OrderDate`, `SalesAmount`, `Quantity`, `Profit`, and `ProductKey`.
- **Product Lookup** – Contains product details such as `ProductName`, `Category`, and `Subcategory`.
- **Customer Data** – Information on customers and their associated region.
- **Date Table** – Custom table to support time intelligence functions.

### Issues Identified
1. **Wrong Data Types** – Some `Date` values were stored as text and had to be corrected.  
2. **Circular Filtering** – Present in product-related tables due to redundant relationships. This was removed to ensure a clean star schema.  
3. **Redundant Columns** – Surrogate keys and unnecessary columns were hidden.  

### Data Model
- Implemented a **star schema** with `Sales Fact` table at the center, connected to `Product`, `Customer`, and `Date` dimension tables.  
- Relationships were carefully validated to avoid circular dependencies.  

📌 *Screenshot Placeholder: Data Model*  
![Data Model](screenshots/data_model.png)

---

## Measures

Key DAX measures created:
- **Total Sales** = `SUM(Sales[SalesAmount])`
- **Total Profit** = `SUM(Sales[Profit])`
- **Outlier Profiling** = `PERCENTILEX.INC ( ALL ( 'Sales' ), 'Sales'[SalesAmount], 0.99 )`
- **Profit Margin** = `DIVIDE([Total Profit], [Total Sales], 0)`

📌 *Screenshot Placeholder: Measures in Power BI*  
![Measures](screenshots/measures.png)

---

## Data Visualizations

The report was structured into **three main pages**:

### Page 1: Sales Overview
- **Line Chart** – SalesAmount over Time (by Month) with trendline and forecast.  
- **KPIs** – Total Sales, Profit, and Quantity.  
- **Map** – Sales by Country/State with bubble size for Quantity; drill-down enabled to City.  
- **Slicers** – Year, Category, and Region (sync enabled across all pages).  

📌 *Screenshot Placeholder: Sales Overview Page*  
![Sales Overview](screenshots/sales_overview.png)

---

### Page 2: Product Analysis
- **Bar Chart** – Top 10 Products by SalesAmount, sorted descending, with data labels and Profit tooltips.  
- **Scatter Plot** – Profit vs. Quantity, sized by SalesAmount.  
- **Decomposition Tree** – Analyze Sales by Category → Subcategory → Product.  
- **Bookmarks** – Switch views between **Top Performers** and **Bottom Performers**.  

📌 *Screenshot Placeholder: Product Analysis Page*  
![Product Analysis](screenshots/product_analysis.png)

---

### Page 3: Customer Insights
- **Table Visual** – Top Customers by Sales with conditional formatting (red for low profit).  
- **Multi-row Card** – Displays KPIs such as Avg. Sales per Customer, High-Value Customers, and Profitability.  

📌 *Screenshot Placeholder: Customer Insights Page*  
![Customer Insights](screenshots/customer_insights.png)

---

## Key Insights
- **94.8% of Sales came from Bikes** – indicating high product concentration risk.  
- Outlier transactions significantly skew overall sales distribution.  
- Certain regions show lower profitability despite high sales volumes.  

---

## Recommendations
1. **Diversify Sales Portfolio** – Reduce over-reliance on bikes by promoting other categories.  
2. **Address Data Quality** – Ensure correct data types at the source to reduce cleaning efforts.  
3. **Monitor Outliers** – Large sales transactions should be reviewed for accuracy.  
4. **Regional Strategy** – Improve profit margins in low-performing regions through targeted promotions.  
5. **Improve Data Governance** – Prevent circular filtering by enforcing clear relationship rules in future models.  

---



## Screenshots

- [x] Data Model → `screenshots/data_model.png`  
- [x] Measures → `screenshots/measures.png`  
- [x] Sales Overview Page → `screenshots/sales_overview.png`  
- [x] Product Analysis Page → `screenshots/product_analysis.png`  
- [x] Customer Insights Page → `screenshots/customer_insights.png`  

---

## Author
**Patrick Keegan**  




