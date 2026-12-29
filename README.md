# Riby-sales-analysis
Excel sales analysis for the Riby Data
# Riby Sales Analysis: Where Should Riby Invest?

**Big idea:** Every Riby region earns the same 29.5% margin, so the real fight isn't efficiency, it's volume: back Sub-Saharan Africa and Europe, or keep funding revenue that hasn't grown in 7 years.

[Riby sales dashboard]
<img width="849" height="758" alt="Screenshot 2026-12-22 214827" src="https://github.com/user-attachments/assets/fe627d37-7c9b-400c-a36c-ed24c70544d5" />

## Project files

- [Excel workbook with pivot tables and dashboard (Google Drive)](https://docs.google.com/spreadsheets/d/1qCr_MFTomzqmBYT0rCkvnAL4YybQr_aS/edit?usp=sharing&ouid=117451302952684760268&rtpof=true&sd=true)
- [Presentation (PDF)](presentation/Riby_Investment_Priorities.pdf)

## The business question

Riby works with a large e-commerce company in the United States. Portfolio managers and regional managers disagreed on which regions should get investment priority. This project uses 500,000 past orders to give leadership a data-backed answer.

## Data

- 500,000 order records across 7 regions, from 2010 to July 28, 2017
- Columns: Country, Item Type, Sales Channel, Order Priority, Order Date, Order ID, Ship Date, Units Sold, Unit Price, Unit Cost, Total Revenue, Total Cost, Total Profit
- The dataset was provided for the Riby Data Hackathon, so it is **not included** in this repository

## Tools

Microsoft Excel: Tables, helper columns, PivotTables, calculated fields, slicers, and PivotCharts. The presentation was built in PowerPoint.

## Key findings

| Metric | Result |
|---|---|
| Total revenue | $665.0B |
| Total cost | $468.8B |
| Total profit | $196.2B |
| Profit margin | 29.5% |
| Orders | 500,000 |
| Average order value | $1.33M |

1. **Sub-Saharan Africa and Europe earn about 52% of profit** and place about 52% of orders.
2. **Margin is about 29.5% in every region.** No region is more efficient, so volume is what separates them.
3. **North America is the smallest region**, with about 2% of orders and 2% of profit.
4. **Cosmetics, Household and Office Supplies drive about 49% of profit.** Fruits and Beverages add under 2%.
5. **Revenue is flat.** It sits near $88B a year from 2010 to 2016. A like-for-like January to June comparison puts 2017 on the same pace (about $43B).
6. **Order priority and sales channel (online vs offline) are nearly equal everywhere**, so they do not change the decision.

## Recommendation

- **Prioritize:** Sub-Saharan Africa and Europe
- **Maintain:** Asia, Middle East and North Africa, Central America and the Caribbean
- **Review:** North America, Australia and Oceania (lowest volume)
- **In every region:** push Cosmetics, Household and Office Supplies, and review Fruits and Beverages

## Notes and limits

- Data for 2017 ends on July 28, so full-year comparisons stop at 2016.
- Margins are fixed by product, because each item type has the same unit price and unit cost, so product mix drives profit more than region does.

## Repository contents

```
riby-sales-analysis/
├── README.md
├── images/
│   └── riby-dashboard.png
├── presentation/
│   └── Riby_Investment_Priorities.pdf
└── excel/
    └── Riby_Dashboard.xlsx   
```

## About

Built by **Saad Khadijat Oluwatoyin** as part of the 3MTT x DeepTech Ready mentorship (mentor from WESOnline), Advanced Data Analysis and Visualization.

LinkedIn: [https://www.linkedin.com/posts/saad-khadijat-a39a6b271]
