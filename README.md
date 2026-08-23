# Tesla vs Lithium Dataset Analysis

## Project Overview

This project uses data visualization and statistical analysis to explore the relationship between Tesla's business performance, lithium market conditions, and share price movements.

The analysis examines Tesla car sales, Tesla car prices, lithium mining supply, lithium prices, and two share price indicators to identify trends, relationships, and potential business implications. The project also extends the analysis into strategic frameworks using the BCG Matrix and Ansoff Matrix.

## Objectives

- Analyze the relationship between Tesla car prices and sales.
- Examine how lithium mining supply relates to lithium prices.
- Explore the relationship between lithium prices and Tesla share price.
- Compare Tesla sales with two different share price indicators.
- Identify trends and potential relationships between Tesla's operations and lithium market conditions.
- Use BCG and Ansoff frameworks to translate the analysis into strategic business insights.

## Dataset

The dataset contains daily observations covering June 1, 2019 to December 31, 2019.

The main fields used in the analysis are:

| Field | Description |
|---|---|
| Date | Daily observation date |
| Tesla Sales per day [100] | Tesla sales per day, represented using the dataset's scale |
| Lithium Mining Supply Pounds/Day [50 lbs] | Daily lithium mining supply, represented using the dataset's scale |
| Tesla Car Price (500 k $) | Tesla car price, represented using the dataset's scale |
| Lithium Price/Pound | Lithium price per pound |
| Share Price A | Share price indicator A |
| Share Price B | Share price indicator B |

## Analysis Performed

### 1. Tesla Share Price vs Lithium Price

The analysis compares lithium price movements with Share Price A to explore whether changes in lithium market conditions coincide with movements in Tesla's share price.

### 2. Lithium Price vs Tesla Car Price and Sales

Tesla car prices, sales, and lithium prices are compared across the analysis period to examine how pricing and sales patterns vary alongside lithium market conditions.

### 3. Lithium Supply vs Lithium Price

Lithium mining supply is compared with lithium price to examine the relationship between supply levels and price movements.

The analysis identifies periods where changes in mining supply coincide with changes in lithium prices.

### 4. Tesla Car Sales vs Lithium Mining Supply

Tesla sales are compared with lithium mining supply to explore whether changes in lithium availability correspond with variations in Tesla sales.

### 5. Tesla Car Price vs Tesla Sales

The project examines the relationship between Tesla vehicle pricing and sales volume. The analysis identifies an inverse relationship in the observed dataset, with higher car prices generally associated with lower sales volume.

### 6. Share Price A vs Tesla Sales

An OLS regression is used to examine the relationship between Share Price A and Tesla sales.

The dashboard reports:

- R² = 0.526
- p < 0.0001
- Positive relationship between Share Price A and Tesla sales

### 7. Share Price B vs Tesla Sales

A second OLS regression compares Share Price B with Tesla sales.

The dashboard reports:

- R² = 0.011
- p = 0.155
- Very weak relationship between Share Price B and Tesla sales

Comparing the two models provides an additional perspective on how the two share price indicators relate to Tesla sales.

## Strategic Analysis

The project also applies two business strategy frameworks to the findings.

### BCG Matrix

The BCG analysis considers Tesla's product and business segments based on market growth potential and relative market position. The analysis places Tesla EVs and sustainable energy in higher-growth areas while identifying lower-growth or operationally constrained areas for management attention.

### Ansoff Matrix

The Ansoff analysis maps potential Tesla growth strategies across:

- Market Penetration
- Product Development
- Market Development
- Diversification

Examples considered include increasing sales in existing markets, developing new products such as Cybertruck and Tesla Semi, expanding into markets such as India, South America, and the Middle East, and pursuing opportunities in energy storage, AI/robotics, and related services.

## Key Insights

The analysis highlights several relationships observed in the dataset:

- Tesla car sales show an inverse relationship with Tesla car prices.
- Lithium supply and lithium prices show noticeable changes across the observation period.
- Lithium price movements coincide with fluctuations in Tesla's share price, although the analysis should be interpreted as an observed relationship rather than proof of causation.
- Share Price A shows a substantially stronger relationship with Tesla sales than Share Price B in the regression analysis.
- The strategic analysis suggests opportunities around EVs, sustainable energy, product innovation, and geographic expansion.

## Dashboard

The analysis was developed as an interactive Tableau visualization project. The dashboards use time-series charts, comparative visualizations, scatter plots, trend lines, and regression analysis to communicate relationships within the dataset.

Screenshots of the major analyses can be included in the repository to provide a quick overview without requiring Tableau to be installed.

## Tools and Technologies

- Tableau
- Microsoft Excel
- Data Visualization
- Exploratory Data Analysis
- Statistical Analysis
- OLS Regression
- BCG Matrix
- Ansoff Matrix

## Repository Structure

```text
Tesla-Lithium-Dataset-Analysis/
│
├── README.md
│
├── data/
│   └── Tesla-Lithium Dataset.xlsx
│
├── dashboard/
│   └── Tesla-Lithium-Analysis.twbx
│
└── screenshots/
    ├── dashboard-overview.png
    ├── lithium-supply-vs-price.png
    ├── tesla-price-vs-sales.png
    ├── share-price-a-vs-sales.png
    └── share-price-b-vs-sales.png
```

## Key Skills Demonstrated

- Exploratory Data Analysis
- Tableau Dashboard Development
- Data Visualization
- Trend and Comparative Analysis
- Statistical Analysis
- OLS Regression
- Business Insight Generation
- Strategic Business Analysis

## Conclusion

This project demonstrates how data visualization and statistical analysis can be used to examine relationships between Tesla's sales, pricing, lithium market conditions, and share price indicators.

The analysis combines quantitative findings with business strategy frameworks to move beyond visualization and provide a broader interpretation of the factors influencing Tesla's performance and potential growth strategies.

## Author

**Rohan Andrew**

M.Tech - Data Science & Artificial Intelligence  
PES University
