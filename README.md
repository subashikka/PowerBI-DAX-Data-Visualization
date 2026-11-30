# Power BI – Sales Performance Analysis Dashboard





## 📌 Project Overview

This project focuses on analysing sales performance using **Microsoft Power BI**. The dashboard was developed to transform raw sales data into meaningful business insights through data modelling, DAX calculations, and interactive visualizations.

The analysis covers sales revenue, profit margins, order volumes, monthly sales trends, category performance, geographical distribution, and sales target achievement.

The objective is to build an interactive dashboard that helps users monitor business performance and identify trends and opportunities for improvement.

## 🎯 Project Objectives

- Prepare and analyse multiple datasets using Power BI.
- Build relationships between different data tables.
- Create calculated columns using DAX.
- Develop measures to calculate key business metrics.
- Analyse sales, profit, orders, and target performance.
- Create interactive visualizations for business reporting.
- Present insights through a structured dashboard.

## 🛠️ Tools and Technologies

| Tool / Technology          | Purpose                                  |
| -------------------------- | ---------------------------------------- |
| Microsoft Power BI Desktop | Data modelling and dashboard development |
| Power Query                | Data cleaning and transformation         |
| DAX                        | Calculated columns and measures          |
| Data Visualization         | Business performance analysis            |

## 📂 Datasets Used

The project uses three datasets:

**1. List of Orders**

- Order Date
- Customer Name
- City
- State
- Category
- Amount
- Profit

**2. Order Details**

- Order ID
- Category
- Sub-Category
- Quantity
- Amount
- Profit

**3. Sales Target**

- Category
- Month of Order Date
- Target

These datasets were used to analyse order-level details, product categories, sales performance, and monthly targets.

## ⚙️ Project Workflow

### 1. Data Preparation and Transformation

- Imported the datasets into Power BI.
- Reviewed column names and data types.
- Cleaned and transformed the data using Power Query.
- Prepared the tables for data modelling.

### 2. Data Modelling

- Created relationships between the datasets.
- Configured relationship cardinality and filter direction.
- Created a Calendar table for date-based analysis.
- Checked the model to support accurate calculations.

### 3. DAX Calculated Columns

Created calculated columns to derive additional information:

- **Category Type:** Combined Category and Sub-Category.
- **Revenue per Order:** Calculated using Amount × Quantity.
- **Sales Category:** Classified records as Above Average or Below Average based on the average amount.

### 4. DAX Measures

Developed measures to calculate important business metrics:

- Order Count
- Average Profit in Delhi
- Total Sales
- YTD Sales
- Total Target
- Minimum Target
- Profit Margin
- Maximum Profit Margin

These measures support the analysis of sales performance, profitability, and target achievement.

## 📊 Dashboard Visualizations

The dashboard includes nine visualizations:

| No. | Visualization          | Purpose                                 |
| --- | ---------------------- | --------------------------------------- |
| 1   | Clustered Column Chart | Sales Target Achievement by Category    |
| 2   | Donut Chart            | Maximum Profit Margin by Sub-Category   |
| 3   | Line Chart             | Monthly Sales Trend                     |
| 4   | Scatter Chart          | Comparison of Profit and Quantity       |
| 5   | Card Visuals           | Total Sales and Target Comparison       |
| 6   | Matrix                 | Sales Performance by Category and Month |
| 7   | Map                    | Geographic Sales Analysis               |
| 8   | Treemap                | Sales Distribution by Sub-Category      |
| 9   | Funnel Chart           | Order Count Analysis by State           |

## 📈 Key Business Metrics

The dashboard provides visibility into:

- Total Sales – overall sales performance.
- Total Target – planned sales target.
- YTD Sales – year-to-date sales performance.
- Order Count – number of unique orders.
- Profit Margin – profitability relative to sales.
- Average Profit in Delhi – location-based profit analysis.
- Minimum Target – lowest target value in the target dataset.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Importing and transforming multiple datasets.
- Creating relationships and building a data model.
- Writing DAX calculated columns and measures.
- Applying time intelligence calculations.
- Selecting appropriate visualizations for business metrics.
- Designing an interactive Power BI dashboard.
- Presenting data in a clear and meaningful way.

## 📁 Project Files

The repository contains:

- `PowerBI_Assignment2_DAX.pbix` – Power BI dashboard and data model.
- `PowerBI_Assignment2_DAX_and_Data_Visualization.pdf` – Project documentation and screenshots.
- `Dataset/` – Source datasets used in the analysis, if included.

## 🏁 Conclusion

This project demonstrates the use of Power BI for end-to-end sales performance analysis, from data preparation and modelling to DAX calculations and interactive dashboard development.

It strengthened my practical understanding of data analytics and helped me develop skills in converting raw business data into meaningful visual insights for decision-making.

## 👩‍💻 Author

**Subashini RK**

Aspiring Data Analyst | Power BI | Excel | Data Analytics

