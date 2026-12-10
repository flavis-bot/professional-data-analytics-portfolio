# Smart Inventory & Procurement Planner

**V2.0 — Power Query Import Edition**

**Status:** Working Excel prototype; public case study. Workbook distribution and cross-version validation pending.

## Business challenge

Inventory teams need to identify shortages early, distinguish existing purchase orders from additional procurement requirements, and prioritize actions based on timing and material criticality.

## Solution

An Excel-based planning tool with three Power Query CSV imports, a daily inventory projection, configurable planning parameters, an action plan and a management dashboard. No VBA is required in the supplied prototype.

- Item master: lead time, safety stock, minimum order quantity, order multiple, maximum stock and criticality.
- Time-phased projection: opening stock + expected receipts − demand.
- Procurement recommendations: expedite, emergency purchase, new purchase, replenish, follow up and reschedule.
- Data checks and action status tracking.
- Three dashboard charts and printable management views.

## Demonstration results

Synthetic dataset: 24 SKUs, 48 purchase order rows and 72 demand rows. Snapshot: November 25, 2026; planning horizon: 30 days.

| Metric | Saved demonstration result |
| --- | ---: |
| Inventory value | $75,134 |
| Open purchase order value | $79,998 |
| SKUs at risk of stockout | 8 |
| Overdue purchase orders | $6,885 |
| Additional investment | $13,471 |
| Potential deferrals | $8,553 |

Additional investment consists of $275 emergency purchases, $2,520 new purchases and $10,676 safety stock replenishment. Existing purchase order values are not additional spend.

## Validation status

The supplied workbook has been opened and saved in desktop Excel by the author. Structural inspection confirmed three Power Query connections, three charts, 19 worksheets, and no stored Excel error cells. The earlier formula-only V2 development report records 19 passing scenarios; those tests have not been independently repeated for this Import Edition. The author reported a successful controlled CSV change-and-refresh test; the restored demonstration was inspected in the final saved file. Clean-machine portability and native Excel 2021 validation remain pending. See the [validation report](VALIDATION_REPORT.md).

## Usage overview

1. Place Items.csv, PurchaseOrders.csv and Demand.csv in the configured local import folder.
2. Set the CSV culture in Settings to match the source files.
3. Select Data > Refresh All and verify that all three queries succeed.
4. Set the snapshot date and horizon, then review Data Checks.
5. Review the Dashboard, Stock Control and Action Plan.
6. Record action progress in Action Log.

## Limitations

Single-location, daily planning; no supplier calendar, demand forecasting or global cost optimization. Overdue receipts are not assumed available. Expedite and purchase recommendations require supplier confirmation. Emergency costs use standard unit costs. Historical action statuses require review each planning cycle. Partial import failures may leave inconsistent input snapshots.

## Availability and confidentiality

This is an independent demonstration using synthetic data, not a client engagement. The downloadable workbook and screenshots will be added after portability and privacy checks. Excel 2021 compatibility is a target, not a verified claim.
