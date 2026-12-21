# 🏎️ Automotive Market & Performance Analytics Dashboard (Power BI)

An end-to-end data cleaning, ETL, and interactive business intelligence dashboard built with **Power Query** and **Microsoft Power BI** to analyze global car prices, engine performance, top speeds, acceleration records, and fuel type distributions across 1,213 vehicle models.

---

## 📊 Dashboard Preview

![Automotive Market & Performance Analytics](car_dashboard_preview.png)


---

## 📁 Dataset Source & Attribution
- **Dataset:** [Cars Datasets (2025)](https://kaggle.com)
- **Author:** Abdul Malik (Kaggle)
- **Scope:** 1,213 car models featuring manufacturer names, engine specifications, CC/battery capacity, horsepower, top speed, 0–100 km/h acceleration, prices (USD), fuel types, and seating capacity.

---

## 🎯 Project Objectives
- Track overall market metrics including total analyzed models (`1,213`), average vehicle price (`$137K`), top speed record (`500 km/h`), and fastest 0–100 km/h acceleration (`1.6 sec`).
- Identify the top 5 most expensive car models and the top 5 luxury/performance brands by average price and average horsepower.
- Analyze vehicle distribution across primary fuel technologies (`Petrol`, `Diesel`, `Electric`, `Hybrid`, `Plug-In Hybrid`).
- Enable dynamic filtering by `Brand/Company`, `Fuel Types`, and `Seats`.

---

## 🧹 Data Cleaning & Transformation (Power Query)
Extensive data wrangling was performed in Power Query to convert raw, mixed-string specifications into clean analytical fields:
1. **Header & Whitespace Standardization:** Promoted first row to headers and trimmed trailing spaces across brand and model names.
2. **Splitting Dual Specifications:** Split `CC/Battery Capacity` by delimiter (`/`) into separate `Engine_CC` and `Battery_kWh` columns, and extracted base prices from ranged strings (e.g., `$12,000-$15,000`).
3. **Unit Extraction & Type Conversion:** Stripped embedded text units (`hp`, `km/h`, `sec`, `Nm`), adjusted decimal scaling on `Performance(0 - 100 )KM/H`, and converted `Cars Prices` into US Currency (`$`) using *Change Type with Locale (`English - United States`)*.
4. **Outlier & Error Handling:** Replaced malformed/unrealistic values (such as `1 hp`, `1 Nm` torque, and `< 1.5 sec` acceleration entries) and type conversion errors with `null` so statistical averages remain accurate.
5. **Category Normalization:** Standardized casing in `Fuel Types` (`Capitalize Each Word`) and consolidated drivetrain tags (`Petrol/Awd` -> `Petrol`).

---

## 📐 DAX Measures
Created dynamic DAX measures to drive the KPI cards and visual rankings:

```dax
Total Models = COUNT('Cars Datasets 2025'[Cars Names])

Avg Car Price = AVERAGE('Cars Datasets 2025'[Cars Prices])

Max Top Speed = MAX('Cars Datasets 2025'[Total Speed]) & " km/h"

Fastest 0-100 = 
CALCULATE(
    MIN('Cars Datasets 2025'[Performance(0 - 100 )KM/H]),
    'Cars Datasets 2025'[Performance(0 - 100 )KM/H] > 1.5
) & " sec"
