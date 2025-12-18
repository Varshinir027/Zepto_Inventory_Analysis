🛒 Zepto E-commerce SQL Data Analyst Project

📌 Project Overview

The objective of this project is to replicate how data analysts in retail and e-commerce environments use SQL to:

Design and work with a realistic e-commerce inventory database

Conduct Exploratory Data Analysis (EDA) to understand products, pricing, and availability

Apply data cleaning techniques to fix inconsistencies, handle missing values, and standardize units

Develop business-driven SQL queries to extract insights related to inventory, pricing, stock levels, and revenue potential

📁 Dataset Overview

The dataset is obtained from Kaggle
 and was originally scraped from Zepto’s product listings. It closely resembles the kind of inventory data commonly found in real-world e-commerce systems.

Each record represents a unique SKU (Stock Keeping Unit). The presence of repeated product names reflects real catalog behavior, where the same item may exist in multiple package sizes, weights, categories, or discount structures.

🧾 Columns

* sku_id – Unique identifier for each product record (synthetic primary key)

* name – Product name as listed

* category – Product category (e.g., Fruits, Snacks, Beverages)

* mrp – Maximum Retail Price (converted from paise to ₹)

* discountPercent – Percentage discount applied on MRP

* discountedSellingPrice – Final selling price after discount (₹)

* availableQuantity – Number of units available in inventory

* weightInGms – Product weight in grams

* outOfStock – Indicator of stock availability

* quantity – Units per package


📊 Business Insights

- Identified top products offering the highest discounts

- Flagged high-MRP products that are currently out of stock

- Estimated potential revenue at the category level

- Isolated premium products with minimal discounts

- Ranked categories based on average discount levels

- Calculated price per gram to assess value-for-money products

- Segmented products by weight (low, medium, bulk)

- Computed total inventory weight per category

