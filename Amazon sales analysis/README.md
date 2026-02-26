## Amazon Sales Analysis Dashboard 📊
This is my first Power BI project, where I transformed raw Amazon sales data into an interactive dashboard to track business performance and seasonality.

###🚀 The Goal
The objective was to move beyond static spreadsheets and create a dynamic "Scoreboard" that highlights KPIs (Key Performance Indicators) like Year-to-Date (YTD) sales and product trends.

#🛠️ The Process
1. Data Cleaning & Transformation
Tool: Power Query

Action: I imported the raw dataset, handled missing values, and ensured all data types (Dates, Currency, etc.) were correct for analysis.

2. Data Modeling
Date Table: I built a custom Date Table from scratch. This was essential for "Time Intelligence," allowing me to compare sales across different months, quarters, and years.

Relationships: I linked the sales data to the Date Table to ensure all filters (slicers) worked accurately across the entire report.

3. DAX Calculations
I wrote several DAX (Data Analysis Expressions) measures to create the logic behind the visuals:

YTD & QTD Sales: To track how the business is performing against the current year and quarter.

Total Reviews: To measure customer engagement across different products.

% of Sales: To see which product categories (like Men's Shoes) are driving the most revenue.

4. UI/UX Design
Theme: I chose a Dark Mode interface to make the high-level KPIs pop.

Interactivity: I added slicers for "Product Category" and "Quarter" so users can drill down into specific data points.

###📈 Key Insights
Seasonality: There is a significant sales spike starting in September, indicating a strong Q4 performance.

Top Category: Men’s Shoes are the primary revenue driver, accounting for nearly $1M in YTD sales.

Engagement: SanDisk products lead in customer reviews, suggesting high volume and brand trust.

###📂 Repository Contents
Amazon_Sales_Dashboard.pbix: The full Power BI file.

Amazon_Data.csv: The raw dataset used for this analysis.

Dashboard_Screenshot.png: A preview of the final report.
