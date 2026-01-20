# Company Financials EDA

This project analyses the data from a fictitious company, using a synthetic dataset downloaded from Kaggle.
The goal is to treat the dataset as a real-world scenario and extract actionable insights. Different themes are explored, such as countries' cost efficiency and how discounts affect profitability.

## Dataset
**Source**: Kaggle - *Company Financials*
The dataset includes variables such as:
- **Segment**
- **Country**
- **Product**
- **Discount Band**
- **Manufacturing and Sales Price**
- **Gross Sales**
- **Discounts** (USD)
- **Sales**
- **COGS**
- **Profit**
- **Date**
  
*Link:* https://www.kaggle.com/datasets/atharvaarya25/financials

## Objectives
1. Segment profitability and low-margin segments.
2. Individual products profitability and profit contribution across products.
3. Impact of discounts on profitability and margin erosion.
4. Cost inefficiencies across countries.
5. Profitability over time.

## Dataset Cleaning and Structure
During the data cleaning process, column names containing spaces were standardized. Additionally, currency columns included symbols and parentheses to denote negative values, which were removed and converted to numeric format. Finally, profit margin was calculated for the entire dataset.

## Analysis

##### 1. **Segments Profitability and Low Margins**

Profit margins differ substantially across segments, with the *Enterprise* segment showing consistently negative returns.

##### 2. **Individual Products Profitability**

All products show profitability; however, their contribution to total profit is uneven, with a single product accounting for a disproportionately large share of overall profits.

##### 3. **Discounts and Margin Erosion**

Larger discounts lead to higher unit sales, but the increase in volume does not compensate for the margin loss, resulting in lower total profit.

##### 4. **Cost Inefficiencies across Countries**

Most countries show similar revenue levels but different profit levels, these differences in profits can be explained by cost inefficiencies.

##### 5. **Profit Over Time**

Overall profit remained relatively stable through time with no clear trend.

## Visualizations Included
The notebook contains visual analysis such as:

- Monthly profits distribution.
- Strip plots per discount bands.
- Cost ratios per country.
- Scatter plots for key variables.

## Conclusions
This exploratory analysis shows that profitability is not driven solely by revenue volume. While sales remain relatively balanced across countries, differences in cost structures lead to noticeable variations in profit outcomes. Segment-level analysis highlights that certain business segments consistently underperform, while product-level analysis reveals that overall profitability is heavily dependent on a single product.

Discount strategies increase sales volume but negatively impact margins, ultimately reducing total profit. Over time, overall profitability remains stable, suggesting that structural factors such as costs, pricing, and product mix play a more significant role than short-term fluctuations in sales.







 