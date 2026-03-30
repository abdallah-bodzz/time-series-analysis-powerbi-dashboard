# 📈 Time Series Analysis Power BI Dashboard

A multi-page Power BI dashboard built as part of the **Time Series Analysis in Power BI** course on DataCamp. Covers time-based analytics across two real-world datasets — retail point-of-sale data (Superstore) and Microsoft (MSFT) financial data — using window functions, period-to-date calculations, period-over-period comparisons, and forecasting.

---

## 📁 Dashboard Pages

### 1. Shipping Delay by Region & Month
- Average ship delay ranked by region: **West (4.35)** > East (4.33) > Central (4.17) > **South (3.04)**
- South is the fastest-shipping region by a notable margin
- Monthly breakdown available via slicer (Jan–Dec)

### 2. Receivables Delay by Manufacturer
- Horizontal bar chart ranking manufacturers by average receivables delay
- Top delayed manufacturers: **Wasp, Socket, Clearsounds, Griffin, Rush**
- Useful for identifying supply chain or billing bottlenecks at the vendor level

### 3. Total Quantity by Month-Year & Promo
- Stacked breakdown of quantity sold by product category and promotion status
- Sample snapshot (Nov 2020): Binders (288), Paper (256), Furnishings (179), Phones (175)
- Slicers: category (Accessories → Chairs) and month-year (2017–2020)

### 4. Regional Sales Summary + Rolling Metrics
- Region-level table: Total Sales vs. 2020 YTD Sales

| Region | Total Sales | 2020 YTD Sales |
|---|---|---|
| West | $571,239 | $95,910 |
| East | $515,262 | $49,563 |
| Central | $422,611 | $68,469 |
| South | $311,784 | $42,968 |

- **1 Month Average Sales** line chart by segment (Consumer, Corporate, Home Office) — 2017 to 2020
- **6 Month Rolling Total Quantity** by category (Furniture, Office Supplies, Technology) — Jan to Jun 2020, peaking at **4,396 units**

### 5. YoY Discount Delta & Customer Ranking
- Waterfall chart: **2019 YoY Discount Delta** by category and year
  - Furniture saw heavy discount decreases in 2018–2019 (down to ~-43%)
  - Technology showing slight discount increase in 2020
  - Office Supplies relatively stable
- Customer rank change leaderboard (top customers by rank improvement):

| Customer | Rank Change |
|---|---|
| Tamara Chand | 693 |
| Bill Shonely | 689 |
| Karen Daniels | 685 |
| Jonathan Doherty | 684 |
| Rick Huthwaite | 683 |

### 6. Regional Sales Detail — YoY YTD Change by Segment

| Region / Segment | Total Sales | 2020 YTD | YoY Change |
|---|---|---|---|
| West – Home Office | $136,722 | $56,591 | **+49.14%** |
| East – Home Office | $127,464 | $52,873 | **+57.96%** |
| Central – Home Office | $91,213 | $30,452 | **+52.20%** |
| South – Corporate | $121,886 | $42,399 | **+58.83%** |
| Central – Corporate | $157,996 | $48,300 | **-20.45%** ⚠️ |

- Home Office segment showing the strongest YoY growth across all regions in 2020
- Central Corporate is the only segment with a negative YoY change

### 7. 1 Month Average Sales (2018–2020)
- Segment-level line chart zoomed into 2018–2020
- Consumer consistently leads; Home Office and Corporate closely track each other
- Notable spike in early 2017 (Consumer) visible in the broader view

### 8. 6 Month Rolling Quantity — Full Year 2020
- Extended view: Jan to Nov 2020, peaking at **8,080 units**
- Technology dominates the rolling total, followed by Office Supplies, then Furniture
- Steady cumulative growth throughout the year

### 9. YoY Discount Delta — Isolated View
- Clean waterfall view of discount changes across Furniture, Office Supplies, and Technology
- Confirms Furniture's steep discount reduction trend (2018–2019)
- Technology shows a modest recovery in discount levels by 2020

### 10. Customer Rank Leaderboard (Extended)
- Full scrollable table of customers ranked by rank change score
- Top-ranked: Tamara Chand (693), Bill Shonely (689), Karen Daniels (685)

---

## 🛠️ Tools & Techniques Used

| Area | Details |
|---|---|
| **Tool** | Microsoft Power BI Desktop |
| **Dataset 1** | Superstore PoS data (retail sales, 2017–2020) |
| **Dataset 2** | Microsoft MSFT financial time series |
| **DAX Concepts** | Rolling window totals, period-to-date (YTD), period-over-period (YoY), moving averages, rank change |
| **Visuals** | Line charts, waterfall charts, matrix tables, area charts, bar charts |
| **Forecasting** | Built-in Power BI forecasting + DAX-based forecast algorithms |
| **Course** | [Time Series Analysis in Power BI — DataCamp](https://www.datacamp.com/courses/time-series-analysis-in-power-bi) |

---

## 💡 Key Takeaways

- **Home Office** was the fastest-growing segment in 2020 across every region — likely a COVID-era signal
- **South** has the best shipping performance; **West** has the highest total sales
- **Furniture discounts** were heavily cut in 2018–2019, which may explain stagnant category growth
- Rolling window DAX measures (1-month avg, 6-month rolling total) reveal trends invisible in snapshot views
- Customer rank change scores give a dynamic view of loyalty/engagement shifts over time

---

## 📂 Repository Structure

```
├── Time_Series_Analysis_Dashboard.pbix
├── Time_Series_Analysis_Dashboard.pdf
├── README.md
└── screenshots/
└── datasets/
```

---

## 🚀 How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Clone this repo
3. Open `Time_Series_Analysis_Dashboard.pbix`
4. Use the date slicers and segment filters to explore each page interactively