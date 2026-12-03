# NorthStar Distributors | Supply Chain Performance Report (Power BI)

> **"Fill rate says 97.7%. Customers say otherwise."**
> An end-to-end Power BI project that finds why a distributor that ships almost everything still delivers only 3 in 4 order lines on time and in full.

![Customer Service page](images/01_customer_service.png)

---

## 1. Business problem

NorthStar Distributors is a fictional FMCG distributor. It serves 150 retail, wholesale and online customers from 3 warehouses (Delhi, Mumbai, Bengaluru), using 40 products and 8 suppliers.

The COO kept hearing customer complaints about late orders, but the monthly report showed a **97.7% fill rate**. The ask was a single report that answers:

1. **Customer service:** are we delivering what customers order, on time and in full?
2. **Inventory:** what do we hold, what is it worth, and what will run out?
3. **Suppliers:** which suppliers deliver late or short?
4. **Planning:** how good was the 2025 demand plan?

## 2. Data and sources (2 sources, 6 inputs)

| Source | File / table | Rows | What it holds |
|---|---|---|---|
| MySQL | `northstar_erp.sales_order_lines` | 29,605 | Order lines: order, promised and ship dates, qty ordered and shipped, price, status |
| Local folder | `product_master.xlsx` | 40 | Products, category, standard cost, reorder point, preferred supplier |
| Local folder | `customers.xlsx` | 147 | Customers, segment, city, home warehouse |
| Local folder | `stock_movements.csv` | 30,719 | Every stock in/out: receipts, dispatches, adjustments, opening balances |
| Local folder | `PO_Tracker.xlsx` | 1,656 PO lines / 1,799 receipts | Purchase orders and goods receipts (GRN) |
| Local folder | `Demand_Plan_2025.xlsx` | 180 | Monthly plan by category and warehouse (wide format) |

The folder path is a Power Query **parameter** (`RootFolder`), so the report refreshes on any machine.

## 3. Data cleaning (Power Query)

The files were deliberately messy. Here is what was fixed:

- **MySQL sales:** typed dates, removed cancelled lines from service KPIs, and kept `line_status` for the audit.
- **Product master:** skipped title rows, promoted headers, trimmed codes, fixed mixed-case categories.
- **Customers:** 3 customer IDs in sales were missing from the master. They were added as **"Unknown"** members, so no sales disappear in joins.
- **Stock movements:** typed signed quantities, and standardised the movement types (receipt, dispatch, adjustment, opening).
- **PO tracker:** split POs and receipts, and parsed dd/mm dates with the `en-GB` locale. One PO line can have several partial receipts.
- **Demand plan:** unpivoted 12 month columns into rows (category x warehouse x month).

## 4. Data model (star schema)

![Model](images/model.png)

- **Dimensions:** `Dim_Date` (DAX calendar), `Dim_Product`, `Dim_Customers`, `Dim_Warehouse`, `Dim_Supplier`
- **Facts:** `Fact_Sales`, `Fact_Stock Movements`, `Fact_PO Lines`, `Fact_Receipts`, `Fact_Demand Plan`
- All relationships are one-to-many and single direction.
- `Fact_Sales[ship_date]` has an **inactive** relationship to `Dim_Date`, switched on with `USERELATIONSHIP` for revenue by ship date.
- `Fact_Receipts` links only through `Fact_PO Lines`. A direct Date link would create an ambiguous path.
- The demand plan sits at a different grain (category x warehouse x month), so it is compared with `TREATAS` instead of a relationship.

## 5. Key measures

- **Service:** Units Ordered, Fill Rate %, OTIF %, OTIF Gap (drives the shaded area chart), Revenue by ship date (`USERELATIONSHIP` on an inactive relationship)
- **Inventory:** Stock On Hand (semi-additive running total), Stock Value (`SUMX` x standard cost), Days of Inventory (90-day dispatch pace), Products Below Reorder
- **Suppliers:** On-Time %, In-Full %, Avg Lead Time, Open PO Lines
- **Planning:** Planned Qty (`TREATAS` across grains), Plan vs Actual %, Forecast Accuracy % (1 - WAPE)
- **Display:** dynamic card labels, and an **SVG data-bar measure** for colour-coded supplier scores

## 6. Report pages

| Page | Question | Main visuals |
|---|---|---|
| Customer Service | Are we delivering what customers order? | KPI cards, Fill Rate vs OTIF shaded gap, OTIF by segment and by warehouse |
| Inventory | What do we hold, and what will run out? | Stock by warehouse, stock value by category, reorder action list |
| Supplier | Which suppliers deliver late or short? | Supplier scorecard with coloured bars, lead time vs on-time scatter |
| Plan vs Actual | How good was the 2025 demand plan? | Plan vs actual trend, category x month heatmap |
| Product Detail (drill-through) | What is happening with this one product? | Stock vs reorder level, monthly service table |

Design features:
- **Theme:** custom Plum & Gold (`northstar_theme.json`)
- **Navigation:** sidebar page navigator, drill-through with a Back button
- **Number format:** Indian (₹ Cr / L)

## 7. Key insights

| # | Insight | Evidence |
|---|---|---|
| 1 | **The service problem is speed, not stock.** | 92% of the 6,894 failed order lines were shipped in full, just late. Half of those were only **1 day** late. |
| 2 | **Short promise windows drive the misses.** | Wholesale (3-day promise) achieves **82.4%** OTIF. Retail and Online (2-day promise) achieve **74 to 75%**. |
| 3 | **Overseas suppliers are behind most stock risk.** | GreenLeaf (Thailand) and Delta (Vietnam) supply 9 of 40 products but **10 of the 17** below-reorder positions. Their deliveries are late **47%** of the time, against 30% for domestic suppliers. |
| 4 | **The plan is accurate overall, but Beverages is over-planned.** | Overall plan +1.9% vs actual, forecast accuracy 91.6%. Beverages was planned **+3.8%** above actual, with spikes of +11 to +14% in Apr to Jun. |

The full findings and recommendations are in **[NorthStar_Insights_and_Recommendations.pdf](NorthStar_Insights_and_Recommendations.pdf)**.

## 8. Repository contents

```
├── Supply_chain_Project.pbix
├── northstar_theme.json
├── NorthStar_Insights_and_Recommendations.pdf
├── data/
│   ├── northstar_sales_mysql.sql
│   ├── product_master.xlsx
│   ├── customers.xlsx
│   ├── stock_movements.csv
│   ├── PO_Tracker.xlsx
│   └── Demand_Plan_2025.xlsx
└── images/   (page screenshots and model view)
```

## 9. How to run

1. Run `data/northstar_sales_mysql.sql` in MySQL (it creates `northstar_erp`).
2. Open the `.pbix` file and go to **Transform data > Edit parameters**. Set `RootFolder` to your local `data` folder.
3. Update the MySQL server name in the Sales query's source step, then click **Refresh**.

## 10. Skills shown

- **Power Query:** cleaning, unpivoting, parameters, locale-aware types
- **Modelling:** star schema, inactive relationships, different-grain facts
- **DAX:** `CALCULATE` filter context, `USERELATIONSHIP`, semi-additive measures, `TREATAS`, `SUMX` iterators, SVG measures
- **Report design:** UX design, drill-through and business storytelling

---
*The data is fictional and generated for practice. Company, customer and supplier names are invented.*
