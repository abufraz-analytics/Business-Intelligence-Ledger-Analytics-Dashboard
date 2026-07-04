# Jewelry Business Intelligence & Ledger Analytics Dashboard

## Project Introduction
Managing a jewelry manufacturing and wholesale business comes with unique challenges—tracking gold purity, gross weights, making charges, and handling complex credit ledgers simultaneously. This Power BI project is a complete data solution built to tackle exactly that. 

By plugging directly into a centralized SQL database, this dashboard cleans up multi-ledger operational data (Sales, Purchases, Metal Transfers, Receipts, and Making Charges) and turns it into clean, interactive, and actionable business insights. Whether you want a high-level birds-eye view of your daily averages or need a granular check on long-term customer credit aging, this system tracks everything without manual calculations.

---

##  Comprehensive View-by-View Breakdown

### 1️⃣ Customer Transaction Details
This is the primary operational workspace where everyday transaction health, balances, and immediate risk profiles are monitored.

![Customer Transaction Details](./CUSTOMER%20TRANSACTION%20DETAILS.png)

* **Dynamic Top-Row Gauges:** Four real-time indicators tracking *Total Pure Sales W/T*, *Total Pure Purchase W/T*, *Total Gold Debit/Credit*, and *Total Amount Debit/Credit*. These respond directly to date and month filters. If the debit/credit values dip into negative territory, the **Gauge bar color instantly switches to Red** while the background remains standard.
* **Isolated Customer Lifetime Ledger (Second Row):** Two major KPI cards capturing *Overall Total Gold* and *Overall Total Amount* balances. These completely bypass the calendar/date filters and focus exclusively on the selected customer name. If the lifetime balance is negative (we owe them), the **entire card background triggers a Red warning alert**; otherwise, it stays Golden.
* **Granular Audit Matrix (Bottom Left):** A wide-scroll horizontal table detailing absolute records per customer—covering gross weights, pure weights, cash receipts, and cheque tracking across all transaction headers.
* **Risk Management & Aging Index (Middle Right):** An automated customer activity tracker. It highlights accounts in **Red** if there has been no transaction for over 25 days. Inactive accounts past 15 days sit right below them, while active accounts under 15 days are grouped in **Green**. The view sorts accounts by volume, prioritizing larger amounts at the top.
* **Volume Analysis (Bottom Right):** A bar chart ranking specific calendar dates by transaction traffic to easily identify your busiest business days.

---

### 2️⃣ Alert & Prediction Details
This view focuses on trend analytics and tracking structural revenue flows to plan production and stock management.

![Alert & Prediction Details](./ALERT%20&%20PREDICTION%20DETAILS.png)

* **Time-Series Sales Forecasting (Top Panel):** A statistical line graph mapping out historical daily sales velocity alongside future growth projections (shaded boundaries). It serves as a visual indicator to check whether the business path is on a growth curve or hit by a temporary market slowdown.
* **Hierarchical Revenue Decomposition Tree (Bottom Panel):** A breakdown tree that lets you click and split total sales records into multiple analytical branches—instantly digging deep from category and month, down to customer names, fiscal quarters, and individual days.

---

### 3️⃣ No Transaction & Visual Details
This section is engineered to spotlight dormant customer retention and manage processing fee collections.

![No Transaction & Visual Details](./NO%20TRANSACTION%20%26%20VISUAL%20DETAILS.png)

* **Operational Volume Mix (Top Left):** A clear donut breakdown showing the direct operational split between Sales, Purchase, Sales Return, and physical Metal Payments.
* **Making Fee Gaps (Top Middle):** A bar chart mapping out *Total Sales Making Amount* against actual *Sales Making Cash Received* per customer. This visually pinpoints outstanding processing balances that need recovery.
* **Dormant Customer Directory (Right Panel):** A security-masked target list focusing on historical clients who haven't logged any transactions during the current fiscal period. This serves as an automated target list for re-engagement calls.
* **Monthly Seasonality Trends (Bottom Left):** A tracking bar chart organizing business volumes by month to reveal peak sales periods and annual cycles.

---

### 4️⃣ Executive Macro Overview
A dedicated control panel optimized for quick management updates and high-level summaries.

![Overall Details](./OVER%20ALL%20DETAILS.png)

* **Core Business Performance Tickers (Right Panel):** A vertical stack of clean KPI indicators providing global summaries—including gross sales/purchase weights, pure weights, total making charges, per day average gross weights, and average making run-rates.
* **Global Control Center (Bottom Panel):** Houses master filters (Customer Name, Date, Month, and Category) to easily flip the dashboard between a single personalized account target or an enterprise-wide macro review.

---
