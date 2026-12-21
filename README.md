# ✈️ Travel Details & Tourist Behaviour Analytics Dashboard (Power BI)

An end-to-end data cleaning and interactive business intelligence dashboard built with **Power Query** and **Microsoft Power BI** to analyze travel patterns, destination popularity, seasonal trends, accommodation preferences, and traveler demographics.

---

## 📊 Dashboard Preview

![Travel Details & Tourist Behaviour Analytics](travel_dashboard_preview.png)

---

## 📁 Dataset Source & Attribution
- **Dataset:** [Traveler Trip Dataset](https://kaggle.com)
- **Author:** Srimathy Sivanessan (Kaggle)
- **Scope:** Detailed travel records covering trip durations, destinations, start/end dates, accommodation types, and traveler demographics (age, gender, nationality).

---

## 🎯 Project Objectives
- Track overall travel volume (`Total Trips`), average trip length (`Avg Duration`), average traveler age (`Avg Age`), and the most visited destination (`Top Destination`).
- Identify top-performing tourist cities and preferred accommodation types (`Hotel`, `Airbnb`, `Hostel`, `Resort`, `Villa`).
- Analyze monthly travel seasonality to pinpoint peak and off-peak travel periods.
- Segment travelers by generation (`Gen Z`, `Millennials`, `Gen X`) and gender (`Female` vs. `Male`).

---

## 🧹 Data Cleaning & Transformation (Power Query)
Before building the visualizations, several data preparation steps were executed in Power Query:
1. **Handling Missing Values & Trimming:** Removed incomplete/null entries and trimmed trailing whitespaces across text fields.
2. **Destination Standardization:** Standardized inconsistent destination formats (e.g., `"London"` vs. `"London, UK"`, `"Bali"` vs. `"Bali, Indonesia"`) into uniform `"City, Country"` strings across all 137 valid trips.
3. **Splitting Columns:** Split the standardized `Destination` column by delimiter into separate **`City`** and **`Country`** columns for granular filtering.
4. **Date Parsing:** Converted `Start date` and `End date` from US format (`MM/DD/YYYY`) into proper date types using *Change Type with Locale (`English - United States`)*.

---

## 📐 Data Modeling & DAX Formulas
Created a Calculated Column for generational segmentation and core DAX Measures for dynamic KPI tracking:

- **Calculated Column:**
  ```dax
  Age Group = 
  SWITCH(
      TRUE(),
      'Travel details dataset-selected-columns'[Traveler age] <= 26, "Gen Z (18-26)",
      'Travel details dataset-selected-columns'[Traveler age] <= 42, "Millennials (27-42)",
      "Gen X (43+)"
  )
  ```
- **Key Measures:**
  ```dax
  Total Trips = COUNT('Travel details dataset-selected-columns'[Trip ID])

  Avg Duration = AVERAGE('Travel details dataset-selected-columns'[Duration (days)])

  Avg Age = AVERAGE('Travel details dataset-selected-columns'[Traveler age])

  Top Destination = 
  CALCULATE(
      SELECTEDVALUE('Travel details dataset-selected-columns'[City]),
      TOPN(
          1,
          ALL('Travel details dataset-selected-columns'[City]),
          CALCULATE(COUNT('Travel details dataset-selected-columns'[Trip ID])),
          DESC
      )
  )
  ```

---

## 💡 Key Insights
- **Overall Travel Summary:** Across **137 analyzed trips**, the average vacation lasts **7.61 days**, with an average traveler age of **33.2 years**.
- **Top Destinations:** **Paris** leads as the #1 most visited city (**15 trips**), followed closely by **Sydney** (**13**), **Tokyo** (**13**), and **Bali** (**12**).
- **Accommodation Preferences:** **Hotels** remain the dominant choice (**60 trips**), followed by **Airbnb** (**30 trips**) and **Hostels** (**24 trips**), while Resorts and Villas account for smaller niche segments.
- **Peak Travel Season:** Travel activity peaks during the mid-to-late summer months (**August and September** with **17 trips** each, followed by **July** with **16 trips**), while dipping in February and December.
- **Traveler Demographics:** **Millennials (27–42)** make up the overwhelming majority of travelers (**61 Female**, **42 Male**), far outnumbering Gen Z (18–26) and Gen X (43+).

---

## 🛠️ Tools Used
- **Microsoft Power BI Desktop** (Data Modeling, DAX, Dark-Theme Dashboard Design)
- **Power Query (M)** (ETL, Data Standardization & Text Parsing)
