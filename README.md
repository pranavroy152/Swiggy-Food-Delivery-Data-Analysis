# Swiggy-Food-Delivery-Data-Analysis

This project focuses on analyzing Swiggy food delivery data to understand customer ordering behavior, restaurant performance, delivery efficiency, and food category trends.
The analysis was performed using Python in Jupyter Notebook, and a dashboard was created in Microsoft Excel to present key business insights through KPI cards and visualizations.

Project Details
- Project Name: Swiggy Food Delivery Data Analysis
- Created By: Pranav Roy
- Domain: Data Analytics
- Dataset: Swiggy Food Delivery Dataset

Tools & Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Microsoft Excel
- Data Visualization

Key Performance Indicators (KPIs)
KPI| Value
Average Order Value| ₹631.52
Total Revenue| ₹9.19 Million
Average Delivery Time| 43.23 Minutes
Average Rating| 3.99

Important Formulas Used
1. Total Revenue
Calculates the total revenue generated from all orders.
total_revenue = df['Order Value'].sum()

2. Average Order Value
Average Order Value = Total Revenue / Total Number of Orders
average_order_value = (
    df['Order Value'].sum() / df['Order ID'].nunique()
)

3. Average Delivery Time
Delivery Time = Delivery Time - Order Time
df['Delivery Time'] = (
    df['Delivery Time'] - df['Order Time']
).dt.total_seconds() / 60
average_delivery_time = df['Delivery Time'].mean()

4. Average Rating
Calculates the average customer rating.
average_rating = df['Rating'].mean()
Data Visualizations & Graph Explanations

1. Order Value vs Delivery Time
A scatter plot used to understand the relationship between order value and delivery time.
- Each point represents an order.
- Helps identify whether high-value orders take longer to deliver.
- Helps identify unusual orders with high delivery times.

2. Average Order Value by City
A bar chart comparing the average order value across different cities.
- Shows customer spending patterns in different cities.
- Helps identify cities with higher average spending.
- Supports city-level business comparisons.

3. Delivery Time vs Customer Rating
A scatter plot showing the relationship between delivery time and customer ratings.
- Helps understand whether delivery delays are associated with lower ratings.
- Identifies orders with long delivery times and low customer ratings.
- Provides insights into customer satisfaction.

4. Average Customer Rating by Food Category
A bar chart comparing average customer ratings across food categories.
- Shows which food categories receive higher customer ratings.
- Helps understand customer satisfaction with different food categories.
- Supports food category performance analysis.

5. Order Amount by Food Category and City
A grouped bar chart comparing order amounts across food categories and cities.
- Shows revenue or order amount distribution across categories and cities.
- Helps identify popular food categories in different cities.
- Supports regional business analysis.

6. Average Delivery Time by City
A bar chart comparing average delivery time across cities.
- Identifies cities with higher or lower average delivery times.
- Helps evaluate delivery efficiency.
- Supports operational improvement decisions.

7. Customer Ratings by City and Food Category
A heatmap showing customer ratings across cities and food categories.
- Uses different shades of blue to represent rating values.
- Helps compare customer satisfaction across cities and food categories.
- Makes it easier to identify areas with relatively high or low ratings.

8. Top Restaurants by City and Food Category
A bar chart comparing restaurant performance across cities and food categories.
- Helps identify restaurants with higher order performance.
- Supports restaurant-level comparisons.
- Provides insights into restaurant popularity and business performance.

9. Number of Orders by Day
A bar chart showing the distribution of orders across days of the week.
- Identifies days with higher and lower order volumes.
- Helps understand weekly ordering patterns.
- Supports planning for restaurant and delivery operations.

10. Number of Orders by Hour
A bar chart showing the number of orders received during different hours.
- Identifies peak ordering hours.
- Helps understand customer ordering behavior throughout the day.
- Supports delivery partner and restaurant staffing decisions.

11. Popular Food Categories by Time Period
A heatmap showing food category popularity across different time periods.
- Helps identify food categories that are popular at different times.
- Supports understanding of customer food preferences.
- Can help restaurants plan inventory and food preparation.

12. Delivery Time vs Rating by City
A bubble scatter plot comparing delivery time and average rating across cities.
- Each bubble represents a city.
- The horizontal axis represents average delivery time.
- The vertical axis represents average rating.
- Bubble size represents the number of orders.

This graph helps compare delivery efficiency, customer satisfaction, and order volume across cities.

Project Conclusion
This project helped me understand how data analytics can be used to evaluate food delivery business performance.
The analysis provides insights into revenue generation, customer spending patterns, delivery efficiency, customer satisfaction, restaurant performance, and food category preferences.
The visualizations help identify ordering patterns, compare city-level performance, and understand the relationship between delivery time and customer ratings.
The project strengthened my practical knowledge of Python, data cleaning, data analysis, KPI calculation, and data visualization.
