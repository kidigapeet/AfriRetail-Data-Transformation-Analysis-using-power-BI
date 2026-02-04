# 🌍 AfriRetail Data Transformation & Analysis

**Course:** DSA 3050A – Business Intelligence & Data Visualization  
**Tools:** Microsoft Power BI, Power Query (M Language)  
**Role:** Business Intelligence Analyst  

---

## 📖 Business Context
**AfriRetail Ltd** is a mid-sized retail company operating across East Africa (Kenya, Uganda, Tanzania, Rwanda). The management reported severe inconsistencies in their sales reporting, citing mismatched accounting records, duplicate products, and untrustworthy trends.

**The Objective:** To ingest raw, "dirty" data from multiple sources, clean and standardize it using **Power Query**, and build a robust Star Schema data model suitable for accurate visualization and decision-making.

---

## 📂 The Data (Raw & Dirty)
The project utilized three raw datasets containing intentional data quality issues:

1.  **`AfriRetail_Sales_Dirty.xlsx`**: Transactional data.
    * *Issues:* Mixed date formats (US/UK), text-based numbers (e.g., "1,500"), negative quantities, inconsistent capitalization (Kenya vs KENYA).
2.  **`AfriRetail_Products_Dirty.xlsx`**: Product reference data.
    * *Issues:* Duplicate product names due to spacing (e.g., "USB Cable" vs "USB  Cable"), missing cost prices.
3.  **`AfriRetail_Regions_Dirty.xlsx`**: Geographic mapping.
    * *Issues:* Missing region assignments, duplicate country entries.

---

## ⚙️ Technical Process (ETL Steps)

The entire transformation process was performed using **Power Query** without modifying the source files.

### 1. Data Ingestion & Staging
* Loaded raw Excel files into Power BI.
* Established a **Staging Layer** (grouping queries into a `Staging` folder) to separate raw data from the final transformation model.
* Renamed queries to standard conventions (`Staging_Sales`, `Staging_Products`, `Staging_Regions`).

### 2. Data Profiling & Quality Assessment
* Used **Column Quality** and **Column Distribution** tools to identify error patterns.
* Created a **Data Quality Flag** column to audit records:
    * Flagged `Negative Quantity` (e.g., -5 units).
    * Flagged `Missing Price`.
    * Marked valid records as `Clean`.

### 3. Cleaning & Standardization
* **Sales Table:**
    * **Dates:** Standardized mixed formats (YYYY-MM-DD and MM/DD/YYYY) into a single `Date` type.
    * **Text:** Trimmed, Cleaned, and Capitalized `Country`, `Branch`, and `Category` columns to fix joining errors.
    * **Financials:** Removed quotes and commas from `UnitPrice` (e.g., `"1,500"` → `1500`) and enforced **Fixed Decimal Number** currency type.
    * **Logic:** Converted negative quantities to absolute values to correct data entry typos.
* **Product Table:**
    * Removed duplicates based on `ProductName` to ensure a One-to-Many relationship.
    * Filled missing `CostPrice` values to prevent calculation errors.
* **Region Table:**
    * Standardized country names to match the Sales table.
    * Filled missing `Region` values with "East Africa".

### 4. Data Integration (Merges)
* Performed a **Left Outer Join** between `Sales` and `Products` to bring in `CostPrice` and `Supplier`.
* Performed a **Left Outer Join** between `Sales` and `Regions` to bring in `Region` and `MarketGroup`.
* *Key Step:* Expanded the merged tables to seamlessly integrate dimension attributes into the fact table.

### 5. Business Transformations
Derived new metrics using M-Language custom columns:
* **`TotalRevenue`**: `[Quantity] * [UnitPrice]`
* **`GrossProfit`**: `[TotalRevenue] - ([Quantity] * [CostPrice])`
* **`SalesBand`**: Categorical grouping (High/Medium/Low) based on revenue thresholds.

### 6. Data Modeling (Star Schema)
Transformed the flat structure into a dimensional model for optimized performance:
* **`Fact_Sales`**: The central transactional table containing keys and metrics.
* **`Dim_Product`**: Unique list of products and categories.
* **`Dim_Geography`**: Mapping of Countries to Regions and Markets.
* **`Agg_Sales_By_Region`**: An aggregated summary table for high-level reporting.

### 7. Governance
* Created an **`Audit_DataErrors`** query to isolate rows requiring manual review.
* Disabled load for all `Staging` queries to keep the final data model clean and lightweight.

---

## 📊 Final Schema
The project resulted in a clean Star Schema:
* **Fact Table:** `Fact_Sales`
* **Dimensions:** `Dim_Product`, `Dim_Geography`
* **Aggregation:** `Agg_Sales_By_Region`

---

## 🚀 How to View
1.  Download the **`DSA3050A_PowerQuery_Lab.pbix`** file.
2.  Open in **Microsoft Power BI Desktop**.
3.  Click **"Transform Data"** to view the Power Query Editor and step through the "Applied Steps" pane to see the full ETL history.
