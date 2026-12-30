# Supply Chain & Inventory Analytics — Validation & DAX Appendix

[Project overview](README.md) | [Technical documentation](Technical_Documentation.md) | [Power BI report](Supply_Chain_Inventory_Analytics.pbix)

This appendix documents recorded data-quality checks, reconciliation results, a transaction-level stock investigation and selected DAX measures. Results refer to the full 2023–2025 dataset unless a Jan–Nov reporting filter is explicitly stated. Checks with incomplete detailed outputs are qualified accordingly. The formulas are selected project expressions, not a complete model export or independent audit.

## 1. Power Query validation register

### Source tables

| Query | Records | Main role | Load state in development model |
|---|---:|---|---|
| `suppliers` | 250 | Supplier reference | Enabled |
| `products` | 2,500 | Product reference | Enabled |
| `warehouses` | 12 | Warehouse reference | Enabled |
| `inventory_opening_balances` | 30,000 | Opening snapshot | Enabled |
| `purchase_orders` | 18,000 | PO header facts | Enabled |
| `purchase_order_lines` | 53,967 | PO line facts | Enabled |
| `inventory_movements` | 138,436 | Signed stock events | Enabled |

**Sum of table-record counts: 243,165.** This is not a join result. The total is calculated from the seven listed counts.

### Twenty validation queries

| # | Query name | Test described in development | Method recorded | Recorded outcome | Interpretation / limitation |
|---:|---|---|---|---|---|
| 1 | `Date_Check` | `expected_at` and `received_at` should not precede `ordered_at` when present | Date comparison / filtered reference query | No invalid chronological orders reported | Exact M code and total checked rows not documented here. |
| 2 | `Order_Lines_Check` | Order-line quantities and field consistency | Row filtering/profiling | A check was performed; full outcome unavailable | Do not claim every possible quantity rule was exhaustively proved. |
| 3 | `PO_Integrity_Check` | Every PO line’s `purchase_order_id` should match a PO header | Merge Left Anti | No unmatched references reported | Full anti-join table not reproduced here. |
| 4 | `PO_Without_Lines_Check` | Identify PO headers without order lines | Merge / grouping | No PO headers lacking lines reported | Exact original query output unavailable. |
| 5 | `Product_Integrity_Check` | Every line’s `product_id` should match a product | Merge Left Anti | No unmatched references reported | Individual error-count output not documented here. |
| 6 | `Movement_Check` | Inspect movement data and valid type/shape | Profiling / filters | Receipt/sale/transfer/adjustment categories examined | Not a substitute for complete audit of every movement property. |
| 7 | `Receipt_Integrity_Check` | Receipt movement to order-line ID relationship | Merge to PO lines | Receipt references reported as valid | Receipt quantities were additionally checked in query #8. |
| 8 | `Receipt_Quantity_Check` | Receipt quantities align with linked PO line quantities | Merge/expand `quantity_received`, compare differences | **51,369** receipt records compared; **zero difference** recorded | Exact relationship/multiplicity details beyond the historical check are not documented here. |
| 9 | `Movement_Sign_Check` | Sale negative, receipt positive, transfer both signs, adjustment both signs | Filter by type / sign inspection | Expected sign pattern reported | Exact per-type event totals unavailable. |
| 10 | `Transfer_Balance_Check` | Sum signed quantity per `transfer_id` | Group By transfer ID and sum | **12,067** transfers balanced to zero; two rows per ID | Global transfers should not create stock. |
| 11 | `Transfer_Product_Check` | Both legs of a transfer reference same product | Group / distinct-product count | Matching product within all examined pairs reported | Exact M text unavailable. |
| 12 | `Transfer_Warehouse_Check` | A transfer has distinct source/destination warehouses | Group / distinct-warehouse check | Two distinct warehouses per pair reported | Source/destination direction inferred from signed legs. |
| 13 | `Adjustment_Check` | Signed adjustment behavior | Filter adjustments by sign | Positive and negative adjustments observed | Adjustment-reason/root-cause metadata not available. |
| 14 | `Movement_Product_Integrity_Check` | Every movement product ID exists | Merge Left Anti | No unmatched IDs reported | Complete export unavailable. |
| 15 | `Movement_Warehouse_Integrity_Check` | Every movement warehouse ID exists | Merge Left Anti | No unmatched IDs reported | Complete export unavailable. |
| 16 | `PO_Supplier_Integrity_Check` | Every PO supplier exists | Merge Left Anti | No unmatched IDs reported | Complete export unavailable. |
| 17 | `PO_Warehouse_Integrity_Check` | Every PO warehouse exists | Merge Left Anti | No unmatched IDs reported | Complete export unavailable. |
| 18 | `Opening_Product_Integrity_Check` | Every opening-balance product exists | Merge Left Anti | No unmatched IDs reported | Complete export unavailable. |
| 19 | `Opening_Warehouse_Integrity_Check` | Every opening-balance warehouse exists | Merge Left Anti | No unmatched IDs reported | Complete export unavailable. |
| 20 | `Product_Supplier_Integrity_Check` | Every product’s listed supplier exists | Merge Left Anti | No unmatched IDs reported | Complete export unavailable. This validates reference presence, **not** actual order-supplier attribution. |

