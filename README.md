# 🛍️ Vrinda Store – Annual Sales Analytics Dashboard (2022)

An interactive **Excel dashboard** that analyses a full year (2022) of online sales for **Vrinda Store**, an Indian women's and men's ethnic & western apparel retailer. The project turns 31,047 raw order records into a one-page report built from PivotTables, PivotCharts and slicers, so the store owner can see how the business performed and where to focus next year.

https://github.com/shikhasharma250/Excel-Data-Analysis-Project/blob/main/Screenshot%202026-12-08%20182714.png

---

## 📌 Project Objective

Answer the key business questions for the year:

1. How did **sales and order volume** trend month by month?
2. Which **gender** contributes more sales?
3. Which **age group** and gender combination buys the most?
4. Which **states** generate the highest revenue?
5. Which **sales channels** bring in the most orders?
6. What share of orders are **delivered, cancelled, returned or refunded**?

---

## 📂 Workbook Structure (`Annuaal_Sales_Analytics.xlsx`)

| Sheet | Purpose |
|---|---|
| **Sales-Analytics Project** | The final dashboard: 6 charts + 3 slicers (Month, Category, Channel) |
| **Vrinda Store** | Cleaned raw data (31,047 rows × 21 columns) |
| **Order vs sales** | Pivot: monthly Sum of Amount and Count of Order ID |
| **Men vs Women** | Pivot: sales by gender |
| **Order Status** | Pivot: orders by status |
| **Sales** | Pivot: top 5 states by sales |
| **Age vs Gender** | Pivot: share of orders by age group and gender |
| **Channel** | Pivot: share of orders by channel |
| **Project Video Link** | Link to the YouTube walkthrough |

---

## 🗃️ Dataset

- **Records:** 31,047 order lines (28,471 unique Order IDs)
- **Period:** 4 Jan 2022 – 6 Dec 2022
- **Currency / Country:** INR / India
- **Total sales:** ₹21,176,377

| Column | Description |
|---|---|
| `Order ID`, `Cust ID` | Order and customer identifiers |
| `Gender`, `Age` | Customer demographics |
| `Age Group` | Derived: **Senior** (≥ 50), **Adult** (20–49), **Teenager** (< 20) |
| `Date`, `Month` | Order date and derived month name |
| `Status` | Delivered / Cancelled / Returned / Refunded |
| `Channel` | Ajio, Amazon, Flipkart, Meesho, Myntra, Nalli, Others |
| `SKU`, `Category`, `Size`, `Qty` | Product details (8 categories: Blouse, Bottom, Ethnic Dress, Kurta, Saree, Set, Top, Western Dress) |
| `Amount`, `currency` | Order value |
| `ship-city`, `ship-state`, `ship-postal-code`, `ship-country` | Shipping location |
| `B2B` | Business-to-business flag |

---

## 🧹 Data Preparation

- Checked for missing values and duplicates; standardised column names and values.
- Added **Age Group** with a formula: `=IF(Age>=50,"Senior",IF(Age>=20,"Adult","Teenager"))`.
- Added **Month** with a formula: `=TEXT(Date,"mmmm")`.
- Replaced coded gender values with **Men / Women** labels for readable charts.

---

## 📊 Dashboard Components

| Chart | Type | What it shows |
|---|---|---|
| Order vs Sales | Combo (column + line) | Monthly sales amount vs number of orders |
| Order Status | Pie | Delivery outcome of all orders |
| Order: Age vs Gender | Clustered column | Share of orders by age group and gender |
| Sales: Top 5 States | Bar | Highest revenue-generating states |
| Sales: Men vs Women | 3-D Pie | Revenue split by gender |
| Orders: Channels | 3-D Pie | Share of orders per sales channel |

**Slicers** (Month, Category, Channel) filter every chart at once for drill-down analysis.

---

## 🔍 Key Insights

- **Women drive the business:** ₹13.56M (64%) of sales vs ₹7.61M (36%) for men.
- **Adult women are the core customer:** 52.4% of all orders, more than double adult men (23.3%).
- **Seasonality:** Sales and orders peak in **March** (₹1.93M, 2,819 orders) and decline steadily to a low in **November** (₹1.62M, 2,383 orders).
- **Top 5 states:** Maharashtra (₹2.99M), Karnataka (₹2.65M), Uttar Pradesh (₹2.10M), Telangana (₹1.71M) and Tamil Nadu (₹1.68M).
- **Channels:** Amazon (35%), Myntra (23%) and Flipkart (22%) together account for about 80% of orders.
- **Fulfilment:** 92% of orders were delivered; the remaining ~8% were returned (3%), cancelled (3%) or refunded (2%).

---

## 💡 Recommendations

- Focus marketing and inventory on **women aged 20–49**, the largest segment.
- Launch campaigns or offers in **Q4** (Sep–Dec) to counter the downward trend.
- Strengthen presence in **Maharashtra, Karnataka and Uttar Pradesh**, and look at under-served states.
- Prioritise **Amazon, Myntra and Flipkart**, while reviewing low-share channels (Meesho, Nalli, Others).
- Investigate causes of the ~8% returns, cancellations and refunds to reduce lost revenue.
- Grow the men's and teenager segments with targeted product ranges.

---

## 🛠️ Tools & Techniques

- **Microsoft Excel**: data cleaning, formulas (`IF`, `TEXT`), PivotTables, PivotCharts, Slicers, dashboard design

---

## ▶️ How to Use

1. Download `Annuaal_Sales_Analytics.xlsx` and open it in Microsoft Excel (desktop version recommended for slicer support).
2. Go to the **Sales-Analytics Project** sheet.
3. Click the **Month**, **Category** or **Channel** slicer buttons to filter the dashboard (Ctrl+click for multiple selections).
4. Use the clear-filter icon at the top right of each slicer to reset.

---

## 🎥 Project Walkthrough

Full video explanation: https://www.youtube.com/watch?v=gTK5rNhWJyA

---

## 📄 License

This project is for learning and portfolio purposes.
