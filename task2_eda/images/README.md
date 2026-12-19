# Charts: Laptop Market Analysis

Seven charts from the [EDA notebook](../EDA_Ecommerce_Competitor_Analysis.ipynb), made with Python and Matplotlib. All of them cover the 117 laptops in the dataset.

**Price segments:** Budget (under $500), Mid-range ($500–$1,000), Premium (over $1,000)

## 1. Price distribution
![Price distribution](01_price_distribution.png)

Prices form two clusters: 33% of laptops are budget and 56% are premium. Only 12% are mid-range, which leaves a gap in the market.

## 2. Brand price positioning
![Brand price positioning](02_brand_price_positioning.png)

Acer has the lowest median price ($469) and Apple the highest ($1,333). Lenovo and Asus cover the widest range, from budget to premium. Brands with fewer than 3 laptops are not shown.

## 3. Price-segment mix by brand
![Price-segment mix by brand](03_brand_segment_mix.png)

Acer is mostly budget (63%), while Dell is mostly premium (81%). Apple, Toshiba and MSI sell only premium laptops. HP has the largest mid-range share (50%), based on 8 laptops.

## 4. Median price by CPU
![Median price by CPU](04_cpu_price_ladder.png)

Moving from a Core i3 ($469) to a Core i5 ($1,119) more than doubles the median price. The Ryzen 7 figure is based on only 2 laptops.

## 5. RAM and price
![RAM and price](05_ram_vs_price.png)

RAM has a strong positive correlation with price (Spearman ρ = 0.81). The median rises from $438 with 4 GB to $1,175 with 8 GB and $1,381 with 16 GB.

## 6. Correlation matrix
![Correlation matrix](06_correlation_matrix.png)

RAM has the strongest link with price (0.81). Storage is weak (0.26), and ratings (−0.11) and review counts (0.06) show almost no link.

## 7. Price and customer rating
![Price and customer rating](07_price_vs_rating.png)

There is no significant link between price and rating (ρ = −0.11, p = 0.22). Expensive laptops are not rated higher.

## Note
The data comes from a test store built for scraping practice, so ratings and reviews are likely simulated. Correlation does not prove that a feature causes a higher price.