**Methodological note:** A zero-row Left Anti result proves no orphan keys for the evaluated input/key combination. It does not imply the connected financial and inventory measures are correct by itself.

### Stock calculation and investigation queries

| Query | Type | Actual action | Recorded result |
|---|---|---|---|
| `Stock_Movement_Summary` | Calculation | Group `inventory_movements` by product/warehouse and sum signed `quantity_change` | ~**29,717** combinations with movements |
| `Stock_Balance_Check` | Calculation | Left Join 30,000 opening pairs to movement summary, fill 283 missing movements with 0, add Ending Stock | **30,000** rows, full stock reconciliation |
| `Negative_Stock_Check` | Investigation | Filter `Ending_Stock_Units < 0`, sort from most negative | **10** negative pairs in full-period investigation |
| `Stock_Timeline_Check` | Investigation | Filter IP01578/W003, chronological sorting, Index, cumulative Custom Column | **8** events; final balance **−31** |

**Count consistency:** 7 base + 20 validation + 2 stock calculations + 2 investigations = **31** historical Power Query queries. This does not count the later Power BI model’s `Dim_Date` as another source CSV.

## 2. Full-period negative stock exceptions

The `Negative_Stock_Check` identified the following ten product–warehouse combinations.

| Product | Warehouse | Opening units | Net movement units | Ending units |
|---|---|---:|---:|---:|
| `IP01578` | `W003` | 75 | −106 | **−31** |
| `IP00733` | `W002` | 82 | −107 | **−25** |
| `IP01502` | `W009` | 78 | −95 | **−17** |
| `IP02104` | `W009` | 76 | −93 | **−17** |
| `IP02144` | `W009` | 85 | −100 | **−15** |
| `IP02142` | `W009` | 89 | −99 | **−10** |
| `IP00074` | `W002` | 86 | −90 | **−4** |
| `IP02040` | `W006` | 85 | −87 | **−2** |
| `IP01041` | `W011` | 80 | −81 | **−1** |
| `IP00313` | `W003` | 105 | −106 | **−1** |
| **Total deficit (absolute)** | | | | **123** |

The full-period negative-stock KPI returned **10 pairs and 123 deficit units**. The report later used the time-cumulative DAX measure and displayed **9 pairs and 113 units** under the **Jan–Nov 2025** cutoff. The differing cutoff is an important distinction; the two reported results must not be collapsed into one.

## 3. Negative stock case study

Initial stock: **75 units**, opening date **2023-01-01**. The investigation examined the relevant 8 `inventory_movements` rows in chronological order.

| Index | Date | Movement type | Signed `quantity_change` | Running stock after event |
|---:|---|---|---:|---:|
| 1 | 2023-03-07 | `transfer` | −21 | 54 |
| 2 | 2023-10-10 | `sale` | −23 | 31 |
| 3 | 2024-06-24 | `sale` | −15 | 16 |
| 4 | 2024-07-05 | `sale` | −19 | **−3** |
| 5 | 2024-07-14 | `adjustment` | −7 | −10 |
| 6 | 2024-08-10 | `transfer` | −1 | −11 |
| 7 | 2024-11-29 | `sale` | −13 | −24 |
| 8 | 2025-08-02 | `sale` | −7 | **−31** |

**First negative transition:** 2024-07-05, following a sale of 19 when the reconstructed balance was 16. The resulting **−3** is a reconstructed analytical value, **not** independent proof that physical goods were shipped without stock.

**Exact recorded M Custom Column:**

```powerquery
75 + List.Sum(
    List.FirstN(#"Added Index"[quantity_change], [Index])
)
```

- `#"Added Index"[quantity_change]`: ordered list from the earlier Index step.
- `List.FirstN(list, [Index])`: first N movement changes for the current row.
- `List.Sum(...)`: signed sum of those changes.
- `75 + ...`: add the case-specific opening stock.

