# pr.1..# Superstore Sales & Profitability Executive Dashboard (Power BI)

An interactive, multi-page **Power BI Executive Dashboard** built on the **Sample Superstore Sales** dataset (`~9,994` records). This project demonstrates end-to-end Business Intelligence workflows—from raw data cleaning and transformation in **Power Query Editor** to custom visual styling, multi-level filtering, and dynamic cross-filtering.

---

## Project Overview

- **Author:** Bhavesh Daulal Kumavat
- **Tool:** Microsoft Power BI Desktop
- **Dataset:** Sample Superstore Sales (`Sample - Superstore`)
- **Report Pages:**
  1. **Executive Overview:** High-level KPI summary, category revenue breakdown, regional profitability, and interactive slicers.
  2. **Order Details:** Granular transaction log displaying customer, segment, regional, and financial metrics.

---

## Key Features & Implemented Tasks

### 1. Data Preparation & Transformation (Power Query Editor)
- **Data Ingestion & Profiling:** Connected to the Excel data source (`Orders` sheet) and inspected column distribution, quality, and schema using Power Query profiling tools.
- **Data Cleaning & Standardization:**
  - Standardized column naming conventions and enforced accurate data types (`Currency/Decimal` for Sales & Profit, `Percentage` for Discount, `Whole Number` for Quantity, and `Date` for Order/Ship dates).
  - Removed null/blank records to ensure calculation integrity.
  - Filtered `Segment` to focus specifically on **Consumer** and **Corporate** business lines.
  - Split `Order ID` by delimiter to extract order prefixes/years and removed redundant columns (`Row ID`, `Country`) to optimize the data model.

### 2. Dashboard Architecture & Visuals
- **Executive KPI Cards (4 Cards):**
  - **Total Sales:** `$1.50M`
  - **Average Discount:** `15.62%` (`0.16`)
  - **Total Quantity:** `25K`
  - **Total Profit:** `$178.57K`
- **Data Visualizations:**
  - **Total Revenue by Product Category:** Horizontal clustered bar chart styled in brand crimson (`#CC0000`), sorted descending with data labels (`$0.36M` Furniture, `$0.29M` Office Supplies, `$0.21M` Technology).
  - **Total Profit by Region:** Horizontal clustered bar chart styled in corporate charcoal (`#4A4A4A`), ranked descending (`$66K` West, `$50K` East, `$38K` South, `$25K` Central).
  - **Detailed Order Table (`Order Details` Page):** Full-width structured transaction table displaying `Order ID`, `Ship Date`, `Customer Name`, `Segment`, `Region`, `Category`, `Sub Category`, `Sales`, `Quantity`, and `Profit`.

### 3. Multi-Level Filtering & Interactivity
- **On-Canvas Slicers:** Interactive dropdown slicers for **Region** and **Category**.
- **Filters Pane Rules:**
  - **Page-Level Filter:** Restricted `Ship Mode` to **Standard Class** and **Second Class**.
  - **Visual-Level Filter:** Applied a **Top 5 Sub-Categories by Sum of Sales** filter on the Category Revenue chart.
- **Cross-Filtering & Highlighting:** Configured custom visual interactions so selecting any category or region dynamically filters adjacent bar charts and updates KPI metrics in real time.

### 4. UI/UX & Corporate Styling
- **Canvas & Theme:** 16:9 widescreen executive layout with a cohesive corporate theme and subtle light-grey textured canvas (`#F5F5F5`).
- **Card Design:** Pure white visual containers (`#FFFFFF`) with rounded borders (`10 px`), soft drop shadows, red accent dividers (`#CC0000`), and clean typography (`28 pt` bold KPI callouts).

---

## Repository Contents

| File Name | Description |
| :--- | :--- |
| `BhaveshK_`CPED` | Complete Power BI Desktop report file with Power Query transformations and dashboards |
| `README.md` | Project documentation, methodology, and dashboard specifications |

---

## How to Use

1. Download `BhaveshK_`CPED` from this repository.
2. Open the file in **Microsoft Power BI Desktop**.
3. Use the **Region** and **Category** slicers on the **Executive Overview** page, or click any bar to cross-filter metrics.
4. Switch to the **Order Details** tab at the bottom to inspect individual order-level records.
