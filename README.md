
# Superstore Sales & Profit Analysis (Pandas Project)

## Project Overview
This project performs an end-to-end sales analysis on the **Sample Superstore Dataset** to identify sales trends, profit drivers, loss-making segments, and customer/product performance.  
The goal is to generate business insights that can help improve profitability and decision-making.



# Objective
- Analyze overall sales and profit performance
- Identify top-performing and loss-making categories/sub-categories
- Study monthly sales trends and regional performance
- Evaluate the impact of discounting on profitability
- Analyze shipping performance using delivery time metrics


# Dataset
- Dataset Name: Sample - Superstore  
- Data Type: Retail Orders Dataset  
- Contains: Orders, Customer Info, Product Info, Sales, Profit, Discount, Region/State details



# Tools & Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab



# Data Cleaning & Feature Engineering
Steps performed:
- Cleaned and standardized column names
- Converted `order_date` and `ship_date` into datetime format
- Checked and handled duplicates and missing values
- Created new analytical columns:
  - `year`
  - `month`
  - `month_num`
  - `delivery_days`
  - `profit_margin`



# Key Analysis Performed
- Total sales, profit, and total orders calculation
- Category-wise and sub-category-wise performance analysis
- Top 10 products by sales and profit
- Top 10 customers by sales and profit
- Region-wise and state-wise sales/profit analysis
- Monthly sales trend analysis
- Discount vs profit relationship analysis
- Shipping mode analysis using average delivery time



# Key Insights
- Technology category contributes the highest overall sales.
- Some sub-categories such as **Tables** generate consistent negative profit.
- The **West region** contributes the highest profit compared to other regions.
- Monthly sales show seasonal patterns with noticeable peaks in specific months.
- Higher discounts generally reduce profitability and impact overall profit margin.
- A small set of products and customers contribute a large share of total revenue.



# Recommendations
- Reduce discounting on loss-making sub-categories and monitor margin impact.
- Focus marketing and inventory planning on high-profit products and categories.
- Improve strategy in low-profit regions using targeted campaigns and pricing optimization.
- Optimize shipping mode selection by balancing delivery speed and profitability.
- Build customer retention strategies for repeat high-value customers.



# Conclusion
This project demonstrates practical data analytics skills using Pandas, including data cleaning, feature engineering, EDA, visualization, and business insight generation. The analysis highlights key areas where the business can improve profitability and operational efficiency.



# Project Files
- `Untitled.ipynb` → Full analysis notebook  
- `cleaned_superstore.csv` → Cleaned dataset 

---

