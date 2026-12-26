# Amazon Products, Pricing & Rating Dashboard

An interactive Power BI dashboard analysing Amazon product pricing, discounts and customer ratings across categories.

![Dashboard](/images/Amazon_Product_Dashboard.png)

## Objective
Understand how products are distributed across categories and price ranges, how much discount customers get, and how ratings look across the catalogue.

## Dataset
- Amazon product data with 1,351 unique products
- Columns used: product name, category, actual price, discounted price, discount percentage, rating, rating count
- Source: <add dataset link here>

## Tools Used
- Power BI Desktop
- Power Query (data cleaning)
- DAX (measures and calculated columns)

## Data Cleaning
- Set correct data types (currency, percentage, decimal)
- Split `category` into `main_category` and `sub_category`
- Removed duplicate products by `product_id`
- Fixed an error value in the `rating` column
- Removed text-heavy columns not needed for analysis (reviews, user details, image links)
- Left missing `rating_count` values blank instead of replacing them with 0

## DAX Measures
```DAX
Total Products = DISTINCTCOUNT(amazon[product_id])
Avg Rating = AVERAGE(amazon[rating])
Total Ratings = SUM(amazon[rating_count])
Avg Discount = AVERAGE(amazon[discount_percentage])
Avg Actual Price = AVERAGE(amazon[actual_price])
Avg Discounted Price = AVERAGE(amazon[discounted_price])
Avg Savings = AVERAGEX(amazon, amazon[actual_price] - amazon[discounted_price])

Price Range =
SWITCH(TRUE(),
    amazon[discounted_price] < 500, "Under ₹500",
    amazon[discounted_price] < 2000, "₹500–1,999",
    amazon[discounted_price] < 10000, "₹2,000–9,999",
    "₹10,000+")
```

## Dashboard Features
- KPI cards: Products, Avg Rating, Avg Savings, Avg Discount
- Category slicer for filtering the whole page
- Products by Category
- Products by Price Range
- Avg Discount by Category
- Avg Actual vs Discounted Price by Category
- Top 10 Products by Rating Count

## Key Insights
- Electronics has the most products (490), followed by Home & Kitchen (448) and Computers & Accessories (375).
- About 74% of products are priced under ₹2,000.
- The average discount is 46.69% and the average rating is 4.09.
- Home Improvement has the highest average discount, while Toys & Games has the lowest.
- Electronics has the largest gap between actual and discounted price.

## How to Open
1. Download `Amazon_Product_Dashboard.pbix`.
2. Open it in Power BI Desktop.
3. If prompted, point the data source to `data/amazon.csv`.

## Author
**Amit Ghumare**
[LinkedIn](https://linkedin.com/in/amit-ghumare-60246332a) | [GitHub](https://github.com/amitghumare)