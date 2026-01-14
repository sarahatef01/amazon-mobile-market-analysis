# amazon-mobile-market-analysis
 
## Project Overview
This Power BI project provides a comprehensive analysis of over 300 mobile phone listings. The goal was to transform granular e-commerce data into a two-stage strategic tool:

Market Overview: A high-level dashboard for executive decision-making.

Competitive Dynamics: A deep-dive into pricing, stock scarcity, and seller intensity.


## 📊 Dashboard Preview
![Market Overview](screenshots/market%20overview.png)
![Market Competition](screenshots/market%20competition.png)

## Key Business Insights
1. Market Composition & "The Big Picture"
Budget Dominance: The marketplace is heavily skewed toward the Budget tier ($7–$300), which accounts for the vast majority of units sold, highlighting that volume is driven by price-sensitive consumers.

Prime Shipping as a Standard: Over 72% of listings are Prime-eligible. This suggests that "Fast Shipping" is no longer a competitive advantage but a mandatory requirement for entry into this category.

High Quality Benchmark: With an average star rating of 4.09, the market is highly mature. New entrants must maintain excellent service levels just to meet the existing consumer expectation.

2. Competitive Intensity & Seller Behavior
Oversaturated Mid-Range: While Budget phones have the volume, the Mid-Range tier ($301–$800) faces the highest competitive intensity, averaging 9 offers per listing. In contrast, Premium segments average only 4, representing a potential "blue ocean" for high-end brands.

The "Scarcity" Pricing Trigger: There is a direct correlation between inventory health and discounts. Products in the Low Stock (<5) category are the most likely to be on "Price Drop" status, indicating that sellers aggressively use discounts to liquidate the final remaining units of a model.

Sustainability Gap: Only 23% of products carry "Climate Friendly" certifications. This identifies a significant growth opportunity for brands looking to differentiate themselves through eco-conscious marketing.

## Technical Implementation
### 1. Data Cleaning & Transformation (Power Query)
The raw Amazon data was "messy" and required several steps to make it ready for analysis:

Removing Duplicates: Cleaned the dataset by removing 25 duplicate rows to ensure sales numbers weren't double-counted.

Fixing Nulls (Unit Count): Replaced empty unit counts with "1", as a null value in this dataset indicated a single-unit product.

Standardizing Prices: Created a new "Original Price" column. If a product didn't have an original price listed, I used its current price to ensure calculations remained consistent.

Extracting Stock Numbers: Used text transformation to pull the exact number from phrases like "Only [number] left in stock." I kept null values here to represent products that are "Widely Available."

Sales Volume Formatting: Cleaned the "Sales Volume" column by removing text like "bought in past month" and converting symbols like "K" to "000" so the numbers could be used in charts.

### 2. Strategic Data Modeling (DAX)
I used DAX to add logic that helps a business owner make decisions:

Discount Status: Created a new column to automatically flag every transaction as either "Price Drop" or "No Discount."

Stock Status Engine: Grouped the extracted stock numbers into categories: Low Stock (<5), Limited Stock, and Standard Stock.

Price Tiering: Segmented the 300+ phones into Budget, Mid-Range, and Premium buckets based on their price points.

### 3. UI/UX & Interactivity
Navigation: Built a professional header with buttons to toggle between the Market Overview and Competitive Analysis.

Smart Filtering: Linked all visuals so that clicking a "Price Tier" or "Stock Status" updates the entire dashboard instantly.
