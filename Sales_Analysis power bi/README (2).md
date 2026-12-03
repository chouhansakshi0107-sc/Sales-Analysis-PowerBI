### Sales Analysis Dashboard | Power BI

##### Project Overview

This Power BI project provides an interactive analysis of sales performance, regional trends, product performance and customer behavior. It brings together key performance indicators (KPIs) and visualizations across three report pages to support data-driven business decisions.



##### Project Objectives

* Monitor total sales, orders, quantity sold and average order value.
* Compare sales performance across regions, products and store locations.
* Analyze sales trends, customer segments and payment methods.
* Explore promotions, salesperson performance, product returns and delivery performance.
* 

##### Tools and Technologies

* Microsoft Power BI Desktop
* DAX measures
* CSV dataset
* Interactive charts, KPI cards, tables and slicers
* 

##### Dashboard Pages

###### 1\. Executive Sales Overview

* KPI cards: Total Sales, Total Orders, Total Quantity Sold, Average Order Value and Average Delivery Days.
* Sales by region and product using bar charts.
* Sales by payment method using a donut chart.
* Sales trends over time using a line chart.
* Interactive filters for year, product, customer type and region.
* 

###### 2\. Regional Performance

* Regional sales and order comparisons.
* Sales by store location.
* Region manager performance table with sales and order metrics.
* 

###### 3\. Product \& Customer Insights

* Sales by product.
* Orders by customer type.
* Sales by payment method and promotion.
* Salesperson performance.
* Product returns analysis.



##### Dataset



The accompanying CSV contains 200 sales records and 8 columns, covering January 1 to March 1, 2024.

|Column|Description|
|-|-|
|OrderID|Unique order identifier|
|Date|Order date|
|Region|Sales region|
|Product|Product name|
|Category|Product category|
|Sales|Recorded sales amount|
|Quantity|Quantity sold|
|Customer|Customer identifier|

## 

##### Key Findings from the Supplied CSV



|Metric|Value|
|-|-:|
|Total sales|7,681,638|
|Total orders|200|
|Total quantity sold|607|
|Average order value|38,408.19|
|Unique customers|8|
|Regions|4|
|Products|6|

* East recorded the highest sales (2,035,235), followed by South (2,012,222).
* Electronics generated 5,078,102 in sales, approximately 66.1% of total sales.
* Chair was the highest-selling product by sales value (1,358,965).
* February sales (3,874,125) exceeded January sales (3,657,001) by approximately 5.9%.
* Customer G generated the highest sales (1,202,544).

March contains only one day of data and is not directly comparable with complete months. Currency is not specified in the supplied CSV.



## Repository Files

|File|Description|
|-|-|
|[Sales Analysis powerbi.pbix](Sales%20Analysis%20powerbi.pbix)|Power BI report|
|[powerbi\_sales\_dataset 5.csv](powerbi_sales_dataset%205.csv)|Accompanying sales dataset|
|README.md|Project documentation|



## How to Use

1. Download the PBIX file from this repository.
2. Open it in Microsoft Power BI Desktop.
3. Navigate through the three report pages and explore the available filters.
4. To refresh the report, verify the source connections in Power Query and provide the original source data with the required fields.
5. 

## Conclusion

This project demonstrates interactive report design, KPI reporting and sales analysis using Power BI. The three report pages provide complementary perspectives on overall sales, regional performance and product and customer insights.

