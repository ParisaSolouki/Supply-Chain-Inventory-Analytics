# Supply Chain & Inventory Analytics — Technical Documentation

[Project overview](../README.md) | [Validation & DAX appendix](Validation_and_DAX_Appendix.md) | [Power BI report](../Supply_Chain_Inventory_Analytics.pbix)

## 1. Scope and analytical approach

This Power BI portfolio project examines procurement, inventory, supplier performance and warehouse operations using synthetic operational data from 2023–2025. The workflow prioritizes business questions, data integrity, consistent metric definitions and validation before report development. The final report contains four interactive pages; the comparison period is January–November of each year.

This document describes the recorded implementation and analytical decisions. The accompanying appendix contains selected DAX and M expressions and validation results. It is not a complete export of the semantic model or an independent re-execution of every check.

## 2. Source data and grain

The dataset is attributed to Analytics Engineering (see [dataset attribution](../README.md#dataset-attribution)). The recorded source version is v1.0.0; original release metadata is not available for confirmation. Financial amounts are expressed in unspecified dataset monetary units.

| Source table | Rows | Grain |
|---|---:|---|
| `suppliers` | 250 | Supplier |
| `products` | 2,500 | Product |
| `warehouses` | 12 | Warehouse |
| `inventory_opening_balances` | 30,000 | Product–warehouse opening snapshot, 2023-01-01 |
| `purchase_orders` | 18,000 | Purchase order header |
| `purchase_order_lines` | 53,967 | Purchase order line |
| `inventory_movements` | 138,436 | Signed inventory event |
| **Total** | **243,165** | Sum of source-table rows, not a joined row count |

A separate `Dim_Date` table supports report time filtering. Purchase order statuses are `received`, `partial`, `open` and `cancelled`; movement types are `receipt`, `sale`, `transfer` and `adjustment`.

## 3. Business questions and analytical grain

| Area | Business questions |
|---|---|
| Procurement | Order count and value; received-to-ordered quantities; order status distribution |
| Inventory | Stock by product and warehouse; products below reorder point; negative stock combinations; movement trends |
| Supplier performance | Spend by actual PO supplier; eligible on-time delivery rate; actual versus recorded lead time |
| Warehouse operations | Inbound and outbound volume; inter-warehouse transfer activity |

Order counts are evaluated at header grain, monetary values at line grain, inventory balances at product–warehouse grain, and transfers at transfer-ID grain. This prevents duplication when aggregating related transactions.

## 4. Data profiling and preparation

Power Query was used to review data types, missing values, ID uniqueness, category distributions and quantity signs. Profiling was extended beyond the default 1,000-row sample where appropriate. Twenty dedicated validation queries covered chronological consistency, key integrity, receipt reconciliation and inventory movements. The detailed query inventory is available in the [appendix](Validation_and_DAX_Appendix.md#1-power-query-validation-register).

The development query inventory comprised seven source queries, 20 validation queries, two stock calculation queries and two investigation queries. Supporting queries had load disabled to separate quality checks from the analytical model.

### 4.1 Key integrity and order lifecycle

- Left Anti joins checked foreign keys against corresponding reference entities and PO headers.
- Date comparisons checked whether expected or received dates preceded order dates; no such exceptions were reported.
- The 873 blank receipt dates matched the 467 open and 406 cancelled orders in the full dataset. These business-relevant nulls were retained.
- Receipt movements were reconciled against linked PO-line received quantities: 51,369 records checked with zero recorded quantity differences.
- Active PO lines were checked for received quantities exceeding ordered quantities; the validation measure returned zero.

### 4.2 Movement and transfer integrity

Receipts are positive, sales negative, and transfers and adjustments may have either sign. Transfer checks grouped by `transfer_id` and examined movement count, signed balance, product consistency and distinct warehouses. The recorded 12,067 transfers comprised 24,134 movement rows, with matched products, two distinct warehouses per pair and zero signed net transfer quantity.

### 4.3 Stock reconciliation

| Query | Transformation | Purpose |
|---|---|---|
| `Stock_Movement_Summary` | Group by product and warehouse; sum `quantity_change` | Aggregate signed movements at stock grain |
| `Stock_Balance_Check` | Left Outer merge opening balances with movement summary; replace unmatched net movements with zero; add ending stock | Preserve all 30,000 opening stock combinations |
| `Negative_Stock_Check` | Filter ending stock below zero; sort ascending | Identify negative balances |
| `Stock_Timeline_Check` | Filter one product–warehouse pair, sort by date, add index and running-stock calculation | Trace the first negative transition |

Of the 30,000 opening combinations, 283 had no movement records. Retaining them prevented loss of opening stock. Full-dataset reconciliation:

| Metric | Units |
|---|---:|
| Opening stock | 7,881,613 |
| Net signed movement | 14,569,878 |
| Closing stock | 22,451,491 |

The full-period check identified 10 negative combinations and a combined deficit of 123 units. These exceptions were retained rather than capped at zero. A transaction-level case study for `IP01578` / `W003` reconstructed eight events, beginning with 75 units and ending at −31. The first negative balance occurred on 2024-07-05. See the [case study and M expression](Validation_and_DAX_Appendix.md#3-negative-stock-case-study).

## 5. Relational data model

The model distinguishes reference entities (`suppliers`, `products`, `warehouses`) from PO headers, PO lines, signed movements and opening balances. The following decisions address grain, attribution and filter propagation:

| Decision | Rationale |
|---|---|
| PO header-to-line reporting path | Count orders once while retaining line-level quantity and cost calculations |
| Actual supplier attribution via PO headers | Avoid attributing procurement spend to the product's master/default supplier |
| Disable the alternative supplier-to-product reporting path | Prevent ambiguous supplier filter paths |
| Shared date dimension linked to `purchase_orders[ordered_at]` and `inventory_movements[movement_at]` | Consistent order-cohort and movement-period filtering |
| Separate opening stock from dated movements | Opening stock is a snapshot, not a monthly inventory event |

The documented date relationships are active, one-to-many and single-direction. The opening snapshot is not filtered as a movement fact by the date dimension. The complete final relationship metadata is not reproduced here; consult the PBIX Model view for the full diagram.

### Date dimension and reporting cutoff

`Dim_Date` provides Date, Year, Quarter, Month Name, Month Number, Year-Month and Month Start fields. Month Start supports date-based monthly grouping. The latest recorded order date is 2025-12-15 and the latest receipt date is 2025-12-31. To avoid comparing an incomplete December order period with complete months, the report excludes December from annual comparisons using a month-number filter. Source December rows remain intact.

Closing stock is cumulative through the selected period end, including movements before the selected year. It is distinct from net movement during the selected reporting period.

## 6. KPI calculation design

| Metric | Calculation / business rule |
|---|---|
| Total Purchase Orders | Distinct PO header IDs |
| Total Purchase Order Value / Supplier Spend | Sum of ordered line quantity × recorded unit cost; supplier attributed via actual PO |
| Quantity Receipt Rate | Total received units / total ordered units |
| Incomplete Purchase Orders | Open and partial PO headers |
| Outstanding PO Value | Remaining ordered units × unit cost, restricted to open and partial orders |
| Closing Stock | Opening snapshot + cumulative signed movements through selected end date |
| Negative Stock Records | Count of product–warehouse combinations with closing stock below zero |
| Negative Stock Units | Absolute magnitude of negative balances across those combinations |
| Products Below Reorder Point | Count of distinct products below threshold at network grain |
| On-Time Delivery Rate | Eligible received orders with `received_at <= expected_at` / eligible received orders with both dates |
| Actual Lead Time | Ordered-to-received duration in days for valid received orders |
| Lead Time Gap | Average actual duration minus average recorded supplier lead time |
| Total Inbound Units | Positive receipt and transfer quantities |
| Total Outbound Units | Absolute negative sale and transfer quantities |
| Total Transfer Units / Total Transfers | One magnitude per transfer ID / distinct nonblank transfer IDs |

Selected formulas, dependencies and result checks are documented in the [DAX appendix](Validation_and_DAX_Appendix.md#5-dax-measure-reference).

### Calculation refinements

- `KEEPFILTERS` was introduced into Outstanding PO Value to intersect the active-status condition with existing status filters. The open and partial rows then reconciled to their combined total without duplication.
- Closing Stock removes date filtering from opening balances and evaluates all dated movements through the selected end date.
- `CROSSJOIN` enables negative-stock checks at product–warehouse grain rather than aggregated product grain.
- The OTD numerator uses `COALESCE` to distinguish zero on-time deliveries from an absent eligible denominator.
- Distinct transfer IDs and a single quantity magnitude per transfer prevent double-counting paired movements.

## 7. KPI validation and report interaction tests

A dedicated KPI Testing page was used during development for reconciliation tables, test cards and experimental visuals. Validation covered status-level purchase quantities, outstanding value segmentation, cumulative stock, negative balances, supplier selection, transfer counts, date selection and chart interactions.

| Validation scenario | Recorded result |
|---|---|
| Full-period outstanding PO value | 184,454,353.47 open + 256,800,533.87 partial = 441,254,887.34 |
| Full-period remaining active PO units | 1,056,264 |
| Full-period stock | 22,451,491 units |
| Jan–Nov 2025 closing stock | 22,169,402 units |
| Jan–Nov 2025 negative stock | 9 combinations; 113 deficit units |
| Jan–Nov 2025 delivery eligibility | 4,675 orders; 1,054 on time; 3,621 late |
| Supplier 009, Jan–Nov 2025 | 32 eligible orders; 18.75% OTD; 57-day actual lead time |
| Jan–Nov 2025 transfers | 3,618 distinct transfers; 46,884 transferred units |

Development records report 11 Inventory and 9 Warehouse interaction tests completed successfully. Individual test scripts are not fully documented; these counts do not imply exhaustive testing of every filter combination.

## 8. Report implementation

| Page | Visual and interaction design |
|---|---|
| Procurement | Five KPI cards, monthly PO volume/value combo chart, status distribution, annual KPI comparison, top five suppliers by outstanding value; Year and Supplier slicers |
| Inventory | Closing stock, movement, reorder and negative-stock KPIs; monthly signed movement; warehouse stock; product–warehouse and replenishment tables; Year, Warehouse and Product slicers |
| Suppliers | Spend, OTD and lead-time KPIs; supplier ranking, monthly delivery and lead-time trends, supplier scorecard; Year and Supplier slicers |
| Warehouses | Inbound/outbound and transfer KPIs; warehouse scatter comparison, monthly flow trend, diverging transfer bars and scorecard; Year and Warehouse slicers |

The report uses a consistent navy/teal navigator, KPI hierarchy, conditional formatting and dynamic Key Insights. Procurement count and value trends were combined into one dual-axis chart after reviewing the redundancy of separate charts; axes must be interpreted independently. The annual procurement comparison retains all three years while applicable supplier filters remain relevant. Inventory exception formatting highlights negative balances. Warehouse volume changes are treated as descriptive activity rather than automatically positive or negative performance.

## 9. Analytical findings and recommendations

The published [README](../README.md#dashboard-previews) contains the four report previews and detailed Jan–Nov 2025 findings. The main operational follow-up areas are outstanding purchase orders, local stock exceptions, supplier delivery reliability and stock allocation across warehouses. Recommended actions include checking order age and due dates, validating transaction records, reviewing high-spend supplier performance and evaluating redistribution options. These are analytical recommendations, not implemented operational interventions or measured savings.

## 10. Limitations and interpretation

- The data are synthetic; results are illustrative, not observed real-company outcomes.
- The original currency and data snapshot timestamp are unspecified. Ordered value is not verified paid spend; outstanding value is not necessarily overdue.
- PO metrics are grouped by order date using recorded order statuses, not historical year-end snapshots. Newer cohorts may have had less time to be fulfilled.
- December is excluded for like-for-like annual reporting, not deleted from the underlying dataset.
- Network-wide reorder thresholds do not establish warehouse-level availability. Negative calculated stock requires investigation and is not independent proof of a physical shortage.
- OTD uses eligible received POs only. Expected order delivery dates and recorded supplier lead times are distinct planning concepts.
- Warehouse inbound/outbound measures exclude adjustments. Transfer totals are nonadditive across individual warehouses when both endpoints are included.
- Complete original M scripts, all DAX dependencies, model relationship metadata and test scripts are not reproduced. The appendix distinguishes recorded code from definitions and unvalidated ideas.
- Observed operational trends do not establish causality.

## 11. Deliverables

- [Interactive Power BI report](../Supply_Chain_Inventory_Analytics.pbix)
- [Dashboard previews](../README.md#dashboard-previews)
- [Validation register, stock case study and DAX reference](Validation_and_DAX_Appendix.md)
