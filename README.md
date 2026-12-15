# Supply Chain & Inventory Analytics | Power BI

## Project Overview

This end-to-end Power BI project analyzes supply chain and inventory performance across four key operational areas: procurement, inventory management, supplier performance, and warehouse operations.

The project focuses on identifying purchase order fulfillment risks, inventory imbalances, supplier delivery performance, and warehouse activity patterns to support data-driven operational decisions.

The analytical workflow covers data profiling, data cleaning, data quality validation, relational data modeling, DAX measure development, KPI testing, and interactive dashboard design.

### Project Highlights

| Metric | Value |
|---|---:|
| Source Tables | 7 |
| Total Source Records | 243,165 |
| Products | 2,500 |
| Suppliers | 250 |
| Warehouses | 12 |
| Purchase Orders | 18,000 |
| Inventory Movements | 138,436 |
| Data Validation Checks | 20 |
| Business Questions | 12 |
| Interactive Report Pages | 4 |
| Data Period | 2023–2025 |

[Download the Power BI Report (.pbix)](Supply_Chain_Inventory_Analytics.pbix)

---

### Project Documentation

For a detailed understanding of the analytical methodology, technical implementation, and validation procedures, explore the following documents:

- [Technical Documentation](documentation/Technical_Documentation.md) — Data preparation, validation methodology, data modeling, KPI development, analytical decisions, and report implementation.

- [Validation & DAX Appendix](documentation/Validation_and_DAX_Appendix.md) — Detailed data quality checks, inventory reconciliation, transaction-level investigations, DAX calculations, and KPI validation results.

---

## Business Objectives

The project addresses four core business areas:

- **Procurement:** Monitor purchasing activity, order fulfillment, and outstanding purchase order value.
- **Inventory Management:** Evaluate stock levels, identify inventory imbalances, and assess replenishment requirements.
- **Supplier Performance:** Assess purchasing spend, delivery reliability, and lead time performance.
- **Warehouse Operations:** Understand inventory flows, warehouse activity, and inter-warehouse stock allocation.

---

## Business Questions

### Procurement

1. How many purchase orders were placed, and what was their monetary value?
2. What proportion of ordered quantities was received?
3. How are purchase orders distributed across different status categories?

### Inventory Management

4. What are the stock levels across products and warehouses?
5. Which products are below their reorder points?
6. Which product–warehouse combinations have negative stock balances?
7. How do inventory movements change over time?

### Supplier Performance

8. How is purchasing spend distributed across suppliers?
9. What percentage of eligible supplier deliveries arrived on time?
10. How does actual lead time compare with recorded supplier lead time?

### Warehouse Operations

11. What volumes move into and out of each warehouse?
12. How are inventory transfers distributed across warehouses?

---

## Dataset

