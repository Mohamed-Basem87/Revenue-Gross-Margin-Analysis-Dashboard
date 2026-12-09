# Revenue & Gross Margin Analysis Dashboard

A Power BI dashboard that analyzes $9.68M in operational revenue, $4.02M in gross margin and profitability across 5 suppliers and 3 sales teams.

## Overview

The dashboard is built from the product and revenue workbooks in `data/`. It reports revenue and gross margin by month, supplier, product group, category and sales team. The figures below are computed from the committed workbooks.

## Data source

The product and revenue workbooks in `data/` come from a third-party sales dataset used for this project.

## Project structure

```
revenue-gross-margin-analysis-dashboard/
│
├── PowerBI/
│   └── Revenue_And_Margin_Analysis.pbix
│
├── data/
│   ├── Product.xlsx                       # Products, groups, categories, unit costs, suppliers
│   └── Revenue.xlsx                       # Transactional sales report, 2019
│
├── docs/
│   └── Revenue_Margin_Dashboard_Brief_Description.md
│
├── screenshots/
│   ├── Screenshot 2026-03-05 123348.png   # Revenue and gross margin dashboard
│   └── Screenshot 2026-03-05 123458.png   # Data model view
│
├── .gitignore
├── LICENSE
└── README.md
```

## Data

| File | Contents |
| --- | --- |
| `Product.xlsx` | 667 products in 23 groups across the Food and Drinks categories, with unit cost and supplier |
| `Revenue.xlsx` | 146,151 sales lines and 30,847 orders for 2019, with order date, due date, product, salesperson, supervisor, team, quantity, unit price and sales amount |

## Dashboard preview

### Revenue and gross margin analysis

![Revenue and Gross Margin Dashboard](screenshots/Screenshot%202026-03-05%20123348.png)

### Data model view

![Data model view](screenshots/Screenshot%202026-03-05%20123458.png)

## Key findings

- **$9.68M** total revenue, **$4.02M** gross margin and a **41.5%** blended margin.
- **Two Brothers Mill** was the largest supplier at **$5.12M** revenue, but its **37.2%** margin was the lowest of the five suppliers.
- **Kappa Drinks** was the most profitable supplier relative to size, with **$878K** revenue, **$495K** gross margin and a **56.4%** margin.
- Measured by due date, **November** was the best month with **$1.19M** revenue and **$496K** gross margin, while **January** had the best margin percentage at **42.3%**. By order date, the revenue peak is October at **$1.17M**.
- **Retail** generated the most revenue in Food at **$3.87M**, ahead of Wholesales and Online.

## Tools

- Power BI Desktop
- Git and GitHub
- Markdown

## Getting started

1. Clone this repository.
2. Open `PowerBI/Revenue_And_Margin_Analysis.pbix` in Power BI Desktop.
3. If refresh prompts for source paths, point them to `data/Product.xlsx` and `data/Revenue.xlsx`.
4. Use the report slicers to explore supplier, category and team profitability.

## License

MIT License. See `LICENSE` for details.

## Author

Mohamed Basem
