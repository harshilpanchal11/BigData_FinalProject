# Customer Segmentation & Churn Prediction for an Online Retailer

**Big Data Analytics & MLOps | Purdue University | Spring 2026**

## Overview

End-to-end big data pipeline that segments customers and predicts churn for a UK-based online retailer using Apache Spark on Databricks. Built on the [Online Retail II dataset](https://archive.ics.uci.edu/ml/datasets/Online+Retail+II) (1.07M transactions, 2009–2011).

## Key Results

| Metric | Value |
|---|---|
| Clean dataset | 779,425 rows, 5,878 customers |
| Engineered features | 13 customer-level features (RFM + behavioural + temporal) |
| K-Means segments | 3 (Silhouette = 0.5748) |
| Churn AUC-ROC | 0.7716 |
| Top segment revenue share | 82.8% from 28.9% of customers |

## Segments

- **High-Value Loyal** (1,700 customers) — 82.8% of revenue, avg spend £8,467
- **Growth / Mid-Tier** (2,342 customers) — 11.3% of revenue, highest conversion potential
- **At-Risk / Dormant** (1,836 customers) — 5.9% of revenue, win-back targets

## Tech Stack

Apache Spark · Spark MLlib · MLflow · Databricks (Serverless) · Unity Catalog · Python · Matplotlib · Seaborn

## Repository Contents

| File | Description |
|---|---|
| `BigData_final.ipynb` | Complete Databricks notebook (data ingestion → EDA → modeling → MLflow) |
| `BigData_FinalProject_Report.pdf` | Full business report with visualizations and insights |
| `BigData_Final_Presentation.pptx` | 16-slide presentation |
| `Final_videoPresentation.mp4` | 7–10 minute video walkthrough of the project |

## Data Source

Chen, D. (2019). *Online Retail II Data Set*. UCI Machine Learning Repository.
https://archive.ics.uci.edu/ml/datasets/Online+Retail+II
