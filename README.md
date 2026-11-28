# 🛍️ Myntra Sales Analysis Dashboard (Power BI)

An interactive two-page Power BI dashboard that analyses **180,000 Myntra orders (Jan 2023 – Dec 2025)** across categories, brands, cities, payment methods and order outcomes, backed by a product catalog and web-review data.

## 🎥 Project Walkthrough

[![Watch the walkthrough on YouTube] https://youtu.be/bfS1Y3vVIJM?si=nmLdEYzLDSCY3UNg

▶️ **Video:**(https://youtu.be/bfS1Y3vVIJM?si=nmLdEYzLDSCY3UNg)

> Replace `YOUR_VIDEO_ID` with the ID of your uploaded video.

---

## 📌 Project Overview

The goal of this project is to turn raw e-commerce order data into a clear, filterable dashboard that answers questions such as:

- How much revenue is being generated, and where does it come from (category, brand, city)?
- What share of orders is delivered, shipped, cancelled or returned?
- Which payment modes and products drive the most revenue and volume?
- How does revenue trend month by month?
- How do discounts and selling prices look on average?
- Which categories attract the most customer reviews?

## 📊 Dashboard Pages

### Page 1 — Data Analysis
| Visual | What it shows |
|---|---|
| KPI cards | Total Net Revenue, Order Count, Total Quantity Sold, SKU Count |
| Bar chart | Net Revenue by Category |
| Column chart | Net Revenue by Brand |
| Bar chart | Net Revenue by City |
| Donut chart | Order Status split (Delivered / Shipped / Cancelled / Returned) |
| Slicers | Category, Brand, City |
| Navigation button | "Click Here for Page 2" |

### Page 2 — Detailed Analysis
| Visual | What it shows |
|---|---|
| KPI cards | Average Selling Price, Delivered Orders, Returned Orders, Average Discount |
| Line chart | Net Revenue trend by month |
| Column chart | Net Revenue by Payment Method |
| Bar chart | Top products by quantity sold |
| Bar chart | Review count by category (web catalog) |
| Slicers | Category, Payment Mode, Order Status, Brand |

Both pages use a custom Myntra-themed background and a pink (`#E5007D`) colour scheme.

## 🗃️ Data Model

Six CSV files are loaded through Power Query:

| Table | Rows | Description |
|---|---|---|
| `myntra_orders_master` | 180,000 | Main orders fact table used by most visuals |
| `myntra_summer_orders` | 45,000 | Summer-season orders |
| `myntra_winter_orders` | 45,000 | Winter-season orders |
| `myntra_festive_orders` | 45,000 | Festive-season orders |
| `myntra_product_catalog` | 2,500 | SKU details: brand, gender, category, base price, size stock (XS–XL), season |
| `myntra_web_catalog` | 2,500 | Web rating and review count per SKU |

**Order table columns:** `Order_ID`, `SKU`, `Brand_Name`, `Product_Name`, `Category`, `Gender`, `Order_Date`, `Delivered_Date`, `City`, `City_Tier`, `Order_Status`, `Return_Flag`, `Quantity`, `Selling_Price`, `Gross_Merchandise_Value`, `Discount`, `Net_Revenue`, `Payment_Mode`

**Relationships** (all on `SKU`, with `myntra_product_catalog` as the central dimension):

```
myntra_orders_master   ─┐
myntra_summer_orders   ─┤
myntra_winter_orders   ─┼──(many : 1)──►  myntra_product_catalog  ◄──(1 : 1)──  myntra_web_catalog
myntra_festive_orders  ─┘
```

## 🔎 Key Numbers

| Metric | Value |
|---|---|
| Total orders | 180,000 |
| Total units sold | 449,852 |
| Total Net Revenue | ≈ 1.19 billion |
| Average selling price | ≈ 3,208 |
| Average discount | ≈ 1,406 |
| Date range | 1 Jan 2023 – 4 Dec 2025 |
| Top category by revenue | Kids Wear, followed by School Shoes and Face Wash |
| Top brand by revenue | Nike, followed by Puma and HRX |
| Top city by revenue | Indore (cities are very close: Rajkot, Bengaluru, Mumbai, Ahmedabad) |

> Figures are calculated from the data model in the `.pbix` file. Revenue is shown in the dataset's own currency units.

## 🛠️ Tools & Skills Used

- **Power BI Desktop** — report design, data modelling, visuals, slicers, page navigation
- **Power Query** — CSV import, header promotion, data-type conversion
- **Data modelling** — star-style schema using `SKU` relationships
- **Dashboard design** — custom background, themed colours, KPI cards

## 🚀 How to Open the Project

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download `Myntra_Dataset_Pr_2.pbix` from this repository.
3. Open the file in Power BI Desktop.
4. If prompted about missing data sources, go to **Home → Transform data → Data source settings** and point each CSV to its new location on your computer.
5. Click **Refresh** to reload the data.

## 📁 Repository Structure

```
├── Myntra_Dataset_Pr_2.pbix   # Power BI report
├── data/                      # Source CSV files (add here)
├── screenshots/               # Dashboard images (add here)
└── README.md
```

## 🖼️ Screenshots

| Page 1 — Data Analysis | Page 2 — Detailed Analysis |
|---|---|
| ![Page 1] <img width="1276" height="718" alt="Page 1" src="https://github.com/user-attachments/assets/a9b6c7ef-a9ba-4ce7-abfd-02a03e4b5571" />
 | ![Page 2] <img width="1271" height="718" alt="Page 2" src="https://github.com/user-attachments/assets/8f25b5ac-42f6-4755-bad1-c79fb06087c0" />
 |

## 🔮 Possible Improvements

- Add DAX measures for return rate, cancellation rate and average order value
- Add a date slicer / year-wise comparison
- Compare seasonal performance (summer vs winter vs festive)
- Analyse City Tier and Gender splits
- Publish to Power BI Service for a shareable live link

## 👩‍💻 Author

**Mohammad Taqi Panjwani**
Computer Engineering student, Government Engineering College, Bhavnagar


---

⭐ If you found this project useful, consider giving it a star!
