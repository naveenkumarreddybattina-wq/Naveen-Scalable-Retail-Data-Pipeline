# XYZ Retail ETL Case Study

## 📌 Problem Statement
XYZ Retail operates hundreds of stores across the country.  
Sales, inventory, product, and store data are fragmented across multiple CSVs and local systems.  
The leadership team needs a **centralized ETL pipeline** to clean, transform, and integrate this data into a scalable analytics platform.

**Business questions to answer:**
- Which products drive the highest revenue across regions?
- Which stores are underperforming?
- Which products are nearing stockouts and need replenishment?

---

## 🚀 Approach

1. **Data Cleaning**
   - Remove duplicates
   - Handle missing values
   - Standardize datetime fields (`sale_date`, `last_updated`)
   - Normalize text fields (product/store names, categories)

2. **Data Integration**
   - Merge all datasets into a unified schema:
     ```
     transaction_id, store_name, city, region, 
     product_name, category, quantity_sold, 
     price_sold, stock_quantity, sale_date
     ```

3. **Transformation**
   - Build Bronze → Silver → Gold layers (Medallion architecture)
   - Add derived metrics (revenue, gross profit)
   - Maintain quality checks (schema, duplicates, nulls)

4. **Analytics & Insights**
   - Total sales per store (last month)
   - Top 5 selling products
   - Low-stock alerts (<10 units) for reorder
   - Gross profit per product

5. **Pipeline & Architecture**
   - ETL workflow designed in **Databricks with PySpark**
   - Supports both batch ingestion (CSV) and real-time (future Kafka extension)
   - Scalable storage: ADLS Gen2 / AWS S3
   - Extensible to BI tools (Power BI, Tableau)

---

## 📂 Repository Structure



Run notebooks in Databricks
Outputs will be saved in outputs/
Results & Insights

Top 5 Products: Highest sales volume across stores.

Store Performance: Identified underperforming stores.

Inventory Alerts: Products with <10 stock flagged for reorder.

Profitability: Gross profit by product.
