# Myntra_Fashion_Clothing_Project_Excel
Data analytics project on Myntra fashion,clothing sales data using Excel. Includes data cleaning, removing duplicates, and analysis using IF, VLOOKUP, XLOOKUP, INDEX-MATCH, pivot tables, and dashboards for sales trend insights.

📌 Overview
This project involves cleaning, analyzing, and building lookup-based insights on a Myntra Fashion Clothing dataset using Microsoft Excel. The goal is to demonstrate practical Excel skills — data cleaning, aggregation, conditional labeling, and advanced lookup functions (VLOOKUP, XLOOKUP, INDEX-MATCH) — on a real-world e-commerce dataset.

🗂️ Dataset
The dataset contains product-level details from Myntra, including fields such as:
Product ID
Brand
Price / Discount Price
Discount Offer
Rating
Size Option
Category

🛠️ Project Tasks

A. Data Cleaning and Preparation

Checked for duplicate values in the dataset and removed them.
Standardized the DiscountOffer column to a single, uniform format.
Identified rows where both DiscountPrice and DiscountOffer were null, and filled DiscountPrice with the average discount price of the respective category.
Replaced all null values in the SizeOption column with "Not Available".

B. Data Analysis

Calculated the overall average original price for products with ratings greater than 4.
Counted the number of products with a discount offer greater than 50% OFF.
Counted the number of products available in size "M".
Created a new column labeling products as "High Discount" (if discount offer > 50%) or "Low Discount" (otherwise).

C. Data Retrieval and Lookup

Used VLOOKUP/XLOOKUP to find the brand, price, and rating of the product with Product_id = 11226634.
Used INDEX and MATCH functions to find the DiscountPrice for Product_id = 6744434.
Utilized nested XLOOKUP to dynamically retrieve any column's detail for a given product ID.

🧰 Tools Used

Microsoft Excel (Formulas, Functions, Data Cleaning)
Functions: VLOOKUP, XLOOKUP, INDEX, MATCH, IF, AVERAGEIFS, COUNTIFS
