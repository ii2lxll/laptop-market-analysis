# Laptop Market Analysis

An end-to-end project that scrapes an online electronics store and analyses how laptop brands compete on price, specs and ratings.

**Dataset:** 147 products from 15 brands (117 laptops, 21 tablets, 9 phones). The price analysis focuses on laptops.

| Stage | Folder | Tools |
|---|---|---|
| 1. Web scraping | [task1_web_scraping](task1_web_scraping/) | Requests, BeautifulSoup, Regex |
| 2. Exploratory data analysis | [task2_eda](task2_eda/) | Pandas, SciPy, Matplotlib |
| 3. Dashboard | [task3_dashboard](task3_dashboard/) | Tableau |



## Key findings
- Only 12% of laptops cost $500–$1,000, leaving a mid-range gap
- RAM is strongly correlated with price (Spearman ρ = 0.81)
- Price and rating show no significant link (p = 0.22)

![Brand price positioning](task2_eda/images/02_brand_price_positioning.png)

## Limitation
The source is a test store built for scraping practice, so ratings and reviews are likely simulated.

## How to run
```bash
pip install -r requirements.txt
python task1_web_scraping/scraper.py
jupyter notebook task2_eda/EDA_Ecommerce_Competitor_Analysis.ipynb
```
