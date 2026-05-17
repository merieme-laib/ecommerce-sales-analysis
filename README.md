E-Commerce Sales Analysis

Customer Analytics and RFM Segmentation

Overview

This project analyzes transactional data from a UK-based online retail company to extract business insights and support data-driven decision-making.

The analysis focuses on:

Revenue distribution across markets

Product performance

Customer behavior analysis

RFM-based customer segmentation

Strategic business recommendations

The goal is to demonstrate structured data cleaning, exploratory data analysis, and business-oriented interpretation.

Dataset

Online Retail Dataset (2010–2011)

The dataset contains over 500,000 transactions, including:

Invoice number

Product code and description

Quantity

Invoice date

Unit price

Customer ID

Country

After preprocessing:

397,924 valid transactions

4,339 unique customers

37 countries

Data Cleaning

The following preprocessing steps were applied:

Removed transactions with missing CustomerID (~25% of the dataset)

Removed negative quantities (returns/refunds)

Converted InvoiceDate to datetime format

Created a new feature: TotalPrice = Quantity × UnitPrice

These steps ensured reliable revenue and customer-level analysis.

Revenue Analysis

Total revenue: approximately 8.9 million

More than 80% of total revenue originates from the United Kingdom

International revenue is concentrated in Western Europe (Netherlands, Ireland, Germany, France)

This indicates strong domestic dependency and limited geographic diversification.

Customer Analysis

4,339 unique customers

Average order value: approximately 480

Revenue distribution is highly skewed

The top customer represents approximately 3% of total revenue

The spending pattern suggests a business-to-business or wholesale-oriented model.

RFM Segmentation

Customers were segmented using:

Recency (days since last purchase)

Frequency (number of unique invoices)

Monetary (total spending)

Quartile-based RFM scoring enabled identification of:

High-value customers

Frequent mid-level customers

Inactive or at-risk customers

This segmentation supports targeted retention and customer relationship strategies.

Strategic Recommendations

Based on the analysis:

Reduce dependency on the UK market by strengthening expansion in high-performing European markets.

Implement key account management strategies for high-value customers.

Launch re-engagement campaigns targeting inactive customers.

Optimize inventory and marketing strategies according to seasonal revenue peaks.

Explore predictive modeling approaches such as customer lifetime value estimation.

Tech Stack

Python

Pandas

NumPy

Matplotlib

Jupyter Notebook

Project Structure
ecommerce-sales-analysis/
│
├── data/
│   └── OnlineRetail.csv
├── notebooks/
│   └── analysis.ipynb
├── requirements.txt
└── README.md
Author

Merieme Laib
Master’s Student in Computer Science
Data-Oriented Projects
