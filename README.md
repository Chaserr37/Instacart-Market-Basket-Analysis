# Instacart Market Basket Analysis

## Business Problem
Instacart wants to understand customer purchasing patterns to improve marketing, inventory management, and product recommendations. The goal of this project is to analyze market baskets, uncover trends in product purchases, and identify items that drive repeat purchases.

## Project Summary
This project examines customer shopping behavior using Instacart data. It focuses on identifying popular products, analyzing reorder patterns, and understanding how customers prioritize items in their carts. The analysis includes exploratory data analysis (EDA), frequency counts, and visualizations to provide actionable business insights.

## Dataset
The dataset contains multiple tables, including:
- `products`: Product details (name, aisle, department)
- `orders`: Customer order history
- `order_products`: Details of products in each order (including reorder flags)
- Additional customer, aisle, and department data  

*Note: Dataset is proprietary and not included; the notebook demonstrates workflow and analysis.*

## Tools & Technologies
- Python 3  
- Pandas, NumPy  
- Matplotlib, Seaborn  

## Approach / Methodology
1. **Data Loading:** Imported necessary libraries and loaded datasets into Pandas dataframes.  
2. **Data Cleaning:** Checked for missing values and duplicates, and filled missing `product_name` values with `"Unknown"`.  
3. **Descriptive Statistics:** Explored columns like `add_to_cart_order` to understand ranges and customer behavior.  
4. **Removing Duplicates:** Ensured data integrity by dropping duplicate rows across dataframes.  
5. **Customer Behavior Analysis:** Examined order patterns, including most popular days, reorder intervals, and peak ordering hours.  
6. **Day-of-Week Comparison:** Compared orders on Wednesdays vs. Saturdays to identify mid-week vs. weekend trends.  
7. **Customer Order Distribution:** Calculated distribution of orders per customer, finding that most customers place 1–2 orders before a sharp drop-off.  
8. **Top Products Analysis:** Identified top 20 most frequently ordered products and visualized with a histogram; most were produce items, with milk as the only non-produce item.  
9. **Order Size Analysis:** Determined that most orders contain 5–6 items on average, with the majority falling between 1–20 items.  
10. **Top Reordered Products:** Analyzed products most frequently reordered by customers; bananas emerged as the top item.  
11. **Product-Level Reorder Proportion:** Calculated the fraction of each product’s orders that were reorders to identify highly loyal purchase items.  
12. **First Items in Cart Analysis:** Examined the first 20 items customers add to their carts, highlighting staples like produce, dairy, and beverages.  

## Key Insights
- Most orders contain 5–6 items, with a range of 1–20 items.  
- Produce items dominate both the **top 20 most ordered products** and **most frequently reordered items**.  
- Bananas are the **most frequently reordered product**, highlighting high repeat demand.  
- First items added to carts are primarily produce, dairy, and beverages, aligning with overall popularity trends.  
- Patterns suggest that **app design may influence first-added items**, but staples consistently drive engagement.  

## Conclusion
The analysis provides actionable insights into customer purchasing behavior:  
- Staple items like produce and dairy dominate both initial and repeat purchases.  
- Understanding reorder patterns and first-added items can inform **inventory management, promotions, and personalized recommendations**.  
- These insights can help Instacart optimize the shopping experience and encourage repeat engagement.
