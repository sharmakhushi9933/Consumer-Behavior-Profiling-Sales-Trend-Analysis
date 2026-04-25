# 🪔 Diwali Sales Data Analysis & Consumer Profiling

## 📌 Project Overview
This project performs an end-to-end Exploratory Data Analysis (EDA) on a Diwali retail sales dataset. The primary goal is to bridge the gap between raw data and business strategy by extracting actionable insights regarding customer demographics, regional purchasing power, and product performance. 

## 🎯 Problem Statement
During peak festive seasons, businesses face the challenge of optimizing inventory and targeting marketing campaigns effectively. This project analyzes historical sales data to map consumer behavior, identifying exactly *who* the highest-value customers are and *what* they are buying, enabling data-driven decision-making for future retail strategies.

## 🛠️ Tools & Technologies Used
* **Programming Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

## 📊 Key Objectives
1. **Data Cleaning & Preprocessing:** Handle missing values, drop irrelevant/blank columns, and standardize data types to ensure high data integrity.
2. **Exploratory Data Analysis (EDA):** Analyze the distribution of customers across various parameters.
3. **Demographic Segmentation:** Map purchasing behavior based on Gender, Age Group, Marital Status, State, and Occupation.
4. **Product Analysis:** Identify the top-performing product categories driving the highest revenue and order volumes.

## 🔍 Project Workflow
1. **Data Ingestion:** Imported the dataset handling encoding errors (`unicode_escape`).
2. **Data Transformation:** Cleaned the data by removing nulls and standardizing data types (e.g., converting 'Amount' to integer).
3. **Visualization & Aggregation:** Used `seaborn` (bar plots, count plots) to aggregate sales data by different demographic groupings.
4. **Insight Generation:** Synthesized individual visualizations into a cohesive customer profile.

## 💡 Key Business Insights & Conclusion
Through rigorous analysis, the project identified the most profitable customer segment:
> **"Married women between the age group of 26-35 years, residing in UP, Maharashtra, and Karnataka, working in the IT, Healthcare, and Aviation sectors, are significantly more likely to purchase products from the Food, Clothing, and Electronics categories."**

**Business Impact:** These findings provide a clear directive for retail strategy. Businesses can utilize this profile to run highly targeted digital marketing campaigns, tailor promotional offers, and ensure supply chain readiness for specific product categories in key states.

## 🚀 How to Run this Project
1. Clone the repository to your local machine:
   ```bash
   git clone [https://github.com/your-username/diwali-sales-analysis.git](https://github.com/your-username/diwali-sales-analysis.git)