The calculation distinguishes **ending stock** (one final total) from **running stock** after each transaction. The expression is specific to this case, not a general-purpose stock calculation.

## 4. Purchase-order validation results

### 4.1 Original all-period PO status table

| Status | PO count | Ordered units | Received units | Quantity receipt rate |
|---|---:|---:|---:|---:|
| `cancelled` | 406 | 360,132 | 0 | 0.00% |
| `open` | 467 | 443,477 | 0 | 0.00% |
| `partial` | 1,326 | 1,229,670 | 616,883 | 50.17% |
| `received` | 15,801 | 14,671,942 | 14,671,942 | 100.00% |
| **Total** | **18,000** | **16,705,221** | **15,288,825** | **91.52%** |

The original recorded status table also attributed registered order monetary value as follows:

| Status | Recorded `Total Purchase Order Value` |
|---|---:|
| cancelled | 155,606,697.65 |
| open | 184,454,353.47 |
| partial | 516,679,692.87 |
| received | 6,148,822,571.33 |
| **Total** | **7,005,563,315.32** |

**Key distinction:** the total registered value of partial POs (**516.68M**) is not equal to the *unreceived* value of their remaining units (**256.80M**). A correct outstanding metric must price only unreceived units at the relevant line cost.

### 4.2 Outstanding quantity and price computation

From the filtered active-status (`open`, `partial`) line summary:

```text
Ordered units, active-status lines:   1,673,147
Received units, active-status lines:    616,883
Difference / outstanding units:      1,056,264
```

`Overreceived PO Lines Check` returned **0**. The resulting full-period outstanding value was:

```text
Open lines outstanding value:        184,454,353.47
Partial lines outstanding value:     256,800,533.87
Combined:                            441,254,887.34
```

The reconciliation was tested in a separate `status` + `Outstanding PO Value` Table Visual after adding `KEEPFILTERS` to the measure.

### 4.3 Like-for-like Jan–Nov annual cohorts

| Year | Received | Partial | Open | Cancelled | Total POs | Outstanding value |
|---|---:|---:|---:|---:|---:|---:|
| 2023 | 5,143 | 416 | 0 | 148 | **5,707** | 78.53M |
| 2024 | 5,056 | 415 | 0 | 130 | **5,601** | 76.40M |
| 2025 | 4,675 | 400 | 242 | 111 | **5,428** | 182.65M |

The validation output additionally records **2025 open outstanding 100.66M** and **2025 partial outstanding 81.99M**. These rounded values add to the 182.65M year-cohort total.

### 4.4 Year-comparison policy change

**Earlier:** line chart alone filtered `Year-Month <> 2025-12`, but KPI cards could still use all months.

**Later corrected:** `Filters on this page` set `Dim_Date[Month Number] is not 12`, applying **Jan–Nov** to **2023, 2024 and 2025** across the relevant visuals. The year slicer was used to validate each annual period.

This policy is specifically about **comparative coverage** and does **not** mean December rows were deleted from source tables.

## 5. DAX measure reference

The expressions below are selected recorded project measures, formatted for readability without changing calculation logic. They are not a complete executable model; some measures depend on definitions not reproduced here.

### 5.1 Procurement: core measures

```dax
Total Purchase Orders =
DISTINCTCOUNT('purchase_orders'[purchase_order_id])

Total Ordered Units =
SUM('purchase_order_lines'[quantity_ordered])

Total Received Units =
SUM('purchase_order_lines'[quantity_received])

Quantity Receipt Rate =
DIVIDE([Total Received Units], [Total Ordered Units])

Total Purchase Order Value =
SUMX(
    'purchase_order_lines',
    'purchase_order_lines'[quantity_ordered]
        * 'purchase_order_lines'[unit_cost]
)

Incomplete Purchase Orders =
CALCULATE(
    [Total Purchase Orders],
    'purchase_orders'[status] IN {"open", "partial"}
)

Average PO Value =
DIVIDE([Total Purchase Order Value], [Total Purchase Orders])
```

### 5.2 Outstanding units and value — preserve formula evolution

```dax
-- Last directly recorded active-PO units measure
Outstanding PO Units =
CALCULATE(
    [Total Ordered Units] - [Total Received Units],
    'purchase_orders'[status] IN {"open", "partial"}
)
```

