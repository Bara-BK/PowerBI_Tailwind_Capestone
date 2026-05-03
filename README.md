📌 Project Overview
This project is the final capstone for the Microsoft Power BI Data Analyst Professional Certificate. It demonstrates an end-to-end Business Intelligence workflow: from connecting to a cloud data warehouse (Snowflake) to delivering actionable insights through an interactive dashboard.  
+1

The goal was to analyze [describe the goal, e.g., "airline operational efficiency" or "multinational store profitability"] and provide executive-level recommendations.

🛠️ Technical Stack
Data Source: Snowflake Cloud Data Warehouse / SQL Server

ETL & Cleaning: Power Query (M Language)

Modeling: Star Schema (Fact and Dimension tables)  

Calculations: DAX (Measures, Calculated Columns, Time Intelligence)  

Visuals: Power BI Desktop & Power BI Service

📊 Key Insights & Features
Data Transformation: Cleaned and reshaped over 500 rows of raw data, handling missing values and data type optimization in Power Query.

Advanced DAX: Developed custom measures for Year-over-Year (YoY) Growth, Moving Averages, and Dynamic Ranking.

Interactive Design: Implemented Drill-throughs, Bookmarks for clearing filters, and Tooltips to enhance user experience.

🚀 Power BI Service & Automation (Tailwind Traders)
This project extends beyond static reporting by utilizing Power BI Service to ensure the executive team at Tailwind Traders receives timely, automated insights.  

🔔 Data Alerts (Proactive Monitoring)
To help the team react quickly to revenue dips, I configured Data Alerts on key performance indicators:

Threshold Monitoring: Set an alert on the Gross Revenue USD KPI tile.  

Trigger: Automated email and notification center alerts are sent if Gross Revenue falls below the $400 threshold.  

Frequency: Configured to check every 24 hours to ensure daily oversight without notification fatigue.  

📧 Email Subscriptions (Automated Distribution)
To streamline stakeholder communication, I implemented automated Subscriptions:

Sales Overview: Created a weekly subscription for the executive team to receive the "Median Sales Distribution by Country" report.  

Profitability Tracking: Set up a separate subscription for the "Profit Overview" tab to monitor margin trends.  

Benefit: This ensures data-driven decision-making becomes part of the weekly management routine without requiring manual report exports.

🔐 Security & Governance
Row-Level Security (RLS): Defined roles to ensure that regional managers only see data relevant to their specific territories.

Workspace Management: Organized assets into a dedicated workspace to manage permissions and collaboration effectively.

Security: Configured Row-Level Security (RLS) to ensure data privacy based on user roles.

📈 Dashboard Highlights
Describe your most important visuals here.

Executive Summary: High-level KPIs (Revenue, Profit Margin, Total Units).

Trend Analysis: A time-series chart showing seasonality in sales.
