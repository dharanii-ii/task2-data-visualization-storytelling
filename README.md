# Superstore Sales Dashboard - Power BI

## Project Overview
This project analyzes the Sample Superstore sales dataset to identify sales performance, profitability trends, product performance, regional contribution, and margin improvement opportunities. The dashboard is designed as a Data Analyst Internship portfolio project using Power BI.

## Dataset
- Source: Sample - Superstore.csv
- Rows: 9,994
- Period: January 2014 to December 2017
- Geography: United States
- Main fields: Order Date, Ship Date, Segment, Region, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit

## Key KPIs
- Total Sales: $2.30M
- Total Profit: $286.40K
- Total Quantity Sold: 37,873
- Overall Profit Margin: 12.47%
- Total Orders: 5,009

## Top Business Insights
1. Technology is the strongest category, generating $836.15K in sales and $145.45K in profit with a 17.40% profit margin.
2. Furniture contributes $742.00K in sales but only $18.45K in profit, resulting in a weak 2.49% margin.
3. West is the top-performing region with $725.46K in sales and $108.42K in profit.
4. Discounting above 20% creates negative margins, while non-discounted orders generate a 29.51% margin.
5. Sales peaked in November 2017 at $118.45K, indicating strong year-end demand.

## Sales by Category
| Category | Sales | Sales Share |
|---|---:|---:|
| Technology | $836.15K | 36.40% |
| Furniture | $742.00K | 32.30% |
| Office Supplies | $719.05K | 31.30% |

Technology leads total sales, followed closely by Furniture and Office Supplies.

## Profit by Category
| Category | Profit | Profit Margin |
|---|---:|---:|
| Technology | $145.45K | 17.40% |
| Office Supplies | $122.49K | 17.04% |
| Furniture | $18.45K | 2.49% |

Furniture is the main profitability concern because high sales are not converting into profit.

## Sales by Region
| Region | Sales | Profit | Profit Margin |
|---|---:|---:|---:|
| West | $725.46K | $108.42K | 14.94% |
| East | $678.78K | $91.52K | 13.48% |
| Central | $501.24K | $39.71K | 7.92% |
| South | $391.72K | $46.75K | 11.93% |

West and East are the strongest regions. Central needs margin improvement.

## Monthly Sales Trend
Sales show a clear upward trend from 2014 to 2017. Annual sales increased from $484.25K in 2014 to $733.22K in 2017. November 2017 was the highest sales month at $118.45K.

## Top 10 Products by Sales
| Product | Sales | Profit |
|---|---:|---:|
| Canon imageCLASS 2200 Advanced Copier | $61.60K | $25.20K |
| Fellowes PB500 Electric Punch Plastic Comb Binding Machine | $27.45K | $7.75K |
| Cisco TelePresence System EX90 Videoconferencing Unit | $22.64K | -$1.81K |
| HON 5400 Series Task Chairs for Big and Tall | $21.87K | $0.00 |
| GBC DocuBind TL300 Electric Binding System | $19.82K | $2.23K |
| GBC Ibimaster 500 Manual ProClick Binding System | $19.02K | $0.76K |
| Hewlett Packard LaserJet 3310 Copier | $18.84K | $6.98K |
| HP Designjet T520 Inkjet Large Format Printer | $18.37K | $4.09K |
| GBC DocuBind P400 Electric Binding System | $17.97K | -$1.88K |
| High Speed Automatic Electric Letter Opener | $17.03K | -$0.26K |

## Profit Margin Analysis
Overall profit margin is 12.47%. Technology and Office Supplies perform well with margins above 17%, while Furniture has only 2.49%. High discounts are the main driver of losses: orders with discounts above 20% show negative margins.

## Business Recommendations
1. Review Furniture pricing and discount strategy, especially Tables and Bookcases.
2. Limit discounts above 20% unless tied to inventory clearance or strategic customer acquisition.
3. Invest more in Technology products, especially Copiers and Accessories, because they deliver strong margins.
4. Replicate West region practices in Central and South to improve profitability.
5. Monitor loss-making products and remove or reprice items with repeated negative margins.

## Power BI Dashboard Layout
1. Header: Dashboard title, date range slicer, region slicer, category slicer.
2. KPI cards: Total Sales, Total Profit, Profit Margin, Quantity Sold, Total Orders.
3. Sales Performance: Monthly sales trend line chart.
4. Category Analysis: Clustered bar chart for Sales and Profit by Category.
5. Regional Analysis: Map or bar chart showing Sales and Profit by Region.
6. Product Analysis: Top 10 Products by Sales table with conditional formatting for profit.
7. Profitability Analysis: Profit Margin by Category/Sub-Category and Discount Band analysis.
8. Insights Panel: Short business recommendations and key observations.

## Suggested DAX Measures
```DAX
Total Sales = SUM('Superstore'[Sales])
Total Profit = SUM('Superstore'[Profit])
Total Quantity = SUM('Superstore'[Quantity])
Profit Margin = DIVIDE([Total Profit], [Total Sales])
Total Orders = DISTINCTCOUNT('Superstore'[Order ID])
Average Discount = AVERAGE('Superstore'[Discount])
```

## Tools Used
- Power BI
- Power Query
- DAX
- CSV data preparation
- Business intelligence dashboard design

## Conclusion
The Superstore dataset shows strong revenue growth and healthy performance in Technology and Office Supplies. However, profitability is reduced by Furniture losses and aggressive discounting. The dashboard helps stakeholders identify where sales growth is profitable and where pricing or discount controls are needed.
