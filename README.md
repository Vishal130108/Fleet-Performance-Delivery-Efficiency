🚛 Transport Operations Dashboard | Power BI

📌 Project Overview

The Transport Operations Dashboard is an interactive Business Intelligence solution developed using Microsoft Power BI to analyze and monitor transportation and fleet operations. The dashboard consolidates operational data into meaningful insights, enabling stakeholders to evaluate delivery performance, fuel efficiency, maintenance expenses, and transportation costs.

By integrating multiple datasets, performing data transformation, creating business metrics using DAX, and leveraging AI-powered visualizations, the dashboard supports data-driven decision-making for improving operational efficiency and optimizing fleet performance.

🎯 Business Objective

The primary objective of this project is to provide a centralized dashboard that enables logistics and operations managers to:

Monitor fleet performance and transportation efficiency.
Evaluate on-time delivery performance across destinations.
Analyze vehicle maintenance costs and operational expenses.
Track fuel efficiency trends over time.
Identify operational factors influencing delivery performance.
Support informed business decisions through interactive visualizations and AI-powered analytics.
📂 Dataset Information
Dataset Name

Transport Operations Dataset

Tables Used

1. Trip_Data

Contains trip-level operational information including:

Trip ID
Vehicle ID
Driver ID
Origin
Destination
Distance (km)
Fuel Consumed
Fuel Cost
Fuel Efficiency
Delivery Date
Delivery Status

2. Vehicle_Master

Contains vehicle-related information including:

Vehicle ID
Vehicle Type
Capacity (kg)
Maintenance Cost
🛠️ Data Preparation

The following data preparation steps were performed before developing the dashboard.

Data Cleaning
Imported datasets into Power BI.
Validated data types for all columns.
Identified missing values.
Replaced missing Fuel Consumption values using Mean Imputation in Power Query.
Verified data consistency and removed data quality issues where required.
Data Modeling

Created a One-to-Many (1:*) relationship between:

Vehicle_Master[Vehicle_ID]
        │
        ▼
Trip_Data[Vehicle_ID]

This relationship enabled seamless analysis across operational and vehicle-related data.

📊 DAX Measures

The following business measures were developed using DAX.

Fuel Efficiency
Fuel Efficiency =
Distance_km / Fuel_Consumed_L

Calculates the distance travelled per litre of fuel consumed.

On-Time Trips

Counts all trips delivered on time.

Total Trips

Counts the total number of trips.

On-Time Delivery %
On-Time Delivery % =
On-Time Trips / Total Trips

Measures overall delivery performance.

Average Cost per km
Average Cost per km =
(Fuel Cost + Maintenance Cost) / Distance

Calculates the average transportation cost incurred per kilometre travelled.

Average Maintenance Cost

Calculates the average maintenance cost for each vehicle type.

📈 Dashboard Visualizations

The dashboard includes the following interactive visualizations.

KPI Cards
Average Cost per km
On-Time Delivery %

Note: The original requirement specified an "Average Delivery Time" KPI. However, the dataset did not contain delivery duration or timestamp fields (such as Pickup Time or Delivery Time). Therefore, this KPI was replaced with On-Time Delivery %, which is supported by the available data.

Bar Chart

On-Time Delivery Percentage by Destination

Provides a destination-wise comparison of delivery performance.

Line Chart

Fuel Efficiency Trend by Delivery Date

Tracks changes in fuel efficiency over time to identify operational trends.

Pie Chart

Vehicle Type vs Average Maintenance Cost

Displays the distribution of maintenance costs across different vehicle types.

🤖 AI-Powered Visualizations
Q&A Visual

Natural language queries enable users to retrieve business insights interactively.

Example Query

Average Cost per km by Vehicle Type
Key Influencers

Analyzes the factors influencing delivery status using:

Distance (km)
Vehicle Type
Driver ID

Observation: The dataset contains only 50 records (30 On-Time and 20 Late deliveries). Due to the limited dataset size, the Top Segments analysis could not identify statistically significant patterns. This is a limitation of the available data rather than the dashboard implementation.

Decomposition Tree

Breaks down Average Cost per km by:

Vehicle Type
Maintenance Cost
Distance (km)

This visual helps identify the primary cost drivers in transportation operations.

💡 Key Business Insights
Delivery performance can be monitored across different destinations to identify areas requiring operational improvement.
Fuel efficiency trends provide visibility into vehicle performance over time.
Maintenance cost analysis enables comparison of operational expenses across vehicle categories.
Cost per kilometre analysis helps identify cost-intensive transportation segments.
AI-powered analytics assist in understanding factors affecting delivery performance and transportation costs.

📌 Business Recommendations

Improve Delivery Performance

Analyze destinations with lower on-time delivery percentages to optimize delivery schedules and route planning.

Optimize Fleet Maintenance

Implement preventive maintenance strategies for vehicles with higher maintenance costs to reduce unexpected breakdowns and operational expenses.

Improve Fuel Efficiency

Continuously monitor fuel efficiency trends to identify underperforming vehicles and improve fuel management practices.

Reduce Transportation Costs

Monitor cost per kilometre across vehicle types to identify opportunities for cost optimization.

Enable Continuous Operational Monitoring

Leverage the dashboard for regular performance reviews and data-driven operational planning.

🛠️ Tools & Technologies

Microsoft Power BI

Power Query

DAX (Data Analysis Expressions)

Data Modeling

AI Visuals

Data Visualization

🎯 Skills Demonstrated

Data Cleaning

Data Transformation

Data Modeling

Relationship Management

DAX Measure Development

Business KPI Design

Dashboard Development

AI-Powered Analytics

Business Intelligence Reporting

Data Storytelling

<img width="868" height="488" alt="image" src="https://github.com/user-attachments/assets/9c6a01d6-2ea8-4789-b636-f758eb4c11bd" />


📌 Conclusion

The Transport Operations Dashboard demonstrates how business intelligence can transform operational data into actionable insights. Through data preparation, modeling, DAX calculations, interactive visualizations, and AI-powered analytics, the dashboard provides a comprehensive view of transportation performance, enabling stakeholders to monitor key metrics, optimize fleet utilization, reduce operational costs, and improve delivery efficiency.

👨‍💻 Author

Vishal Kannan

Aspiring Data Analyst

Skills: Power BI • SQL • Python • Excel • DAX • Power Query • Data Visualization • Business Intelligence
