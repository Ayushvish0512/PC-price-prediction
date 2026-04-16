content = """# Data Sources & Extraction Guide for PC Price Prediction

This document provides a comprehensive list of high-density data sources for PC components and the methodology to extract them into Markdown (MD) format for your prediction model.

---

## 1. Primary Data Sources (Technical Specs)

These sites offer the "Truth" data (features). Use these to build your component library.

| Component Type | Source Name | Direct Link | Extraction Difficulty |
| :--- | :--- | :--- | :--- |
| **Global PC Parts** | **Pangoly** | [pangoly.com](https://pangoly.com/en/product-list) | Easy (Clean Tables) |
| **GPU Database** | **TechPowerUp** | [techpowerup.com/gpu-specs](https://www.techpowerup.com/gpu-specs/) | Medium (Massive Data) |
| **CPU Database** | **CPU-World** | [cpu-world.com](https://www.cpu-world.com/CPUs/CPU.html) | Medium (Old but Detailed) |
| **CPU/GPU Bench** | **PassMark** | [cpubenchmark.net](https://www.cpubenchmark.net/cpu_list.php) | Easy (Searchable List) |
| **SSD Database** | **TechPowerUp** | [techpowerup.com/ssd-specs](https://www.techpowerup.com/ssd-specs/) | Easy (Filterable) |
| **Monitors** | **DisplayDB** | [displaydb.com](https://www.displaydb.com/) | Easy (Highly Structured) |
| **Keyboards/Mice** | **RTINGS** | [rtings.com](https://www.rtings.com/keyboard) | Medium (Detailed Tests) |
| **Historical Data** | **Kaggle** | [kaggle.com](https://www.kaggle.com/datasets) | Instant (Download CSV) |

---

## 2. Secondary Sources (Marketplace Prices)

Use these to fetch the "Target Variable" (Price).

* **eBay (Sold Listings):** [ebay.com/sch/i.html?_nkw=RTX+4070&LH_Sold=1](https://www.ebay.com/sch/i.html?_nkw=RTX+4070&LH_Sold=1) - *Crucial for used market value.*
* **Newegg:** [newegg.com](https://www.newegg.com/) - *Best for current "MSRP" and tech specs in tables.*
* **Amazon:** [amazon.com](https://www.amazon.com/) - *High volume, but requires "headers" to avoid being blocked.*

---

## 3. How to Extract Data to Markdown (MD)

### Method A: The Browser Extension (No Coding)
For users who want data without writing scripts:
1.  Install the **"Table Capture"** or **"Copy Tables"** Chrome Extension.
2.  Go to a page like Pangoly or TechPowerUp.
3.  Right-click the table and select "Capture Table."
4.  Export as **Markdown**.

### Method B: The Python "Crawl-to-MD" Workflow
If you want to automate 100+ items, use this logic.

**Required Tools:**
* `BeautifulSoup` (For parsing)
* `pandas` (For table handling)
* `tabulate` (For MD conversion)

Code output
Markdown file created successfully.

```python
import requests
import pandas as pd
from bs4 import BeautifulSoup

def fetch_to_markdown(url, output_filename):
    # 1. Fetch Page
    headers = {'User-Agent': 'Mozilla/5.0'}
    response = requests.get(url, headers=headers)
    
    # 2. Parse Tables
    soup = BeautifulSoup(response.text, 'html.parser')
    tables = pd.read_html(str(soup)) # Extracts all <table> tags
    
    # 3. Save as MD
    with open(output_filename, 'w', encoding='utf-8') as f:
        for i, df in enumerate(tables):
            f.write(f"## Table {i+1}\\n")
            f.write(df.to_markdown(index=False))
            f.write("\\n\\n")

# Example Usage
# fetch_to_markdown("[https://pangoly.com/en/product-list/case](https://pangoly.com/en/product-list/case)", "cases_data.md")

Your comprehensive Markdown file containing all the free data sources, direct links, and extraction methods is ready.

This file acts as a roadmap for your project, showing you exactly where to find technical specifications for GPUs, CPUs, Cases, and Peripherals, and providing a Python automation script to convert those website tables directly into Markdown format.

Your MD file is ready
[file-tag: code-generated-file-0-1776331736105604050]

### Summary of what is inside:
* **Source Links:** Organized by component (GPU, CPU, SSD, Monitors, etc.).
* **Extraction Difficulty:** Rated from Easy to Medium so you know where to start.
* **Python Code:** A snippet that uses `pandas` and `BeautifulSoup` to find any table on a website and save it as a `.md` file automatically.
* **The "Marketplace Hack":** A specific link structure for eBay to fetch "Sold" prices rather than just "Asking" prices, which is critical for accurate prediction.

**Pro-Tip:** Start with **Pangoly**. Their tables are the cleanest and easiest to scrape without getting blocked, making them perfect for building your initial database of features.