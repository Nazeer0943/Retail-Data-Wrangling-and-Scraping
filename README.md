# 📊 Retail Data Wrangling & Market Scraping Case Study

## **Project Overview**
This portfolio project demonstrates end-to-end data processing capabilities, focusing on transforming messy, real-world data into actionable business intelligence. The notebook is divided into two distinct phases, simulating real-world client requests:

*   **Phase 1: Internal Data Quality Audit (Tabular Data)**
    *   **The Problem:** A raw customer order database contained missing financial values, duplicated transactions, and inconsistent regional formatting.
    *   **The Solution:** Engineered a Python-based automated cleaning pipeline using `Pandas` to impute missing revenue, eliminate duplicates, and standardize categories.
    *   **The Outcome:** A 100% validated dataset, visualized using `Seaborn` to reveal that the Clothing category and the US Market drive the highest revenue.

*   **Phase 2: External Market Data Extraction (Web Scraping)**
    *   **The Problem:** A business needed to analyze competitor book pricing and customer satisfaction without manually copying data from their website.
    *   **The Solution:** Deployed `BeautifulSoup` and `Requests` to systematically scrape the web, extract raw HTML text, and organize it into a structured database. 
    *   **The Outcome:** Applied Feature Engineering to categorize books by affordability, revealing a crucial business insight: *Affordable books hold a higher average customer rating than expensive ones.*

## **Tools & Technologies Deployed**
*   **Data Extraction & Wrangling:** Python, Pandas, BeautifulSoup, Requests, Regex
*   **Data Visualization:** Matplotlib, Seaborn
*   **Methodology:** Safety-by-Design, Exploratory Data Analysis (EDA), Feature Engineering
