# 🛍️ Retail Sales Analytics Dashboard — Power BI

An interactive Power BI report analysing retail sales performance across products, retailers, and channels. Built as a final project to demonstrate end-to-end data modelling, DAX calculations, and multi-page dashboard design.

---

## 📊 Report Pages

| Page | Description |
|------|-------------|
| **Revenue and Profit** | High-level view of total revenue and profit margins |
| **KPIs** | Key performance indicators filtered by year (2021) |
| **Shares** | Market/category share breakdown (filtered to Tees category) |
| **Product Comparison** | Side-by-side comparison of product performance |
| **Order Details** | Granular order-level data and transaction history |
| **Retailer Breakdown** | Sales performance split by retailer |
| **Franchise Purchases** | Deep-dive into franchise channel purchases (Hoodies & Sweatshirts) |

---

## 🗂️ Data Model

The semantic model is built on three core tables:

- **Orders** — transactional data including `Order_Date`, quantities, and revenue
- **Products** — product catalogue with `Product_Category` (e.g., Tees, Hoodies & Sweatshirts)
- **Retailers** — retailer metadata including `Retailer_Channel` (e.g., Franchise)
- **Returns** — Return transactions linked to Orders 

---

## ⚙️ Technical Highlights

- **Tool:** Power BI Desktop (`.pbip` project format)
- **Custom Visuals:** Tornado Chart, Radar Chart
- **Data Modelling:** Star schema with relationships between Orders, Products, and Retailers
- **DAX:** Measures for revenue, profit, KPIs, and market share calculations
- **Filters:** Cross-page drill-through and year-based date hierarchy filters
- **Theme:** Custom colour theme for consistent visual design

---

## 🚀 How to Open

1. Clone or download this repository
2. Open `Final Project.pbip` in **Power BI Desktop** (version April 2023 or later)
3. Navigate between pages using the bottom tab bar

> ⚠️ The custom visuals (Tornado Chart, Radar Chart) are bundled with the project. No additional installation needed.

---

## 🛠️ Skills Demonstrated

- Power BI data modelling and semantic layer design
- DAX measure development
- Multi-page interactive dashboard design
- Custom visual integration
- Git / GitHub version control for Power BI projects

---

## 👤 Author

**Mahdi Izadi**  
MSc Engineering | Data Analytics & BI  
[LinkedIn](https://www.linkedin.com/in/) · [GitHub](https://github.com/)

