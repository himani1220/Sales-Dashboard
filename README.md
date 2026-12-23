# Sales-Dashboard
Built an interactive Power BI Gift &amp; E-Commerce Sales Dashboard analyzing 1,000 orders across 100 customers and 70 gifting products. Merged multi-table data in Power Query, created a custom DATE table, and visualized ₹3.52M in total sales, quarterly/monthly revenue forecasts, occasion-based order trends, and customer demographics.


## E-Commerce & Gifting Sales Analytics Dashboard (Power BI)

An interactive **Power BI** dashboard analyzing retail gifting and e-commerce sales across India (`orders`, `products`, `customers`, and a custom `DATE` table) to track revenue growth, seasonal occasion demand, customer demographics, and product performance.

### Data Preparation & Modeling
* **Power Query & ETL:** Merged `Price (INR)` from `products` into `orders` to compute line-item **Revenue** (`Price × Quantity`), standardized date/time formats (`Order_Date`, `Order_Time`, `Delivery_Date`), and cleaned customer location and demographic fields.
* **Data Modeling:** Built a dedicated `DATE` table (`Date`, `Monthly`, `QUARTERLY`, `MONTH`, `Month Start`) and linked `orders` (1,000 rows) to `customers` (100 rows), `products` (70 rows), and `DATE` in a Star Schema.
* **Interactive Filtering:** Added a hierarchical **Category > Products** slicer to allow dynamic drill-down across product categories and individual SKUs.

### Key Business Insights & Analysis
* **Overall Revenue & Order Volume:** Generated **₹3.52M (3,520,664 INR)** in total sales across **1,000 orders** and **100 unique customers**, with an **Average Order Revenue of ₹3.52K** (ranging from a minimum single-order revenue of **₹203** to a peak of **₹10K**).
* **Quarterly & Monthly Seasonality (With Forecast):** Revenue dipped slightly in Q2 before surging to a peak in **Q3 (~₹1.25M)**, driven by a sharp monthly spike in **August 2023 (~₹0.8M)**, and tapering in Q4. Built-in Power BI time-series forecasting projects steady revenue performance into early 2024.
* **Top Gifting Categories & Products:** **Soft Toys**, **Colors**, and **Sweets** lead overall revenue contribution (as shown in the Treemap), followed by **Raksha Bandhan** items, **Cake**, **Mugs**, and **Plants**.
* **Occasion-Based Demand:** **Anniversary** and **Holi** drive the highest volume of customer orders (~170+ orders each), outperforming **Birthday**, **Raksha Bandhan**, **All Occasions**, **Valentine's Day**, and **Diwali**.
* **Customer Demographics & Geography:** Orders are distributed across **100 Indian cities** (including Panchkula, Bilaspur, Madurai, Mangalore, and Kolkata), with balanced spending between **Male** and **Female** shoppers across **70 distinct gift products**.

### Tools & Skills
`Power BI` · `Power Query` · `DAX` · `Star Schema Data Modeling` · `Time-Series Forecasting` · `Retail & Gifting Analytics`
