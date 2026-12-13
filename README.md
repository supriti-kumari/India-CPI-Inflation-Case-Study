# India CPI Inflation Analysis (2013–2023)

## Project Overview
This project analyzes India's Consumer Price Index (CPI) dataset from **January 2013 to May 2023** across Rural, Urban, and Combined (`Rural+Urban`) sectors using **Microsoft Excel**. Acting from the perspective of a National Statistical Office (NSO) data analyst, the analysis examines category contributions, long-term year-over-year inflation trends, food price volatility, COVID-19 lockdown impacts, and fuel-to-transport price impacts.

## Problem Statement
Using historical CPI index data across 26 product/service sub-categories and the overall General Index, answer five core macroeconomic questions:
1. **Latest CPI Bucket Contribution (May 2023):** Group individual categories into broader buckets (Food, Apparels, Other Services) and determine each bucket's percentage contribution to the combined CPI basket.
2. **Annual YoY Inflation Trend (2017–2023):** Track Year-over-Year (YoY) inflation for the combined (`Rural+Urban`) General Index starting in 2017, identify the peak inflation year, and explain its macroeconomic drivers.
3. **12-Month Food Inflation Dynamics (May 2022 – May 2023):** Evaluate monthly trends in the Food bucket, identify the highest and lowest inflation months, and pinpoint the top individual food sub-category driver.
4. **COVID-19 Impact Analysis (Pre- vs. Post-March 2020):** Compare Month-over-Month (MoM) inflation rates before and after the March 2020 lockdown across Healthcare, Food, and essential services.
5. **Fuel & Transport Price Impact (Jan 2021 – May 2023):** Measure MoM price co-movement between energy/fuel (`Fuel and light`) and other CPI categories using correlation analysis (`CORREL`).

## Dataset Description
* **Source:** India Consumer Price Index (CPI) Case Study Dataset (Base Year 2012 = 100)
* **Coverage:** January 2013 – May 2023 (`372` records across `Rural`, `Urban`, and `Rural+Urban` sectors)
* **Columns:** `30` fields (`Sector`, `Year`, `Month`, 26 individual/group CPI categories, and `General index`)

## Tools & Excel Techniques Used
* **Data Cleaning:** `TRIM`, spell-checking/standardizing text labels, missing value (`"NA"`) handling via 3-month rolling visible averages (`SUBTOTAL`), and source-data preservation (`Raw_Data` vs. `Clean_Data`)
* **Lookup & Logical Functions:** `VLOOKUP` (for dynamic category-to-bucket mapping), `AVERAGE`, `SUM`, `MIN`, `MAX`
* **Statistical & Financial Metrics:** Year-over-Year (YoY) and Month-over-Month (MoM) percentage change formulas, `CORREL` (Pearson correlation coefficient)
* **Visualization & Presentation:** Pie charts, dual-axis line charts, horizontal bar charts, grouped comparison bar charts, custom row/column grouping, and executive takeaway callout boxes

## Data Cleaning Methodology
1. **Preserved Raw Data:** Kept `Raw_Data` untouched as the source archive and performed all transformations in `Clean_Data`.
2. **Standardized Text Entries:** Fixed trailing whitespace (`"November "` → `"November"`) and spelling typos (`"Marcrh"` → `"March"`) in the `Month` column.
3. **Handled Missing Values (`"NA"`):** Replaced `"NA"` entries in `Rural` `Housing` (structurally uncompiled in official NSO surveys) and April–May 2020 nationwide lockdown months using 3-month moving averages so time-series calculations remain continuous.

## Key Findings
* **May 2023 Category Contribution:** Across the three defined buckets for `Rural+Urban`, **Apparels** held the largest share (`34.07%`, avg index `184.40`), followed closely by **Other Services** (`33.15%`, `179.43`) and **Food** (`32.78%`, `177.45`).
* **Peak Annual Inflation Year:** Combined (`Rural+Urban`) YoY inflation peaked in **2022 at 6.62%** (up from `3.33%` in 2017 and `5.76%` in 2021), driven by global commodity shocks from the Russia–Ukraine conflict and post-pandemic supply-chain disruptions.
* **12-Month Food Inflation (May 2022 – May 2023):** The Food bucket average rose **+5.23 index points** (`172.22` to `177.45`). Monthly food inflation peaked in **June 2022 (`+1.03%` MoM)** and hit its lowest point in **February 2023 (`-0.59%` MoM)**. **Spices (`+33.10` pts)** and **Cereals (`+19.60` pts)** drove upward pressure, partially offset by drops in **Oils & Fats (`-32.40` pts)** and **Vegetables (`-13.90` pts)**.
* **COVID-19 Impact (Pre- vs. Post-March 2020):** Post-March 2020 average MoM inflation accelerated in **Transport & Communication (`0.46%` → `0.82%`)** and **Health (`0.37%` → `0.54%`)**, while **Food (`0.77%` → `0.52%`)** and **Housing (`0.39%` → `0.25%`)** moderated—keeping overall General Index MoM steady (`0.55%` vs. `0.50%`).
* **Fuel & Transport Correlation (2021–2023):** `Fuel and light` and `Transport and communication` MoM inflation showed a strong positive correlation (**`r = 0.66`**), peaking together in April 2022 (`+2.99%` and `+2.98%`), whereas direct short-term correlation with the General Index remained weak (**`r = 0.10`**) due to food-price swings.

## Workbook Structure
* `Problem_Statement` — Business context and analytical objectives
* `Raw_Data` — Unmodified NSO CPI dataset
* `Clean_Data` — Standardized and imputed analytical dataset
* `Buckets` — Category-to-bucket lookup mapping table
* `CPI Index` — Task 1: Latest month (May 2023) category contribution analysis
* `YOY Inflation` — Task 2: 2017–2023 annual YoY headline inflation trend
* `Food_inflation_comparison` — Task 3: 12-month food bucket and sub-category drivers
* `COVID_impact` — Task 4: Pre- vs. post-March 2020 pandemic inflation comparison
* `Oil_inflation_impact` — Task 5: 2021–2023 fuel and transport MoM correlation analysis

## Skills Demonstrated
* Data Cleaning & Missing Value Imputation
* Exploratory & Macroeconomic Time-Series Analysis (YoY & MoM Growth Rates)
* Lookup & Statistical Modeling in Excel (`VLOOKUP`, `CORREL`, `SUBTOTAL`)
* Executive Data Visualization & Insight Communication
