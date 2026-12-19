# CodeAlpha – Task 2: Exploratory Data Analysis 🔍
### E-commerce Market & Competitor Analysis

**Data Analytics Internship @ CodeAlpha** ·

An exploratory analysis of **147 products from 15 competing brands** in an online electronics store, using the dataset I scraped in [Task 1](../task1_web_scraping/). Each brand is treated as a competitor to answer: *how is the market structured, how does each rival position itself, and what really drives price and customer satisfaction?*

📓 **[Open the full notebook →](EDA_Ecommerce_Competitor_Analysis.ipynb)**

## Questions asked before the analysis
1. Which categories and brands dominate the catalogue?
2. Is each competitor budget, mid-range or premium?
3. Which specs explain price differences?
4. Do more expensive products earn better ratings?
5. Do some brands or price levels attract more reviews?
6. What data issues must be fixed or kept in mind?

## Key findings

### 1. The laptop market is split in two, leaving a mid-range gap
Only **12%** of laptops are priced between $500 and $1,000. Prices cluster at the budget end (33%) and the premium end (56%).

![Price distribution](images/01_price_distribution.png)

### 2. Competitors fall into clear strategic groups
**Acer** is the volume budget player (63% of its laptops under $500). **Dell, Lenovo and Asus** are premium-led, **MSI, Toshiba and Apple** sell only premium, and **HP** is the only brand focused on the mid-range.

![Brand price positioning](images/02_brand_price_positioning.png)
![Segment mix by brand](images/03_brand_segment_mix.png)

### 3. RAM and CPU tier drive price
RAM correlates strongly with price (Spearman ρ = 0.81). Moving from a Core i3 to a Core i5 more than doubles the median price ($469 → $1,119).

![CPU price ladder](images/04_cpu_price_ladder.png)

### 4. A higher price does not buy satisfaction
There is no significant link between price and rating (ρ = −0.11, p = 0.22). 1-star laptops are actually the group most likely to be premium (62%).

![Price vs rating](images/07_price_vs_rating.png)

## Hypothesis tests (α = 0.05)
Prices are not normally distributed (Shapiro-Wilk p < 0.001), so non-parametric tests are used.

| Hypothesis | Test | p-value | Result |
|---|---|---|---|
| Median price differs between Acer, Lenovo, Dell and Asus | Kruskal-Wallis | 0.0006 | ✅ Supported |
| Price is correlated with rating | Spearman | 0.224 | ❌ Not supported |
| Price is correlated with RAM | Spearman | < 0.001 | ✅ Supported |
| SSD laptops cost more than laptops with unspecified storage | Mann-Whitney U | 0.025 | ✅ Supported |
| Budget and premium laptops have different ratings | Mann-Whitney U | 0.152 | ❌ Not supported |

## Data quality issues found
- Specs are missing for most tablets and phones, so price-driver analysis focuses on laptops.
- Storage type is missing for 38% of laptops; labelled `Unspecified` rather than guessed.
- **The same laptop is listed twice at two different prices** ($391.48 vs $408.98): a pricing inconsistency.
- No product has a 5-star rating, which suggests synthetic review data.
- 6 laptops are priced unusually for their CPU tier (flagged in the notebook).

## Recommendations
1. **Target the under-served mid-range** with a value-for-money line.
2. **Price new products by spec tier:** a Core i5 with 8GB RAM defines the premium entry point.
3. **Budget brands can compete on value** without a ratings penalty; premium brands need to justify their price with quality.

## Limitations
The source store is built for scraping practice, so ratings and reviews are likely simulated; the methods transfer directly to real marketplace data. The sample is small (147 listings), and market share is measured by listings because sales data isn't available.

## Tech stack
Python · Pandas · NumPy · Matplotlib · SciPy · Jupyter

## How to run
```bash
pip install -r requirements.txt
jupyter notebook EDA_Ecommerce_Competitor_Analysis.ipynb
```