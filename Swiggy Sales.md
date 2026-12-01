**Project summary**

Built an interactive Excel dashboard analysing food orders across India from 1,97,416 Swiggy orders. It shows KPIs (total orders, average price, average rating, total ratings), how sales, ratings and order volume vary by state, region, dish type and category, and the top restaurants, all controlled by four slicers.

**Tools & Skills**

- **Tool:** Microsoft Excel (Tables, PivotTables, Slicers, PivotCharts, Map Chart)
- **Data Type:** Structured food-order data (about 1.97 lakh records, 12 fields including state, city, order date, restaurant, category, dish name, price, rating and rating count)
- **Data Preparation:** cleaned the raw data into a separate sheet (197,430 → 197,416 rows) used as the single source for all PivotTables. Standardised state names with UPPER and TRIM.
- **Feature Engineering:** added a Dish Type column (Veg / Non-Veg) and a Region column (North, South, East, West) using a SWITCH formula, with an "Other / Review" fallback so no record is dropped.
- **PivotTables:** 9 summaries covering orders by day and month, average price and rating by category, total sales by state, total ratings, top restaurants and Veg vs Non-Veg split.
- **Dashboard Design:** KPI cards and linked charts (filled map, Dish Type split, Top 10 Categories, Top 5 Restaurants) controlled by slicers for Dish Type, Region, State and Month.
- **KPI Analysis:** No. of Orders (1,97,416), Average Price (₹268.52), Average Rating (4.34), No. of Ratings (55,98,167).
- **Trend Analysis:**
  - **Dish preference:** Veg makes up 72.7% of orders and Non-Veg 27.3%.
  - **Top restaurants:** McDonald's (13,530), KFC (12,961), Burger King (7,113), Pizza Hut (6,529) and Domino's (5,489) together hold about 23% of all orders.
  - **State sales:** Karnataka leads with ₹54.6 lakh, about 10% of the ₹5.30 crore total order value. Sikkim, Nagaland and Mizoram are the lowest.
  - **Category ratings:** Sweets (4.46) and Burgers & Wraps (4.41) rate highest. Hot & Crispy Chicken & Wings rates lowest (4.29).
  - **Customer engagement:** "Recommended" items receive about 59% of all ratings in the top 10 categories.
- **Business Insights:**
  - Veg-friendly menus and combos can reach the majority of customers.
  - Sweets and Burgers & Wraps are strong categories for promotions.
  - Party and celebration items (₹4,000–5,500 average) can raise revenue per order.
  - Under-served states, especially in the North-East, offer room for growth.
  - A small group of chains dominates order volume, so smaller restaurants need deals or unique dishes to compete.
  - <img width="1920" height="1020" alt="Swiggy Sales SS" src="https://github.com/user-attachments/assets/cffea236-a135-4ba1-b260-069a4cef61e0" />