The project uses the synthetic [Inventory & Supply Chain Dataset](https://www.analyticsengineering.com/datasets/inventory-supply-chain) provided by Analytics Engineering.

The dataset contains interconnected operational records covering procurement, suppliers, products, inventory movements, opening stock balances, and warehouse operations from 2023 to 2025.

### Dataset Structure

| Table | Records | Description |
|---|---:|---|
| `suppliers` | 250 | Supplier information and recorded lead times |
| `products` | 2,500 | Product information, unit costs, and reorder points |
| `warehouses` | 12 | Warehouse information, locations, and capacity |
| `inventory_opening_balances` | 30,000 | Initial stock balances by product and warehouse |
| `purchase_orders` | 18,000 | Purchase order headers, dates, suppliers, and statuses |
| `purchase_order_lines` | 53,967 | Product-level ordered quantities, received quantities, and unit costs |
| `inventory_movements` | 138,436 | Receipts, sales, transfers, and inventory adjustments |
| **Total** | **243,165** | |

The recorded dataset version used for this project is v1.0.0, although the original download metadata is unavailable for independent confirmation. The publisher provides v1.0.1 under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

All financial values are presented in the dataset's unspecified monetary units.

---

## Tools & Technologies

| Tool | Application |
|---|---|
| Power BI Desktop | Data modeling, KPI development, and interactive reporting |
| Power Query | Data profiling, transformation, cleaning, and validation |
| DAX | Business metrics, cumulative calculations, filter context, and time-based comparisons |
| GitHub | Project documentation and portfolio publication |

---

## Project Workflow

The project followed a structured analytical workflow:

1. Business problem definition
2. Data exploration and profiling
3. Data cleaning and transformation
4. Data quality and integrity validation
5. Data modeling
6. DAX measure development
7. KPI validation and testing
8. Interactive dashboard development
9. Business insight generation
10. Business recommendations and project documentation

---

## Data Preparation & Validation

Power Query was used to explore, transform, and validate the seven source tables before developing the analytical model.

Implemented 20 dedicated data validation checks in Power Query, alongside stock reconciliation and exception investigation queries. Supporting queries were kept separate from the analytical model by disabling their load.

### Data Profiling & Cleaning

- Reviewed column data types, missing values, unique identifiers, and category distributions.
- Examined column quality, distribution, and profiling across the full dataset.
- Validated purchase order dates and their chronological consistency.
- Investigated missing receipt dates in relation to purchase order statuses.
- Preserved business-relevant null values rather than applying unnecessary replacements.
- Verified positive and negative inventory movement quantities according to movement type.
- Used Group By operations and table merges to prepare inventory reconciliation calculations.

### Data Quality & Integrity Checks

| Validation Area | Result |
|---|---|
| Primary and foreign key integrity | No unmatched references were reported in the documented integrity checks |
| Purchase order date consistency | No invalid chronological order dates were reported |
| Receipt quantity reconciliation | 51,369 receipt movement records checked against linked purchase order lines, with zero recorded quantity differences |
| Transfer integrity | 12,067 transfers reconciled across 24,134 movement records |
| Transfer quantity balance | Net signed transfer quantity reconciled to zero |
| Opening balance completeness | All 30,000 product–warehouse combinations retained |
| Missing movement records | 283 combinations without inventory movements identified and preserved |
| Active PO quantity validation | Zero overreceived purchase order lines identified among open and partial orders |

### Inventory Reconciliation

Inventory balances were reconciled by combining opening stock with cumulative signed inventory movements.

A Left Outer Join was used to preserve all product–warehouse combinations, including 283 combinations without recorded inventory activity. Missing net movement values for these combinations were replaced with zero.

The full-dataset inventory reconciliation produced the following results:

| Metric | Units |
|---|---:|
| Opening Stock | 7,881,613 |
| Net Inventory Movement | 14,569,878 |
| Closing Stock | 22,451,491 |

The reconciliation confirmed that:

**Opening Stock + Net Inventory Movement = Closing Stock**

### Negative Stock Investigation

Rather than removing or replacing negative inventory balances, these records were retained for further investigation.

The full-dataset analysis identified:

- 10 product–warehouse combinations with negative closing stock.
- A combined stock deficit of 123 units.

A transaction-level investigation was performed on an affected product–warehouse combination by reconstructing its running inventory balance.

The investigation involved:

- Filtering inventory movements for the selected product and warehouse.
- Sorting transactions chronologically.
- Creating an index column.
- Calculating cumulative inventory movements.
- Identifying the first transaction after which the calculated stock balance became negative.

This approach helped distinguish ending stock balances from transaction-level running stock and supported a more detailed investigation of inventory exceptions.

Further details, including the transaction-level case study and validation results, are available in the [Validation & DAX Appendix](documentation/Validation_and_DAX_Appendix.md).

---

## Data Modeling

A relational data model was developed to connect purchasing, inventory, supplier, product, and warehouse data while preserving the appropriate level of detail for each table.

### Key Modeling Decisions

- Distinguished purchase order headers from purchase order lines to avoid duplicate order counts.
- Preserved product–warehouse granularity for inventory calculations.
- Established relationships between transactional tables and reference tables.
- Created a dedicated date dimension to support consistent time filtering and reporting.
- Prioritized supplier attribution through actual purchase orders rather than the supplier assigned to the product master record.
- Disabled the alternative supplier-to-product filter path to prevent ambiguous relationships and misleading supplier spend calculations.
- Maintained opening inventory balances separately from transactional inventory movements.

### Date Dimension

A dedicated `Dim_Date` table was created to support:

- Year and month filtering.
- Monthly trend analysis.
- Year-over-year comparisons.
- Cumulative inventory calculations.
- Consistent reporting periods.

The date dimension was connected to purchase order dates and inventory movement dates.

### Reporting Period

The report compares January–November across 2023, 2024, and 2025.

December was excluded from the comparative reporting period because purchase order activity for December 2025 was incomplete.

This ensured consistent calendar coverage across the three reporting years without removing December records from the underlying dataset.

Additional modeling decisions and their rationale are documented in the [Technical Documentation](documentation/Technical_Documentation.md).

---

## DAX & KPI Development

DAX measures were developed to calculate business metrics, support dynamic filtering, and provide context-sensitive analytical insights.

### Key Calculation Techniques

- `DISTINCTCOUNT` for accurate purchase order counts.
- `SUMX` for line-level financial calculations.
- `CALCULATE` for modifying filter context.
- `KEEPFILTERS` for preserving existing status selections.
- `DIVIDE` for safe ratio calculations.
- `REMOVEFILTERS` and `ALL` for cumulative inventory calculations and benchmarking.
- `CROSSJOIN` for product–warehouse inventory exception analysis.
- `COALESCE` for appropriate blank-value handling.

### Core Business Metrics

| Business Area | KPIs |
|---|---|
| Procurement | Total Purchase Orders, Total Purchase Order Value, Quantity Receipt Rate, Incomplete Purchase Orders, Outstanding PO Value |
| Inventory | Closing Stock, Net Inventory Movement, Products Below Reorder Point, Negative Stock Records, Stock Deficit Units |
| Suppliers | Total Supplier Spend, On-Time Delivery Rate, Average Actual Lead Time, Average Lead Time Gap |
| Warehouses | Total Inbound Units, Total Outbound Units, Total Transfer Units, Total Transfers |

### Selected DAX Measures

#### Total Purchase Order Value

Calculates the monetary value of purchase orders by multiplying ordered quantities by their corresponding unit costs at the order-line level.

```dax
Total Purchase Order Value =
SUMX(
    'purchase_order_lines',
    'purchase_order_lines'[quantity_ordered]
        * 'purchase_order_lines'[unit_cost]
)
```

#### Outstanding PO Value

Calculates the remaining monetary value of unreceived quantities for open and partially received purchase orders.

```dax
Outstanding PO Value =
CALCULATE(
    SUMX(
        'purchase_order_lines',
        (
            'purchase_order_lines'[quantity_ordered]
            - 'purchase_order_lines'[quantity_received]
        )
        * 'purchase_order_lines'[unit_cost]
    ),
    KEEPFILTERS(
        'purchase_orders'[status] IN {"open", "partial"}
    )
)
```

The use of `KEEPFILTERS` ensures that existing purchase order status selections are preserved, enabling accurate breakdowns of outstanding value by status.

#### Closing Stock

Calculates inventory at the selected period end by combining opening stock with cumulative inventory movements.

```dax
Closing Stock =
VAR EndDate =
    MAX('Dim_Date'[Date])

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

#### On-Time Delivery Rate

Calculates the proportion of eligible received purchase orders delivered on or before their expected delivery date.

```dax
On-Time Delivery Rate =
DIVIDE(
    COALESCE([On-Time Delivery Orders], 0),
    [Eligible Delivery Orders]
)
```

#### Total Transfers

Counts distinct transfer identifiers rather than movement records to avoid counting the departure and arrival of the same transfer as two separate transfers.

```dax
Total Transfers =
CALCULATE(
    DISTINCTCOUNTNOBLANK(
        inventory_movements[transfer_id]
    ),
    inventory_movements[movement_type] = "transfer"
)
```

Additional DAX measures, calculation refinements, business logic, and validation results are available in the [Validation & DAX Appendix](documentation/Validation_and_DAX_Appendix.md).

---

## KPI Validation & Testing

A dedicated KPI Testing page was used during development to validate business calculations before incorporating them into the final report.

Validation activities included:

- Comparing calculated purchase order quantities with status-level totals.
- Reconciling outstanding purchase order value across open and partial orders.
- Checking inventory balances against opening stock and cumulative movements.
- Validating negative stock counts and deficit quantities.
- Testing supplier-level delivery performance calculations.
- Verifying transfer quantities and distinct transfer counts.
- Testing slicers, filter context, and visual interactions.
- Reviewing year-over-year comparisons across consistent reporting periods.

The results of these checks informed subsequent calculation refinements and modeling decisions.

Detailed validation procedures and numerical reconciliation results are documented in the [Validation & DAX Appendix](documentation/Validation_and_DAX_Appendix.md).

---

## Dashboard Previews

The final Power BI report consists of four interactive pages, each focused on a distinct operational area.

The report includes consistent navigation, contextual slicers, conditional formatting, dynamic KPIs, year-over-year comparisons, interactive visuals, and dynamic business insights.

### 1. Procurement Performance

This report page evaluates purchasing activity, order fulfillment, and outstanding purchase order value.

**Key features:**

- Purchase order volume and monetary value.
- Quantity receipt rate.
- Incomplete purchase orders.
- Outstanding purchase order value.
- Monthly purchase order volume and value trends.
- Purchase order status distribution.
- Annual KPI comparisons.
- Top suppliers by outstanding purchase order value.

![Procurement Dashboard](dashboards/01_Procurement.png)

#### Key Findings — January–November 2025

- Total purchase orders reached 5,428, representing a 3.09% decrease compared with 2024.
- Total purchase order value decreased by 3.62%.
- Quantity receipt rate declined to 89.36%, a decrease of 4.97 percentage points.
- Incomplete purchase orders increased to 642, representing 11.83% of total orders.
- Outstanding purchase order value increased by 139.09%, reaching 182.65M.
- Open orders accounted for nearly 95% of the increase in outstanding purchase order value.
- The five suppliers with the highest outstanding purchase order value represented only approximately 6.6% of the total outstanding value.

**Business Recommendation**

Prioritize the review of open and partially received purchase orders across the wider supplier base. Assess order age and expected delivery dates to identify orders requiring immediate follow-up.

---

### 2. Inventory Analysis

This report page evaluates inventory levels, stock movements, replenishment requirements, and negative stock exceptions.

**Key features:**

- Closing stock.
- Net inventory movement.
- Products below reorder point.
- Negative stock records and deficit units.
- Monthly positive and negative inventory movements.
- Closing stock by warehouse.
- Product–warehouse stock analysis.
- Replenishment analysis.

![Inventory Dashboard](dashboards/02_Inventory.png)

#### Key Findings — January–November 2025

- Closing stock reached 22.17M units, increasing by 28.96% compared with the previous year.
- Net inventory movement decreased by 3.50% to approximately 4.54M units.
- Nine product–warehouse combinations had negative closing stock balances, representing a combined deficit of 113 units.
- Negative stock records more than doubled compared with the previous year.
- No products were below their network-wide reorder points at the selected period end.

The coexistence of increasing overall inventory and negative local stock balances highlights the importance of evaluating inventory at both network and warehouse levels.

**Business Recommendation**

Investigate recurring negative stock balances, verify inventory transaction accuracy, and assess whether stock redistribution between warehouses could improve local inventory availability.

---

### 3. Supplier Performance Analysis

This report page evaluates purchasing spend, supplier delivery reliability, and lead time performance.

**Key features:**

- Total supplier spend.
- On-time delivery rate.
- Average actual lead time.
- Average lead time gap.
- Top suppliers by purchasing spend.
- Monthly delivery performance trends.
- Actual versus recorded lead time analysis.
- Supplier performance scorecard.

![Supplier Performance Dashboard](dashboards/03_Supplier_Performance.png)

#### Key Findings — January–November 2025

- Total supplier spend reached approximately 2.13 billion monetary units.
- The overall on-time delivery rate was 22.55%, increasing by 0.95 percentage points compared with 2024.
- Among 4,675 eligible received purchase orders, 1,054 arrived on time.
- Average actual lead time was 36.74 days, compared with an average recorded lead time of 31.35 days.
- Actual lead time exceeded recorded lead time by an average of 5.39 days.
- Four of the five highest-spend suppliers performed below the overall on-time delivery rate.
- Actual lead time remained above recorded lead time throughout the reporting period.

Supplier 009, the highest-spend supplier, recorded an on-time delivery rate of 18.75% and an average actual lead time of 57 days.

**Business Recommendation**

Review the delivery performance of high-spend suppliers, particularly Supplier 009, and reassess recorded lead time estimates to improve procurement planning and delivery reliability.

---

### 4. Warehouse Operations Analysis

This report page examines warehouse activity, inbound and outbound inventory flows, and inter-warehouse transfers.

**Key features:**

- Total inbound units.
- Total outbound units.
- Total transfer units.
- Distinct transfer count.
- Warehouse-level inbound versus outbound comparison.
- Monthly inbound and outbound trends.
- Inter-warehouse transfer flows.
- Warehouse operations scorecard.

![Warehouse Operations Dashboard](dashboards/04_Warehouse_Operations.png)

#### Key Findings — January–November 2025

- Inbound inventory volume reached approximately 4.80M units, decreasing by 3.34% compared with 2024.
- Outbound inventory volume remained relatively stable at 266.10K units, decreasing by 0.47%.
- Inter-warehouse transfer volume decreased by 3.61% to 46.88K units.
- A total of 3,618 distinct transfers were recorded.
- Canada DC 12 received approximately 4.19K transferred units while sending 3.48K units to other warehouses.

**Business Recommendation**

Assess warehouse replenishment requirements and review inter-warehouse inventory allocation to identify opportunities for improving stock distribution.

---

## Key Business Insights

The analysis identified several operational areas requiring further investigation.

| Business Area | Key Finding | Recommended Action |
|---|---|---|
| Procurement | Outstanding purchase order value increased significantly despite lower purchasing volume | Review open and partially received orders |
| Inventory | Overall inventory increased while negative local balances persisted | Investigate stock discrepancies and assess redistribution |
| Supplier Performance | Low on-time delivery rates and persistent lead time gaps | Review supplier reliability and reassess lead time estimates |
| Warehouse Operations | Inbound activity and transfer volumes declined while outbound activity remained relatively stable | Evaluate replenishment requirements and stock allocation |

These findings demonstrate how procurement, inventory, supplier, and warehouse metrics can be examined together to identify operational risks and support more informed business decisions.

---

## Analytical Assumptions & Limitations

- The dataset is synthetic and designed for analytical purposes. The findings do not represent measured outcomes from a real organization.
- Annual comparisons are restricted to January–November for consistent reporting coverage.
- Financial measures represent registered purchase order values, not verified payments or realized costs.
- The original dataset currency is unspecified.
- Outstanding purchase orders are not necessarily overdue. A verified dataset snapshot date would be required for a definitive overdue order analysis.
- On-time delivery performance is calculated using eligible received purchase orders with available delivery dates.
- Reorder point analysis is performed at the product level across the warehouse network.
- Negative calculated stock balances indicate exceptions requiring investigation rather than confirmed physical stock shortages.
- Warehouse inbound and outbound calculations exclude inventory adjustments.
- Inter-warehouse transfer volumes are calculated without double-counting paired transfer movements.
- Relationships between observed operational trends should not be interpreted as confirmed causal relationships.

---

## Skills Demonstrated

### Technical Skills

- Power BI dashboard development
- Power Query and data transformation
- Data profiling and data quality validation
- Referential integrity checks
- Data reconciliation
- Relational data modeling
- DAX measure development
- Filter context management
- Time-based analysis
- KPI validation
- Conditional formatting
- Interactive report design

### Analytical & Business Skills

- Supply chain analytics
- Procurement performance analysis
- Inventory management analytics
- Supplier performance evaluation
- Warehouse operations analysis
- Exception investigation
- Business performance monitoring
- Data storytelling
- Actionable business recommendations

---

## Repository Structure

```text
Supply-Chain-Inventory-Analytics/
│
├── README.md
├── Supply_Chain_Inventory_Analytics.pbix
│
├── dashboards/
│   ├── 01_Procurement.png
│   ├── 02_Inventory.png
│   ├── 03_Supplier_Performance.png
│   └── 04_Warehouse_Operations.png
│
└── documentation/
    ├── Technical_Documentation.md
    └── Validation_and_DAX_Appendix.md
```

---

## How to Explore the Project

1. Download the [Power BI Report](Supply_Chain_Inventory_Analytics.pbix) from this repository.
2. Open the file using Power BI Desktop.
3. Navigate between the four report pages using the built-in navigation menu.
4. Use the available year, supplier, product, and warehouse filters to explore the analytical results.
5. Review the [Technical Documentation](documentation/Technical_Documentation.md) for the analytical methodology and implementation details.
6. Explore the [Validation & DAX Appendix](documentation/Validation_and_DAX_Appendix.md) for detailed calculations, data quality checks, and KPI validation results.

Static dashboard previews are available in this README and in the `dashboards` directory.

---

## Dataset Attribution

The original synthetic inventory and supply chain dataset was provided by [Analytics Engineering](https://www.analyticsengineering.com/datasets/inventory-supply-chain).

Data preparation, validation, analytical modeling, DAX measures, business analysis, and dashboard development were carried out as part of this portfolio project.
