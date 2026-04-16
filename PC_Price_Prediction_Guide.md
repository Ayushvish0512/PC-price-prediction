# PC Price Prediction Project: Open Source Data Guide

This document outlines the resources, data collection strategies, and methodologies for building a PC price prediction model using open-source data from major marketplaces like Amazon, eBay, and Newegg.

## 1. Data Sources Overview

To build a robust prediction model, you need a diverse dataset containing hardware specifications and historical pricing.

| Source | Data Type | Benefit |
| :--- | :--- | :--- |
| **Kaggle** | Cleaned CSVs | Best for immediate training. High-quality community datasets for Laptop and Desktop prices. |
| **Amazon** | Live Listings | Massive variety, provides "Current Market Price" and customer ratings. |
| **eBay** | Auction/Used | Essential for predicting "Resale Value" and "Used Market" trends. |
| **Newegg** | Technical Specs | Highly detailed hardware specifications (RAM speed, PSU efficiency, etc.). |
| **UserBenchmark** | Performance | Useful for feature engineering (mapping components to performance scores). |

## 2. Recommended Open Source Datasets

Instead of scraping from scratch, start with these curated open-source datasets:

* **Laptop Price Dataset (Kaggle):** Contains 1,300+ entries with RAM, CPU, GPU, and Weight.
* **eBay Used PC Sales:** Often found on GitHub or Kaggle, tracking sold listings for components like RTX GPUs.
* **Amazon Laptop Specs:** Multi-thousand row datasets covering international markets (US, India, UK).

## 3. Data Collection Strategy (Web Scraping)

If you need real-time data, use the following tools:

### Tools & Libraries
* **Python + BeautifulSoup4:** For static page scraping (Newegg).
* **Selenium / Playwright:** For dynamic content and JavaScript-heavy sites (Amazon/eBay).
* **Scrapy:** For large-scale industrial crawling.

### Key Features to Collect
To make accurate predictions, your dataset must include:
1.  **Processor (CPU):** Brand, Series (i7, Ryzen 5), Clock Speed.
2.  **Memory (RAM):** Capacity (8GB, 16GB), Type (DDR4, DDR5).
3.  **Storage:** Type (SSD vs HDD), Capacity.
4.  **Graphics (GPU):** Dedicated vs Integrated, VRAM capacity.
5.  **Brand:** Premium brands (Apple, Razer) vs Budget brands (Acer, HP).
6.  **Condition:** New, Refurbished, or Used.

## 4. Proposed Machine Learning Workflow

[Image of Machine Learning Workflow for Price Prediction]

1.  **Data Cleaning:** Handle missing values, normalize text (e.g., "Core i7" vs "i7-12700K"), and convert units (GB to MB).
2.  **Exploratory Data Analysis (EDA):** Identify correlations between GPU performance and price.
3.  **Feature Engineering:** Create a "Performance Score" by combining CPU and GPU benchmarks.
4.  **Model Selection:**
    * **Linear Regression:** Good baseline.
    * **Random Forest / XGBoost:** Best for handling non-linear relationships in hardware.
5.  **Evaluation:** Use Root Mean Squared Error (RMSE) to measure prediction accuracy.

## 5. Ethical & Legal Considerations
* **Robots.txt:** Always check `website.com/robots.txt` before scraping.
* **Rate Limiting:** Do not overwhelm servers; use `time.sleep()`.
* **API Usage:** Use the eBay Developers Program or Amazon Product Advertising API instead of scraping whenever possible.

---
*Created for the PC Price Prediction Open Source Initiative.*
