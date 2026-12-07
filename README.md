# WeIntern Week 1 Internship Project
## E-Commerce Sales Data Analysis

### 1. Project Overview

This project was completed as part of the WeIntern Week 1 Data Science Internship.

The objective is to clean an e-commerce sales dataset, perform exploratory
data analysis, calculate important business KPIs, identify customer and sales
trends, and create meaningful visualizations.

### 2. Dataset Overview

- Original dataset records: 571
- Records after duplicate removal: 564
- Original columns: 11
- Final cleaned dataset columns: 15
- Dataset domain: E-commerce sales

### 3. Task 1: Data Cleaning

The following data-cleaning operations were performed:

- Inspected the raw dataset.
- Identified and removed 7 duplicate records.
- Checked missing values.
- Standardized category names.
- Standardized payment modes and delivery statuses.
- Converted Order Date into datetime format.
- Checked invalid quantities and unit prices.
- Created a Calculated Amount column.
- Compared Total Amount with Calculated Amount.
- Identified amount mismatches.
- Exported the cleaned dataset.

### 4. Task 2: Exploratory Data Analysis and Sales Analysis

The following business KPIs and analyses were performed:

#### Key Performance Indicators

- Total Revenue
- Total Orders
- Average Order Value
- Total Units Sold
- Top-Selling Category
- Top Revenue-Generating Product

#### Sales and Trend Analysis

- Category-wise revenue analysis.
- Monthly revenue trend analysis.
- City-wise revenue analysis.
- Delivery status analysis.
- Top product revenue analysis.

#### Customer Analysis

- Customer purchase frequency.
- Repeat customer identification.
- Repeat customer revenue contribution.
- Customer purchasing patterns.

#### City-wise Revenue Analysis

Revenue was compared across the following cities:

| City | Revenue |
|---|---:|
| Aurangabad | ₹2,48,751 |
| Nagpur | ₹2,45,855 |
| Pune | ₹2,17,465 |
| Mumbai | ₹2,01,674 |
| Nashik | ₹1,72,124 |
| Nanded | ₹1,60,184 |
| Kolhapur | ₹1,59,920 |
| Thane | ₹1,33,806 |

Key observations:
- Aurangabad generated the highest revenue.
- Nagpur ranked second in revenue.
- Thane had the lowest revenue among the listed cities.

### 5. Task 3: Data Visualization

The following visualizations were created:

1. Bar Chart – Revenue by Product Category.
2. Line Chart – Monthly Revenue Trend.
3. Pie Chart – Delivery Status Distribution.
4. Bar Chart – Revenue by City.
5. Dashboard – Combined KPI summary and visualizations.

### 6. Key Findings

- Electronics was the highest revenue-generating category.
- Cookware Set was the top revenue-generating product.
- July recorded the highest monthly revenue.
- Aurangabad was the highest revenue-generating city.
- Nagpur was the second-highest revenue-generating city.
- Repeat customers contributed a major share of identified customer revenue.
- Delivery status analysis highlighted delivered, pending, cancelled,
  shipped, and returned orders.

### 7. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

### 8. Project Folder Structure

WeIntern_Week1_Final_Project/
|
|-- data/
|   |-- raw/
|   |-- cleaned/
|
|-- notebooks/
|
|-- outputs/
|   |-- charts/
|   |-- dashboard/
|
|-- reports/
|
|-- screenshots/
|
|-- README.md
|-- requirements.txt

### 9. Limitations and Assumptions

- Records with amount mismatches were excluded from the KPI analysis.
- Records with invalid quantities or unit prices were excluded.
- Missing order dates were excluded from monthly trend analysis.
- Customer analysis was performed using records with available Customer IDs.
- City-wise revenue was calculated using validated sales records.
- Revenue grouped by delivery status represents associated order value,
  not necessarily revenue collected.

### 10. Conclusion

This project demonstrates practical skills in data cleaning,
exploratory data analysis, KPI calculation, customer analysis,
sales trend analysis, city-wise analysis, and data visualization
using Python.