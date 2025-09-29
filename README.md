# Customer Segmentation with K-Means Clustering

## Overview

This project focuses on segmenting credit card customers based on their usage patterns using the K-Means Clustering algorithm. The goal is to identify customer groups with similar behaviors to support targeted marketing strategies.

## Objective

- **Segment customers** based on their credit card usage data, including transactions, cash withdrawals, credit limits, payments, and card activity duration.
- **Apply K-Means Clustering** to classify customers into distinct groups based on their spending patterns.
- **Recommend marketing strategies** tailored to each customer segment to enhance customer engagement and satisfaction.

## Dataset

The dataset contains information about credit card usage, including:
- **Customer ID**: Unique identifier for each customer.
- **Transactions**: Total amount spent using the card.
- **Cash Withdrawals**: Amount withdrawn using the credit card.
- **Credit Limit**: Maximum allowable spending limit on the card.
- **Payments**: Amount paid towards the credit card balance.
- **Card Activity**: The active duration of the card.

## SQL Query for Data Extraction

To extract the data for segmentation, the following SQL query is used:

```sql
df = client.query('''
SELECT *
FROM `ftds-hacktiv8-project.phase1_ftds_030_hck.credit-card-information`
WHERE MOD(CUST_ID, 2) = 0
''').to_dataframe()