```dax
-- Earlier value measure: superseded for status-by-status visual
Outstanding PO Value =
CALCULATE(
    SUMX(
        'purchase_order_lines',
        (
            'purchase_order_lines'[quantity_ordered]
            - 'purchase_order_lines'[quantity_received]
        ) * 'purchase_order_lines'[unit_cost]
    ),
    'purchase_orders'[status] IN {"open", "partial"}
)
```

```dax
-- REVISED LAST OBSERVED VALUE MEASURE
Outstanding PO Value =
CALCULATE(
    SUMX(
        'purchase_order_lines',
        (
            'purchase_order_lines'[quantity_ordered]
            - 'purchase_order_lines'[quantity_received]
        ) * 'purchase_order_lines'[unit_cost]
    ),
    KEEPFILTERS(
        'purchase_orders'[status] IN {"open", "partial"}
    )
)
```

**Why the revision mattered:** With a `status` filter context in a chart/table, `KEEPFILTERS` intersects the pre-existing selection with the active-status condition. The recorded split (Open **184.45M**, Partial **256.80M**) demonstrates correct status segmentation.

### 5.3 PO line quality measure

```dax
Overreceived PO Lines Check =
COALESCE(
    CALCULATE(
        COUNTROWS(
            FILTER(
                'purchase_order_lines',
                'purchase_order_lines'[quantity_received] >
                'purchase_order_lines'[quantity_ordered]
            )
        ),
        'purchase_orders'[status] IN {"open", "partial"}
    ),
    0
)
```

**Observed card:** 0. The result applies to open and partial orders only.

### 5.4 Inventory measures

```dax
Opening Stock =
SUM(inventory_opening_balances[opening_units])

Net Inventory Movement =
SUM(inventory_movements[quantity_change])

Closing Stock =
VAR EndDate = MAX('Dim_Date'[Date])
VAR InitialStock =
    CALCULATE(
        [Opening Stock],
        REMOVEFILTERS('Dim_Date')
    )
VAR CumulativeMovement =
    CALCULATE(
        [Net Inventory Movement],
        FILTER(
            ALL('Dim_Date'),
            'Dim_Date'[Date] <= EndDate
        )
    )
RETURN
    InitialStock + CumulativeMovement
```

```dax
Negative Stock Records =
COALESCE(
    COUNTROWS(
        FILTER(
            CROSSJOIN(
                VALUES(products[product_id]),
                VALUES(warehouses[warehouse_id])
            ),
            [Closing Stock] < 0
        )
    ),
    0
)

Negative Stock Units =
COALESCE(
    SUMX(
        FILTER(
            CROSSJOIN(
                VALUES(products[product_id]),
                VALUES(warehouses[warehouse_id])
            ),
            [Closing Stock] < 0
        ),
        ABS([Closing Stock])
    ),
    0
)

Products Below Reorder Point =
COALESCE(
    COUNTROWS(
        FILTER(
            VALUES(products[product_id]),
            NOT ISBLANK([Stock vs Reorder Gap])
                && [Stock vs Reorder Gap] < 0
        )
    ),
    0
)
```

**Code not documented here:** `[Stock vs Reorder Gap]` definition, complete `Dim_Date` generation, other inventory visual/text/formatting measures.

### 5.5 Supplier measures

```dax
Supplier Spend (M) =
DIVIDE([Total Purchase Order Value], 1000000)

On-Time Delivery Rate =
DIVIDE(
    COALESCE([On-Time Delivery Orders], 0),
    [Eligible Delivery Orders]
)
```

**Additional measure definitions not reproduced:** `[On-Time Delivery Orders]`, `[Eligible Delivery Orders]`, `[Average Actual Lead Time]`, `[Average Recorded Lead Time]`, `[Average Lead Time Gap]`, supplier benchmark vs OTD, lead-time YoY comparisons and Supplier Key Insights. Recorded business rules: eligibility `received` and both dates nonblank; on-time `received_at <= expected_at`; actual LT from `ordered_at` to `received_at` for valid received POs; supplier recorded lead time from `suppliers[lead_time_days]` through the relevant supplier relationship. The benchmark calculation involved `REMOVEFILTERS('suppliers')`.

### 5.6 Warehouse measures

