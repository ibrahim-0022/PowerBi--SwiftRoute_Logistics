# 🚚 SwiftRoute Logistics Dashboard

## 📌 Project Overview

The **SwiftRoute Logistics Dashboard** is an interactive business intelligence dashboard developed using Microsoft Power BI to monitor and analyse logistics operations, order trends, delivery performance, hub efficiency, driver performance, and vehicle utilization.

The dashboard provides actionable insights into key operational metrics, helping management evaluate business performance, identify operational bottlenecks, monitor order volumes, and make data-driven decisions.

It covers four major analytical areas: **Order Analysis, Hub Performance, Driver Performance, and Vehicle Performance**, providing a comprehensive view of logistics operations.

## 📸 Dashboard Preview

![SwiftRoute Logistics Project](./Dashboard/Screenshot/Dashboard.PNG)


## 🎯 Project Objectives

- Monitor overall logistics and delivery performance.
- Track monthly order trends and Month-over-Month (MoM) growth.
- Analyse on-time delivery performance and customer satisfaction.
- Evaluate hub capacity and operational efficiency.
- Monitor driver experience, ratings, and delivery delays.
- Analyse vehicle availability and order distribution by vehicle model.
- Support data-driven decision-making and operational improvements.

## 📊 Dashboard Modules & KPIs

### 1. Overview Dashboard

Provides a high-level summary of logistics business performance through four key KPIs.

| KPI | Description |
|---|---|
| Total Orders | Total number of orders for the selected year and month. |
| Previous Month Orders | Total orders recorded in the previous month. |
| MoM Order Growth (%) | Percentage increase or decrease in orders compared to the previous month. |
| On-Time Delivery Rate (%) | Percentage of deliveries completed on or before the expected delivery date. |
| Previous Month On-Time Rate | On-time delivery percentage for the previous month. |
| MoM Change in On-Time Rate (%) | Month-over-month change in on-time delivery performance. |
| Customer Satisfaction Score (CSAT %) | Overall customer satisfaction percentage for the selected month. |
| Previous Month CSAT | Customer satisfaction percentage for the previous month. |
| MoM Change in CSAT (%) | Month-over-month change in customer satisfaction. |
| Average Delivery Time (Hours) | Average time taken to complete deliveries. |
| Previous Month Delivery Time | Average delivery duration for the previous month. |
| MoM Change in Delivery Time (%) | Percentage change in average delivery duration compared to the previous month. |

### 2. Hub Performance Dashboard

Focuses on monitoring hub capacity, workload distribution, and operational efficiency.

| KPI | Visualization | Business Purpose |
|---|---|---|
| Total Number of Hubs | KPI Card | Displays the total operational hubs to assess network size and coverage. |
| Orders Processed vs Hub Capacity | Clustered Column Chart | Compares actual order volumes against hub capacity to identify overloaded and underutilized hubs. |
| Hub Performance Ranking | Ranked Bar Chart | Identifies top-performing and underperforming hubs based on operational efficiency. |

### 3. Driver Performance Dashboard

Provides insights into driver workforce strength, experience, ratings, and delivery delays.

| KPI | Visualization | Business Purpose |
|---|---|---|
| Number of Drivers | KPI Card | Displays the total number of active drivers for workforce planning. |
| Experience vs Rating | Scatter Plot | Analyses the relationship between driver experience and performance ratings. |
| Drivers with Most Delays | Bar Chart | Identifies drivers associated with the highest number of delivery delays for targeted performance improvement. |

### 4. Vehicle Performance Dashboard

Monitors fleet size, vehicle availability, and vehicle-wise order distribution.

| KPI | Visualization | Business Purpose |
|---|---|---|
| Number of Vehicles | KPI Card | Displays the total fleet size for capacity planning. |
| Active Vehicles | Donut Chart | Shows active vehicles and helps monitor fleet availability. |
| Total Orders by Vehicle Model | Bar Chart | Compares order volumes across vehicle models to identify utilization patterns. |

## 📅 Date Table & Time Intelligence

A dedicated **Date Table (Calendar Table)** was created to support accurate time-based analysis and dynamic reporting.

The Date Table enables year-wise and month-wise filtering and helps calculate monthly performance metrics.

### Key Features

- Created a separate Date Table for consistent date-based analysis.
- Established a relationship between the Date Table and the relevant transaction date in the dataset.
- Added Year, Month Number, Month Name, and other useful date attributes.
- Enabled Year and Month slicers for interactive dashboard filtering.
- Implemented Previous Month calculations for KPI comparisons.
- Used DAX time intelligence to calculate Month-over-Month (MoM) growth and performance changes.
- Supported dynamic analysis across different reporting periods.

## 📈 Key Analytical Insights

The dashboard is designed to help answer important business questions:

- How many orders were processed during the selected month?
- Is the order volume increasing or decreasing compared to the previous month?
- What percentage of deliveries are completed on time?
- Is customer satisfaction improving or declining?
- Are average delivery times increasing or decreasing?
- Which hubs are operating above or below their capacity?
- Which hubs demonstrate the best operational performance?
- Is there a relationship between driver experience and performance ratings?
- Which drivers are associated with the highest number of delays?
- How effectively are vehicles being utilized across different models?

## 🛠️ Tools & Technologies

- **Power BI** – Dashboard development and data visualization.
- **Power Query** – Data cleaning and transformation.
- **DAX (Data Analysis Expressions)** – KPI calculations, MoM comparisons, and time intelligence.
- **Date Table** – Calendar-based filtering and time intelligence analysis.

## 💡 Business Value

The SwiftRoute Logistics Dashboard helps logistics management:

- Improve delivery efficiency and operational visibility.
- Identify hubs with capacity-related issues.
- Monitor and improve driver performance.
- Optimize vehicle utilization.
- Track customer satisfaction and delivery reliability.
- Compare current and previous month performance.
- Make informed operational and strategic decisions.

## 📂 Repository Structure

```text
SwiftRoute Logistics Dashboard/
│
├── README.md
│
├── Dashboard/
│   ├── SwiftRoute Logistics Dashboard.pbix
│   └── Screenshots/
│       └── Dashboard.png
│
└── Dataset/
    ├── Drivers.csv
    ├── Hubs.csv
    ├── Orders.csv
    └── Vehicles.csv
```

*Note: Update the file names and folder structure according to the files uploaded to your GitHub repository.*

## 👨‍💻 Author - Ibrahim

Created as a Business Intelligence and Data Analytics project using Microsoft Power BI.

**Project:** SwiftRoute Logistics Dashboard

**Focus Areas:** Logistics Analytics | KPI Monitoring | Operational Performance | Data Visualization | DAX | Time Intelligence
