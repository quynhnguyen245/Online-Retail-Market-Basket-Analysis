**Author:** Quynh Nguyen  
**Tools:** R, RStudio, R Markdown  
**Method:** Association Rule Mining – Apriori Algorithm

## 1. Problem Statement

Understanding customer purchasing behavior is very important for retail businesses to improve sales, manage inventory and develop effective marketing strategies. However, it is hard to fully explain which products customers tend to purchase together by analyzing individual product sales. 
 
The objective of this project is to apply association rule mining to identify frequently purchased product combinations and develop business recommendations for product bundling, cross-selling, targeted promotions, and inventory planning.

## 2. Data Source and Description

- **Source:** [UCI Machine Learning Repository – Online Retail](https://doi.org/10.24432/C5BW33)
- **Original records:** 541,909
- **Variables:** 8
- **Time period:** December 2010 – December 2011

| Variable | Description |
|---|---|
| InvoiceNo | Transaction identification number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of units purchased |
| InvoiceDate | Transaction date and time |
| UnitPrice | Price per unit |
| CustomerID | Customer identification number |
| Country | Customer's country |

## 3. Data Mining Operations

### Data Cleaning and Preparation

- Removed records with missing product descriptions.
- Removed canceled transactions.
- Excluded nonpositive quantities and unit prices.
- Removed duplicate records.
- Grouped unique product codes by invoice number.
- Converted the cleaned data into transaction baskets.

The final transaction dataset contained 19,960 transactions and 3,922 unique product codes.

### Exploratory Data Analysis

#### Top 10 Most Frequently Purchased Products

![Top 10 Most Frequently Purchased Products](Top%2010)

The most frequently purchased product by product description was the White Hanging Heart T-Light Holder (2,189 transactions), followed by Jumbo Bag Red Retrospot (2,089) and Regency Cakestand 3 Tier (1,988).

These findings indicate strong demand for decorative and gift-related products.

#### Distribution of Basket Sizes

![Distribution of Basket Sizes](Basket%20size)

The average basket contained 26.03 different products, while the median was 15 products. The distribution was right-skewed, which demonstrated that there were unusually large transactions.

#### Monthly Transaction Trends

![Monthly Transaction Trends](Transaction%20trends)

Transaction volume increased as the holiday season approached, which suggested opportunities for seasonal inventory and promotional planning.

#### Transaction Distribution by Country

![Transaction Volume by Country](Transaction%20volume)

The majority of transactions were from the United Kingdom, which means that the purchasing patterns primarily represent the UK market.

### Algorithm Selection

The objective of this analysis was to identify relationships between products frequently purchased together without requiring a predefined target variable. Therefore, the Apriori algorithm was selected.

The algorithm identifies frequent itemsets and generates association rules based on purchasing patterns.

### Model Parameters

| Parameter | Value |
|---|---:|
| Minimum support | 1% |
| Minimum confidence | 50% |
| Minimum rule length | 2 |
| Total association rules | 919 |

### Evaluation Metrics

- **Support:** The proportion of all transactions containing a product combination.
- **Confidence:** The probability of purchasing the consequent product when the antecedent product is purchased.
- **Lift:** The strength of the association compared with independent purchasing behavior.

A lift greater than 1 indicates a positive association between products.

### R Libraries Used

| Library | Purpose |
|---|---|
| readxl | Importing the dataset |
| dplyr | Data cleaning and manipulation |
| ggplot2 | Data visualization |
| lubridate | Date and time processing |
| arules | Association rule mining |
| knitr | Report and table generation |

## 4. Model Outputs and Business Insights

The Apriori algorithm generated 919 association rules, identifying strong relationships between complementary products.

### Selected Association Rules

| Antecedent | Consequent | Support | Confidence | Lift |
|---|---|---:|---:|---:|
| Dolly Girl Cutlery | Spaceboy Cutlery | 1.14% | 76.25% | 41.36 |
| Mint Herb Marker | Thyme Herb Marker | 1.03% | 85.83% | 72.29 |
| Products 22917 and 22918 | Product 22916 | 1.02% | 94.42% | 79.52 |

The strongest association rule ranked by lift achieved a confidence of 94.42% and a lift of 79.52, representing 203 transactions.

### Association Rules Visualization

![Association Rules Analysis](Association%20analysis)

Most association rules have support values between 1% and 2%, while confidence ranges from 50% to approximately 98%.

Although several rules demonstrate strong product associations, their relatively low support indicates that they apply to a small proportion of overall transactions.

### Business Recommendations

The association analysis identified meaningful relationships between products that could support improved retail strategies. The opportunities for product bundling and cross-selling are highly suggested based on strong associations among herb markers and children's cutlery products. The retail businesses should introduce some complementary product recommendations, from there, develop targeted promotions, and coordinate inventory planning for frequently purchased combinations. Based on the analysis, there were many rules that had relatively low support. This suggests that retailers should focus on targeting relevant customer segments first rather than the entire customer base. They should also monitor sales performance and customer responses closely to evaluate the effectiveness of these recommendations. Overall, association analysis provides valuable insights into purchasing behavior and supports more informed marketing and inventory decisions.

## 5. Limitations and Challenges

Many association rules have relatively low support, and transactions are heavily concentrated in the United Kingdom. Besides that, historical purchasing patterns from 2010-2011 may not reflect current customer behavior. Association rules could help identify the relationships; however, they couldn't establish causation. Moreover, the information about customer IDs was not also provided, so it limited the customer-level personalization. Therefore, further validation is necessary before implementing these recommendations in business. 

## 6. Conclusion

The project successfully achieved its exploratory objective by identifying meaningful relationships between products frequently purchased together. The Apriori algorithm also generated 919 association rules, which demonstrated potential opportunities for cross-selling, product bundling, and inventory planning.
However, to determine whether implementing these recommendations would improve sales and profitability in real scenarios, it is necessary to have further validation and business performance monitoring. 

## Project Files

- [R Markdown Source Code](Association.Rmd)
- [Complete Project Report](Association.pdf)
- [Online Retail Dataset](Online%20Retail.xlsx)

## References

- Chen, D. (2015). Online Retail. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33
- DataCamp. Market Basket Analysis Using R. https://www.datacamp.com/tutorial/market-basket-analysis-r
