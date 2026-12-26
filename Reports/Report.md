# Project Report: Amazon Products, Pricing & Rating Analysis

**Author:** Amit Ghumare
**Tool:** Power BI Desktop (Power Query, DAX)

## 1. Introduction
This project analyses Amazon product data to understand how products are spread across categories and price ranges, how large the discounts are, and how customers rate products. The result is a one-page interactive Power BI dashboard.

## 2. Business Questions
1. Which categories have the most products?
2. What price ranges do most products fall into?
3. How large are the discounts, and which categories discount the most?
4. How do actual and discounted prices compare across categories?
5. Which products have received the most ratings?

## 3. Dataset
- 1,351 unique products after cleaning
- Fields used: product ID, product name, category, actual price, discounted price, discount percentage, rating, rating count
- The dataset has no order, quantity or date fields, so it supports **product, pricing and rating analysis only**, not sales or trend analysis.

## 4. Data Preparation
| Step | Action |
|---|---|
| 1 | Set correct data types for price, percentage and rating columns |
| 2 | Split `category` by `\|` into `main_category` and `sub_category`, and removed the extra levels |
| 3 | Removed duplicates using `product_id` |
| 4 | Fixed an error value in the `rating` column |
| 5 | Removed review, user and image columns not needed for analysis |
| 6 | Kept missing `rating_count` values blank rather than replacing them with 0 |

## 5. Data Model and DAX
Single table (`amazon`) with these measures and columns:

- **Measures:** Total Products, Avg Rating, Total Ratings, Avg Discount, Avg Actual Price, Avg Discounted Price, Avg Savings
- **Calculated columns:** Price Range, Price Sort (used to order the price range labels)

## 6. Dashboard Overview
| Component | Purpose |
|---|---|
| KPI cards | Products (1,351), Avg Rating (4.09), Avg Savings (₹2.39K), Avg Discount (46.69%) |
| Category slicer | Filters every visual on the page |
| Products by Category | Shows catalogue distribution |
| Products by Price Range | Shows where most products are priced |
| Avg Discount by Category | Compares discount levels |
| Avg Actual vs Discounted Price | Shows the price gap by category |
| Top 10 Products by Rating Count | Shows the most reviewed products |

## 7. Key Findings
1. **Electronics dominates the catalogue** with 490 products, followed by Home & Kitchen (448) and Computers & Accessories (375). These three categories hold most of the products.
2. **Most products are affordable.** Of the 1,351 products, 501 cost under ₹500 and 499 cost ₹500–1,999, so about 74% are under ₹2,000. Only 119 products cost ₹10,000 or more.
3. **Discounts are large.** The average discount is 46.69% and the average saving is about ₹2.39K per product.
4. **Discounts vary by category.** Home Improvement has the highest average discount (about 58%), and Toys & Games has the lowest (about 12%).
5. **Electronics has the biggest price gap.** Its average actual price is about ₹10K against about ₹6K after discount.
6. **Customers rate products well.** The average rating is 4.09.
7. **Rating counts are concentrated in a few products.** The top 10 by rating count are mainly Amazon Basics HDMI cables, boAt Bassheads earphones and Redmi 9A Sport phones.

## 8. Recommendations
- Sellers in Electronics can compete on discount depth, since customers there see the largest savings.
- Products in the under ₹2,000 range face the most competition, so ratings and reviews matter most there.
- Categories with very few products (Toys & Games, Car & Motorbike, Health & Personal Care) show limited data and need more records before conclusions are drawn.

## 9. Limitations
- No sales, quantity or date data, so revenue and trends can't be analysed.
- Categories with only 1–2 products give unreliable averages.
- Total ratings can be overstated because product variants may share the same rating count.
- Missing `rating_count` values were left blank, not imputed.

## 10. Future Improvements
- Add a Product Explorer page with a detailed table and drill-through
- Add a rating band (Excellent, Good, Average, Poor) and a weighted rating measure
- Add price range and rating slicers
- Publish the report online with a public link

## 11. Conclusion
The dashboard shows a catalogue dominated by affordable Electronics products with deep discounts and strong average ratings. It meets the goal of a clear, interactive view of product, price and rating patterns, and it sets up a more advanced follow-up dashboard.