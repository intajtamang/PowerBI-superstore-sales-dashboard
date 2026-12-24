# 📊 Superstore Sales Dashboard | Power BI

An interactive Power BI dashboard analysing **4 years of retail sales (2014–2017)** for a US superstore, to find sales trends, top products and loss-making products.

![Dashboard](Dashboard.png)

---

## 🎯 Business Questions
1. How are sales and profit performing overall?
2. Which months are the busiest, and are sales growing year on year?
3. Which product sub-categories make money, and which lose money?
4. How does performance change by year and region?

---

## 📈 Key Metrics (2014–2017)
| Total Sales | Total Profit | Profit Margin | Total Orders |
|---|---|---|---|
| **$2.30M** | **$286.4K** | **12.47%** | **5,009** |

---

## 🔍 Key Insights
- **Sales are growing:** 2017 was the strongest year (~$733K sales, 12.74% margin).
- **Strong seasonality:** sales peak in **September, November and December**. **November 2017** was the best month ever (~$118K). **January and February** are consistently the weakest months.
- **Top profit makers:** **Copiers, Phones and Accessories**.
- **Loss-making products:** **Tables** (≈ –$18K), **Bookcases** and **Supplies** lose money overall. **Machines** also made a loss in 2017.

## 💡 Recommendations
- Review **discounts and costs on Tables and Bookcases**, the main loss drivers.
- Plan **stock and marketing for Q4**, when demand peaks.
- Run **promotions in January–February** to lift the slowest months.

---

## 🛠️ What I Built
**Data model**
- Created a dedicated **Date table** with DAX and marked it as a date table
- Added Year, Quarter, Month and Weekday columns, sorted correctly with **Sort by Column**
- Built a **one-to-many relationship** between `Date[Date]` and `Sales[Order Date]`

**DAX measures**
```DAX
Date          = CALENDAR(DATE(YEAR(MIN(Sales[Order Date])),1,1), DATE(YEAR(MAX(Sales[Order Date])),12,31))
Total Sales   = SUM(Sales[Sales])
Total Profit  = SUM(Sales[Profit])
Profit Margin = DIVIDE([Total Profit], [Total Sales])
Total Orders  = DISTINCTCOUNT(Sales[Order ID])
```

**Report**
- 4 KPI cards
- Line chart: monthly sales trend, compared by year
- Bar chart: profit by sub-category, with **conditional formatting** (losses in red)
- **Year and Region slicers** for interactive filtering

---

## 🧰 Tools & Skills
Power BI Desktop · Power Query · Data Modelling · DAX · Data Visualisation · Conditional Formatting · Business Insights

## 📁 Files
| File | Description |
|---|---|
| `Superstore_Dashboard.pbix` | Power BI report file |
| `Dashboard.png` | Dashboard screenshot |

## ▶️ How to Use
1. Download `Superstore_Dashboard.pbix`
2. Open it in **Power BI Desktop** (free from the Microsoft Store)
3. Use the Year and Region buttons to explore the data

## 📂 Dataset
Superstore Sales dataset from Kaggle: PASTE-YOUR-KAGGLE-LINK-HERE

---

👤 **Intaj Tamang**, MSc Computer Science · London, UK
