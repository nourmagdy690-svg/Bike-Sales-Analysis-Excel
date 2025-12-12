# Bike-Sales-Analysis-Excel
End-to-end data analysis project using Excel to identify customer purchasing trends
# 🚲 Bike Sales Analysis Project

## 📌 Project Overview
This project involves analyzing a dataset of 1,000 customers to identify key demographics and purchasing behaviors for a bike retail company. The goal was to determine the profile of the "ideal customer" and provide data-driven recommendations to the marketing team to improve sales targeting.

**Files in this repository:**
* `Excel Project Dataset.xlsx`: The full workbook containing raw data, cleaning steps, pivot tables, and the dashboard.
* `dashboard_screenshot.png`: A snapshot of the final interactive dashboard.

## 🛠️ Tools & Process
**Tools Used:** Microsoft Excel

**Steps Taken:**
1.  **Data Cleaning:** * Removed duplicate records.
    * Standardized values (e.g., corrected "M" to "Male", "F" to "Female").
    * Converted "Commute Distance" to numeric-friendly formats (e.g., "10+ Miles" to "More Than 10 Miles").
    * Created a new column **"Age Brackets"** (Adolescent, Middle Age, Old) using nested `IF` statements to categorize customers.
2.  **Data Analysis (Pivot Tables):** * Analyzed Average Income vs. Purchase decision.
    * Analyzed Commute Distance impact on sales.
    * Analyzed Age Demographics.
3.  **Visualization:** Built an interactive dashboard with Slicers (Region, Education) to visualize the insights.

## 📊 Key Findings (The "Insights")

### 1. Income & Gender
* **Insight:** Male customers who purchased a bike had a significantly higher average income compared to those who did not.
* **Observation:** Income seems to be a stronger purchasing factor for men than for women.

### 2. Commute Distance
* **Insight:** Customers with a short commute (**0-1 Miles**) are the most likely to buy a bike.
* **Trend:** As commute distance increases (especially >10 Miles), the likelihood of purchasing a bike drops drastically.

### 3. Age Demographics
* **Insight:** The **Middle Age** bracket (31-54 years) accounts for the majority of bike sales.
* **Observation:** The "Adolescent" and "Old" categories show significantly lower engagement.

## 💡 Recommendations
Based on this analysis, I recommend the following actions for the marketing team:
1.  **Target Demographic:** Focus ad spend on **Middle-Aged Males** with higher disposable income.
2.  **Location Targeting:** Prioritize marketing in dense urban areas where commute distances are likely to be **under 1 mile**.
3.  **Campaign Strategy:** Highlight the health and convenience benefits of biking for short commutes, rather than long-distance travel.

![Dashboard] (dashboard_screenshot.png)
