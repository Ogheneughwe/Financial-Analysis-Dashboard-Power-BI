<div align="center">

<img src="assets/amdor_logo.png" alt="AMDOR Analytics" width="230">

# Financial Analysis Dashboard

### Turning three years of weekly store sales into one view of growth, margin and product performance

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0A66C2?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-Transform-217346?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel%20%2F%20CSV-Sources-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)

**AMDOR Analytics Power BI project &nbsp;·&nbsp; Retail finance &nbsp;·&nbsp; 2017 to 2019**

[**Question**](#the-question) &nbsp;•&nbsp; [**Key results**](#key-results) &nbsp;•&nbsp; [**Dashboard**](#the-dashboard) &nbsp;•&nbsp; [**Data**](#data-and-method) &nbsp;•&nbsp; [**Recommendations**](#recommendations) &nbsp;•&nbsp; [**Files**](#files)

</div>

## The question

A retailer reported its financial results through manual, scattered spreadsheets. Leaders could not easily compare years, states, store types or departments, or see which products were pulling results up or down.

**How are sales, margin and cost moving year on year, where do they come from, and which products and departments deserve attention?**

## Key results

| Measure | 2019 value | Against previous year |
|---|---|---|
| Actual sales | **$1.39bn** | +4.17% (previous year $1.33bn) |
| Actual target | $1.26bn | +1.48% (previous year $1.24bn) |
| Gross margin | **$765.42M** | +6.11% (previous year $721.34M) |
| Cost of sales | $621.77M | +1.88% (previous year $610.28M) |
| Sales against target | $1.39bn against $1.26bn | Target beaten |
| Top state by sales | **Texas**, $0.22bn | Followed by West Virginia ($0.20bn) and Connecticut ($0.18bn) |
| Largest department | **Clothing**, $1.35bn | Then Garage $0.78bn, Other $0.75bn, Kitchen $0.68bn, Electronics $0.48bn |

Gross margin grew faster than sales, and cost of sales grew more slowly than sales. That is the pattern of a business improving its margin, not only selling more.

## The dashboard

The report has two pages. Slicers for **Year**, **Store type** (Core, Digital, Local) and **Department** filter every visual.

**Page 1: Overview.** Headline measures with year-on-year change, top seven states by sales on a map and bar chart, a sales timeline against the previous year, and a weekly breakdown table.

<div align="center">
<img src="assets/dash-1.png" alt="Financial Analysis dashboard, overview page" width="900">
</div>

**Page 2: Store and product.** Best and worst selling products with the previous-year comparison, a waterfall of year-on-year growth by department, and a treemap of sales by department.

<div align="center">
<img src="assets/dash-2.png" alt="Financial Analysis dashboard, store and product page" width="900">
</div>

### What the pages show

- **Best sellers by sales:** Bicycle Storage (Garage), Accessories (Clothing), Girls (Clothing), Sports (Clothing), Laptops (Electronics), Boys (Clothing) and Assorted Food (Other).
- **Lowest sellers by sales:** Misc (Kitchen), Projectors and Mobile Phones (Electronics), Misc (Other), Misc (Garage), Food Storage and Cutlery (Kitchen). In the view shown, each still sells more than in the previous year, so they are small lines rather than shrinking ones.
- **Growth by department:** Clothing adds the most ($0.46bn), then Garage and Other ($0.27bn each), Kitchen ($0.23bn) and Electronics ($0.16bn).

## Data and method

| Source file | What it holds |
|---|---|
| `Sales retail 2017 - 2019.csv` | Weekly sales and margin by store and product category, 156 weeks from January 2017 |
| `RetailFixedCosts.xlsx` | Weekly wages, rent and target sales for each store (41 store IDs) |
| `Store details.csv` | Store type, size and location |
| `DepartmentList.xlsx` | 51 product categories mapped to 5 departments |

```mermaid
flowchart LR
    A[Weekly sales CSV] --> D[Power Query: unpivot weeks, clean, join]
    B[Fixed costs and targets] --> D
    C[Store details and departments] --> D
    D --> E[Data model]
    E --> F[DAX measures: sales, target, margin, cost, year on year]
    F --> G[Two-page dashboard with slicers]
```

1. **Prepare** the weekly extract in Power Query. Unpivot the week columns, remove header rows and join the store and department tables.
2. **Model** the tables on store, category and date.
3. **Measure** sales, target, cost of sales, gross margin and previous-year comparisons in DAX.
4. **Report** on two pages with slicers so each question can be answered by year, store type or department.

## Recommendations

- **Invest where sales concentrate.** Texas leads by sales. Look at what drives it and whether other top states can copy it.
- **Back the growth departments.** Clothing and Garage contribute most of the growth. Keep stock and marketing behind their best lines.
- **Review the long tail.** Small lines such as Projectors, Mobile Phones and the Misc groups sell little. Decide whether to expand, bundle or retire them.
- **Watch cost of sales.** It grew 1.88% against sales growth of 4.17%. Keep that gap by reviewing cost in the lines with the weakest margin.
- **Extend the report.** Add forecasting and inventory measures, and schedule a refresh so the dashboard stays current without manual work.

## Limits

- The dashboard describes what happened. It does not explain why, and it is not a forecast.
- Figures are in dollars as shown in the report. Rounding in visuals (for example $0.22bn) means small differences from the underlying data.
- The product ranking uses sales value. It does not account for margin by product.
- The best and worst product tables show a subset of rows and can be scrolled in the original `.pbix`.

## Files

| File | Purpose |
|---|---|
| `Financial Analysis Dashboard.pbix` | The Power BI report (open in Power BI Desktop) |
| `Financial Analysis Dashboard.pdf` | Two-page export of the dashboard |
| `Sales retail 2017 - 2019.csv`, `RetailFixedCosts.xlsx`, `Store details.csv`, `DepartmentList.xlsx` | Source data |
| `assets/` | Dashboard screenshots and logo used in this README |

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist and Analyst

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
