# Olist Brazilian E-Commerce — Data Analytics Final Project

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?logo=powerbi&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-Story-E97627?logo=tableau&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-Power%20Query-217346?logo=microsoftexcel&logoColor=white)

An end-to-end analysis of the **Olist Brazilian e-commerce marketplace** — 9 linked tables, ~96,000 orders, and two years (2016–2018) of marketplace activity — explored through three parallel tracks: a Python statistical deep-dive, an interactive Tableau story, and a Power BI executive report, tied together in a final stakeholder presentation.

## Contents

- [Repository Contents](#repository-contents)
- [Dataset](#dataset)
- [Tech Stack](#tech-stack)
- [Analysis Workflow](#analysis-workflow)
- [Key Insights](#key-insights)
- [Running the Notebook Locally](#running-the-notebook-locally)
- [Notes and Caveats](#notes-and-caveats)
- [Contributors](#contributors)

## Repository Contents

| File | Type | Description |
|---|---|---|
| [`E_commerce Final.ipynb`](./E_commerce%20Final.ipynb) | Jupyter Notebook | Python statistical deep-dive — cleaning checks, descriptive stats, outlier detection, correlation analysis, time-series forecasting, and NLP on review text |
| [`Olist_Data_Dictionary.xlsx`](./Olist_Data_Dictionary.xlsx) | Excel | Full data dictionary for the 9 cleaned tables — columns, types, keys, nullability, and observed value ranges |
| [`Olist_Ecommerce_Final_Presentation.pptx`](./Olist_Ecommerce_Final_Presentation.pptx) | PowerPoint | 13-slide summary of the full analysis and recommendations |
| [`PBI Final.pbix`](./PBI%20Final.pbix) | Power BI | 5-page interactive report |
| [`final nti tableau (1).twbx`](./final%20nti%20tableau%20%281%29.twbx) | Tableau Packaged Workbook | 4-dashboard guided story built on 14 worksheets |
| `README.md` | Markdown | This file |

> The raw/cleaned CSV source files are **not** included in this repo — see [Running the Notebook Locally](#running-the-notebook-locally).

## Dataset

Source: the public **Olist Brazilian E-Commerce** dataset — 9 relational tables covering orders, payments, reviews, customers, products, sellers, and geolocation. Each table was de-duplicated and type-corrected in **Excel Power Query**, then exported as a `*_cleaned.csv` extract, which is what the notebook, Tableau, and Power BI all build on.

| Table | Rows | What it represents |
|---|---:|---|
| Orders | 96,461 | One row per order — the operational hub; links customers, delivery dates, and status |
| Order_Items | 112,650 | One row per item within an order; carries price and freight |
| Order_Payments | 103,886 | One row per payment transaction (an order can have several, e.g. split/installment payments) |
| Order_Reviews | 98,410 | One row per customer review left after an order |
| Customers | 99,441 | One row per order-customer record — `customer_unique_id` identifies the underlying person |
| Products | 32,340 | One row per product listed, with category and physical dimensions |
| Sellers | 3,095 | One row per marketplace seller and home location |
| Product_Category_Translation | 71 | Portuguese → English category name mapping |
| Geolocation | 1,000,163 | Brazilian zip-code prefixes mapped to lat/lng and city/state |

**How the tables connect:**

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : "customer_id"
    ORDERS ||--o{ ORDER_ITEMS : "order_id"
    ORDERS ||--o{ ORDER_PAYMENTS : "order_id"
    ORDERS ||--o{ ORDER_REVIEWS : "order_id"
    PRODUCTS ||--o{ ORDER_ITEMS : "product_id"
    SELLERS ||--o{ ORDER_ITEMS : "seller_id"
    PRODUCT_CATEGORY_TRANSLATION ||--o{ PRODUCTS : "category_name"
    GEOLOCATION ||--o{ CUSTOMERS : "zip_prefix"
    GEOLOCATION ||--o{ SELLERS : "zip_prefix"
```

Full column-level definitions (types, keys, nullability, observed ranges) live in `Olist_Data_Dictionary.xlsx`.

## Tech Stack

- **Excel (Power Query)** — source cleaning, de-duplication, and type correction
- **Python** — `pandas`, `matplotlib`, `seaborn`, `wordcloud`, `nltk`, `statsmodels`
- **Tableau Desktop** — guided story with 4 dashboards / 14 worksheets (open with Tableau Desktop or the free Tableau Reader)
- **Power BI Desktop** — 5-page interactive report
- **PowerPoint** — final stakeholder presentation

## Analysis Workflow

### 1. Python deep-dive (`E_commerce Final.ipynb`)
1. Load the 8 cleaned CSVs and parse order timestamp columns as dates
2. Merge `Order_Items → Orders → Products → Customers → Product_Category_Translation` into one working table
3. Check and quantify null values
4. Descriptive statistics on price, freight, and product weight
5. Outlier detection via IQR / boxplots (log-scaled)
6. Correlation analysis between price, freight, and product dimensions → heatmap
7. Monthly sales time-series forecast (Holt's Exponential Smoothing, 2017–mid-2018 → 3-month forecast)
8. NLP on Portuguese review text: word clouds and top-word frequency by sentiment (negative / neutral / positive, split on `review_score`)

### 2. Tableau story (`final nti tableau (1).twbx`)
A 4-part guided story built on 14 worksheets:

| Dashboard | Purpose |
|---|---|
| Executive Overview | Quick overview of overall sales, orders, customers, and delivery performance |
| Sales & Customer Insights | Top-performing product categories and purchasing patterns |
| Operations & Satisfaction | Delivery performance and customer satisfaction across states and delivery status |
| Key Findings & Recommendations | Summary of the most important business findings |

### 3. Power BI report (`PBI Final.pbix`)
5 report pages: **Executive Dashboard**, **Sales & Product Performance**, **Sellers & Logistics Performance**, **Product & Order Details**, and a supporting **Sales Tooltip** page.

### 4. Presentation (`Olist_Ecommerce_Final_Presentation.pptx`)
13 slides walking through the project overview, executive snapshot, sales & customer insights, operations & satisfaction, the Python statistical deep-dive, review analysis, and final recommendations.

## Key Insights

**Sales**
- **$13.59M** total sales across all order items, from **98,666** order-item-level orders and **96,096** unique customers
- **Health & Beauty** is the #1 category by revenue (**$1.26M**), followed by Watches & Gifts and Bed, Bath & Table — together the top 3 revenue drivers

**Customers**
- **97.0%** of buyers purchase only once — only 3.08% place a second order, making **retention** a bigger untapped lever than acquisition
- Credit card is used in roughly **3 of every 4** transactions, likely driven by installment flexibility

**Operations & delivery**
- **91.9%** of orders arrive on time (88,635) vs. **8.1%** late (7,826)
- Late delivery nearly halves satisfaction: average review score drops from **4.30 → 2.56**
- Delivery lags most in the North/Northeast — up to **29 days in Roraima**, more than double the 12.5-day platform average

**Statistical deep-dive**
- Price, freight, and weight are all strongly right-skewed — mean sits well above median in every case (e.g. price **$120.65 mean vs. $74.99 median**) — so median is the more representative figure for typical customer behavior
- **Product weight** is the strongest driver of freight cost (**r = 0.61**), ahead of price (r = 0.41); physical dimensions individually matter much less
- Monthly sales (Holt's Exponential Smoothing, 2017–mid-2018) show a strong 2017 ramp peaking around Nov 2017, then a **plateau through 2018** — the 3-month forecast projects stable sales of **~$913K–$931K/month**, consistent with a maturing platform rather than continued growth

**Reviews**
- Average review score: **4.09 / 5**, with 77% of all 98,410 reviews rated 4–5 stars
- 1-star reviews (11.5%) still outnumber 2-star — a polarized minority closely tied to delivery delays

## Running the Notebook Locally

The repo ships the notebook but not the underlying data. To rerun `E_commerce Final.ipynb`:

1. Get the cleaned Olist CSVs and place them alongside the notebook (or update the paths), named exactly as the notebook expects:
   `Orders_cleaned.csv`, `Order_Items_cleaned.csv`, `Order_Payments_cleaned.csv`, `Orders_reviews_cleaned.csv`, `Customers_cleaned.csv`, `Products_cleaned.csv`, `Product_Category_Translation_cleaned.csv`, `Geolocation_cleaned.csv`
2. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn wordcloud nltk statsmodels
   ```
3. Download the NLTK Portuguese stopwords corpus once (used in the NLP section):
   ```python
   import nltk
   nltk.download('stopwords')
   ```
4. Run the notebook top to bottom.

## Notes and Caveats

- `Customers.customer_id` is unique **per order**, not per person — join on `customer_unique_id` for repeat-customer analysis
- Order counts are reported two ways: **96,461** distinct orders in `Orders`, vs. **98,666** distinct `order_id`s in `Order_Items` (the item-level count used as the "Orders Placed" KPI in the dashboards)
- **32,951** distinct products appear in `Order_Items` vs. **32,340** rows in `Products` — a small number of ordered products have no matching product record
- The Python notebook works from 8 of the 9 cleaned tables — `Sellers` isn't loaded in the notebook, but is used directly in the Tableau and Power BI deliverables
- `product_name_lenght` / `product_description_lenght` keep the source dataset's original spelling

## Contributors

- [@MoustafaMo7amedMa7moud](https://github.com/MoustafaMo7amedMa7moud)
- [@Nour-Ahmed7](https://github.com/Nour-Ahmed7)
