# E-Commerce Supply Chain & SLA Control Tower (Olist Brazil)

An end-to-end **supply chain analytics and SLA monitoring solution** built with **MySQL (`olist_sla_db`)** and **Power BI Desktop** on the Olist Brazilian E-Commerce dataset. Designed as a two-page executive control tower to isolate delivery bottlenecks, separate seller handover delays from carrier transit delays, and pinpoint high-volume interstate routes driving late deliveries and poor customer reviews.

---

## Executive Summary

Across **96,455 delivered orders** spanning **429 active interstate shipping routes**, Olist maintains an overall **91.89% on-time delivery rate** (**8.1% late**; **7,819 late orders**). However, delivery reliability is heavily skewed by geography:

* **Carrier transit—not seller handover—drives regional SLA failures.** Seller handover remains tightly clustered around **2.8–3.2 days** nationwide, while carrier transit balloons from a **9.3-day** national average to **16.3–21.1 days** in North/Northeast states.
* **Worst-performing destination states:** Alagoas (**AL**, **23.9% late**), Maranhão (**MA**, **19.7% late**), Piauí (**PI**, **16.0% late**), Ceará (**CE**, **15.3% late**), Sergipe (**SE**, **15.2% late**), and Bahia (**BA**, **14.0% late**).
* **Highest-risk high-volume corridors (>100 orders):** `SP → AL` (**26.2% late**), `MA → SP` (**23.0% late**), and `SP → MA` (**21.3% late**).
* **Customer satisfaction impact:** Late orders average **9.56 days past SLA**, contributing to an **11.52% one-star review rate** and dragging state-level review scores down to **3.83–3.99** (vs. **4.09** overall).

---

## Dashboard Architecture

### Page 1: SLA Control Tower
High-level executive overview tracking order volume, **On-Time Rate % (`91.89%`)**, **Late Orders (`7,819`)**, **Avg Delay Days (`9.56 days`)**, **One-Star Review % (`11.52%`)**, and product category SLA performance.

### Page 2: Geospatial & Route Bottlenecks
Interactive regional drill-down with **Date Range**, **Customer State**, and **Category** slicers:
* **5 Executive KPI Cards:** Total Orders (`96,455`), Active Routes (`429`), Late Orders (`7,819`), Avg Carrier Transit Days (`9.3 days`), and Worst State Late % (`23.93%`).
* **Custom Brazil Shape Map (TopoJSON):** Local custom-rendered choropleth of Brazil (`Late Rate %` by Customer State) avoiding external Azure/Bing geocoding ambiguities.
* **Top 10 Worst Shipping Routes (>100 Orders):** Bar chart ranking high-volume problem lanes without small-sample distortion.
* **Seller State × Customer State Matrix Heatmap:** Cross-corridor late-rate grid filtered to routes with **≥ 20 orders**.
* **State Delivery Performance Summary:** Ranked operational table decomposing `Orders`, `Late %`, `Handover (d)`, `Transit (d)`, and `Avg Review Score`.

> ![Page 1 - SLA Control Tower]<img width="962" height="541" alt="image" src="https://github.com/user-attachments/assets/1e6bdebd-791c-4767-a789-e50825b8f01d" />

> ![Page 2 - Geospatial & Routes]<img width="971" height="547" alt="image" src="https://github.com/user-attachments/assets/48342248-0076-4a52-bfea-0ca4cb5d5e2b" />

> ```

---

## Key State-Level Findings

| State | Orders | Late Rate % | Avg Seller Handover | Avg Carrier Transit | Avg Review Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **AL (Alagoas)** | 397 | **23.9%** | 3.0 days | **21.1 days** | 3.85 |
| **MA (Maranhão)** | 716 | **19.7%** | 3.0 days | **18.0 days** | 3.83 |
| **PI (Piauí)** | 476 | **16.0%** | 2.8 days | 16.3 days | 3.99 |
| **CE (Ceará)** | 1,278 | **15.3%** | 2.9 days | 17.9 days | 3.94 |
| **SE (Sergipe)** | 335 | **15.2%** | 3.2 days | 17.9 days | 3.91 |
| **BA (Bahia)** | 3,256 | **14.0%** | 2.8 days | 16.5 days | 3.93 |
| **Overall Network** | **96,455** | **8.1%** | **2.8 days** | **9.3 days** | **4.09** |

---

## Data Modeling & Engineering Decisions

* **Database & Schema:** Built on a star-like schema in MySQL (`olist_sla_db`) comprising `fact_orders`, `fact_order_items`, `dim_customers`, `dim_sellers`, `dim_products`, and `dim_geo`.
* **Resolving `RELATED()` Context Boundaries:** Because `dim_sellers` links to `fact_order_items` rather than `fact_orders`, the `Shipping Route` calculated column was engineered at the `fact_order_items` grain:
  ```dax
  Shipping Route =
  RELATED('olist_sla_db dim_sellers'[seller_state]) & " → " & RELATED('olist_sla_db dim_customers'[customer_state])
  ```
* **Eliminating Small-Sample Noise:** Applying raw `Top N` filters alongside order-volume thresholds in Power BI evaluates sequentially and can drop all results when tiny 1-order routes hit `100%` late rates. Dedicated threshold-gated DAX measures were built instead:
  ```dax
  Late Rate % (100+ Orders) =
  IF([Total Orders] >= 100, [Late Rate %], BLANK())

  Late Rate % (20+ Orders) =
  IF([Total Orders] >= 20, [Late Rate %], BLANK())
  ```
* **Active Routes Metric:**
  ```dax
  Active Routes = DISTINCTCOUNT('olist_sla_db fact_order_items'[Shipping Route])
  ```

---

## Strategic Recommendations

1. **Renegotiate & Diversify Northeast Carrier Lanes:** Prioritize regional 3PL partnerships or dedicated air/linehaul hubs for `SP → AL`, `SP → MA`, and `SP → BA`—the three highest-impact lanes driving late volume.
2. **Dynamic Delivery Promise Buffers:** Update checkout ETA algorithms for `AL`, `MA`, `PI`, `CE`, `SE`, and `BA` to reflect actual 16–21 day carrier transit times instead of uniform national estimates. Setting accurate expectations directly reduces **11.52%** one-star review exposure.
3. **Regional Fulfillment Positioning:** Incentivize high-volume São Paulo (`SP`) sellers to forward-deploy top-selling SKUs into Northeast micro-fulfillment centers to cut long-haul transit exposure in half.

---

## Tools & Tech Stack
* **Database:** MySQL Server (`olist_sla_db`)
* **BI & Visualization:** Power BI Desktop, DAX, Custom TopoJSON Shape Map
* **Design System:** Dark Slate Blue (`#1E293B`), Teal (`#0D9488`), Coral Red (`#EF4444`), Amber (`#FCD34D`)

---

## How to Run Locally
1. Clone this repository:
   ```powershell
   git clone [https://github.com/Abhisek963/E-Commerece-.git](https://github.com/Abhisek963/E-Commerece-.git)
   ```
2. Open the `.pbix` file in **Power BI Desktop**.
3. If your local MySQL credentials differ, update them under **Transform data → Data source settings**.

---

**Author:** Abhisek Singh (Abhi) · B.Tech CSE (4th Year)