```dax
Total Inbound Units =
CALCULATE(
    SUM(inventory_movements[quantity_change]),
    inventory_movements[movement_type] IN {"receipt", "transfer"},
    inventory_movements[quantity_change] > 0
)

Total Outbound Units =
CALCULATE(
    -SUM(inventory_movements[quantity_change]),
    inventory_movements[movement_type] IN {"sale", "transfer"},
    inventory_movements[quantity_change] < 0
)

Total Transfer Units =
CALCULATE(
    SUMX(
        VALUES(inventory_movements[transfer_id]),
        CALCULATE(
            MAXX(
                inventory_movements,
                ABS(inventory_movements[quantity_change])
            )
        )
    ),
    inventory_movements[movement_type] = "transfer"
)

Total Transfers =
CALCULATE(
    DISTINCTCOUNTNOBLANK(inventory_movements[transfer_id]),
    inventory_movements[movement_type] = "transfer"
)
```

**Note:** Transfer volume counts a pair **once**, unlike adding both inbound and outbound legs. Individual transfer amounts and a route matrix are not reproduced here.

### Overdue-order analysis (not validated)

Outstanding value does not establish overdue value. A potential overdue calculation using expected dates and a hypothetical 2025-12-31 observation date was considered but not result-validated. The true snapshot date remains unknown; no overdue amount is reported as a completed KPI.

## 6. Calculation and design refinements

| Earlier state | Revised or final recorded state | Reason and evidence |
|---|---|---|
| `Outstanding PO Value` with basic `CALCULATE` status filter | `KEEPFILTERS` surrounding active status | Required correct Open/Partial breakdown; verified total and component values. |
| Card totals rounded to M/K for large numbers | Exact numbers displayed where needed (PO statuses, data-quality checks); M used for large financial summaries | Avoid hiding important small counts like 406/467. |
| Separate PO-value and PO-count monthly line charts | One **line and clustered column** dual-axis visual | Near-duplicate trend shapes; `Average PO Value` used as investigation instead of permanent third public KPI. |
| Monthly trend only excluded 2025-12 | Page-level exclude December **every year** | Align yearly comparisons and headline KPIs. |
| Four original Procurement cards; then temporary fifth `Outstanding PO Units` | Later final five-card Procurement state highlighted **Outstanding PO Value** with annual comparison and insights | Promote financially actionable remaining value without growing the KPI row indefinitely. The final layout is shown in the report preview. |
| Potential static insight text placeholders | Dynamic DAX-driven insight narratives | Year/supplier/product/warehouse slicers should not leave stale numbers. Exact final text DAX unavailable. |
| Initial model alternate Supplier→Product→PO lines filter path | Actual PO supplier attribution through PO headers/lines | Prevent supplier spend from being assigned to a product’s master supplier rather than actual order supplier. |
| Running stock formula hard-coded to one case | Cumulative DAX Closing Stock in analytical report | One-case Power Query diagnostic versus reusable date-aware report stock. |
| OTD rate with possible blank numerator | OTD numerator wrapped in `COALESCE(...,0)` | Distinguish zero on-time deliveries from missing eligible denominator. |
| Too many canvas elements / excessive empty space in early pages | Four-page consistent visual hierarchy with Key Insights | Portfolio visual clarity and business usefulness. |

## 7. Supplier and warehouse validation results

### 7.1 Supplier OTD 2025 check

The recorded validation gave these figures for Jan–Nov 2025:

```text
Eligible received orders:        4,675
On-time eligible deliveries:     1,054
Late eligible deliveries:        3,621
On-time Delivery Rate:           22.55%
Average Actual Lead Time:        36.74 days
Average Recorded Lead Time:      31.35 days
Average Lead Time Gap:           +5.39 days
Missing recorded LT:            0
```

**Interpretation constraints:** this is a rate among eligible orders, not among all orders; a “late” classification was based on `received_at > expected_at`. The actual lead-time gap was compared with the supplier’s recorded lead-time days. These are two related but distinct comparisons.

### 7.2 Supplier 009 test, Jan–Nov 2025

```text
Supplier identifier displayed:   Supplier 009
Supplier registered PO value:    17.79M
Eligible orders:                32
OTD rate:                      18.75%
Actual lead time:               57.00 days
Lead time gap:                 +6.00 days
```

This scenario tested slicer interaction and DAX filter propagation.

### 7.3 Warehouse transfer test

```text
Transfer movement rows (all data):   24,134
Distinct transfer IDs:               12,067
Invalid transfer pairs:                   0
Net signed transfer movement:             0
```

All-period warehouse KPIs: inbound **15,444,534**, outbound **875,824**, one-leg transfer units **155,709**, unique transfers **12,067**. Jan–Nov 2025: inbound **4,800,950**, outbound **266,102**, transfer units **46,884**, transfers **3,618**.

Exact DAX for scatter quadrant helpers, dynamic narratives and scorecard benchmarks is not reproduced here.
