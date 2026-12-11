#  ELECTRIC VEHICLE POPULATION ANALYSIS DASHBOARD
#  Washington State (2026)
<img width="606" height="342" alt="Screenshot 2026-12-12 002512" src="https://github.com/user-attachments/assets/b40d7f15-ee83-4a3f-8dad-33dab8c070e7" />


## 📌 Project Overview

The **Electric Vehicle Population Analysis Dashboard** is a data analytics mini project focused on analyzing Electric Vehicle (EV) registrations in Washington State for the year 2026.

The project uses Microsoft Excel for data cleaning, preprocessing, transformation, and exploratory analysis, followed by Microsoft Power BI for data modeling, DAX calculations, and interactive dashboard development.

The main objective is to identify EV adoption patterns, understand vehicle preferences, analyze electric range categories, and explore the geographical distribution of electric vehicles across Washington State.

## 🎯 Project Objectives

- Analyze Electric Vehicle registrations in Washington State.
- Compare Battery Electric Vehicles (BEV) and Plug-in Hybrid Electric Vehicles (PHEV).
- Identify the most popular EV manufacturers and models.
- Analyze electric vehicle range categories.
- Identify counties and cities with the highest EV registrations.
- Understand EV distribution across electric utility providers.
- Develop an interactive dashboard for data-driven insights.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning and preprocessing |
| Excel Formulas | Data transformation and calculated fields |
| Pivot Tables | Exploratory data analysis |
| Power Query | Data transformation |
| Power BI Desktop | Data modeling and visualization |
| DAX | Measures and calculations |
| Power BI Bookmarks | Interactive dashboard navigation |

## 📂 Dataset Description

**Data Source:** Washington State Department of Licensing (DOL) – Electric Vehicle Population Data (Data.gov).

The analysis dataset contains **600 records and 11 selected columns**, filtered for Model Year 2026.

### Selected Dataset Columns

1. VIN (1-10)
2. County
3. City
4. State
5. Model Year
6. Make_Model
7. Electric Vehicle Type
8. Electric Range
9. Electric Range_Category
10. DOL Vehicle ID
11. Electric Utility

## 🧹 Data Preprocessing Using Excel

The raw dataset was cleaned and prepared using Microsoft Excel.

The following preprocessing steps were performed:

- Converted the raw dataset into an Excel table named `EV_DATASET`.
- Checked and removed duplicate registrations using DOL Vehicle ID.
- Identified missing values using Go To Special → Blanks.
- Standardized text formats for Make, Model, County, and City.
- Merged Make and Model into a new column named `Make_Model`.
- Assigned appropriate data types to all columns.
- Created calculated fields for electric range analysis.
- Categorized electric ranges into Zero Range, Low Range, Medium Range, and High Range.
- Applied conditional formatting to highlight range categories.
- Used filtering and sorting to explore vehicle types and ranges.
- Created six PivotTables to summarize vehicle registrations by manufacturer, vehicle type, model year, county, range category, and city.

**Final Dataset:** 600 records with 11 selected columns and no duplicate registrations.

## 📊 Power BI Dashboard Development

The cleaned Excel dataset was imported into Power BI Desktop for analysis and visualization.

### Dashboard Components

**1. KPI Cards**
- Total EV Vehicles: 600
- Total BEV Vehicles: 522
- Total PHEV Vehicles: 78
- Total Counties: 12
- Total Cities: 64

**2. Donut Chart – EV Type Distribution**

Displays the percentage distribution of BEV and PHEV registrations.

**3. Funnel Chart – Top 10 EV Models**

Identifies the most popular electric vehicle models based on registration counts.

**4. Clustered Column Chart – Electric Vehicles by Range Category**

Compares vehicle registrations across Zero Range, Low Range, Medium Range, and High Range categories.

**5. Horizontal Bar Chart – EVs by Electric Utility**

Displays the distribution of registered electric vehicles across utility providers.

**6. Map – EV Distribution by City**

Visualizes the geographical distribution of electric vehicles across Washington State.

**7. Treemap – EVs by County**

Highlights county-wise EV registrations, with larger tiles representing higher registration counts.

**8. Matrix Table – County-wise EV Summary**

Provides detailed registration counts for each county.

### Interactive Features

- County slicer
- Electric Vehicle Type slicer
- Make_Model slicer
- Clear All Slicers button
- Bookmark-based visual and matrix view navigation

These features allow users to explore the dashboard dynamically and analyze specific segments of the dataset.

## 🔍 Key Analytical Insights

| Analysis | Key Finding |
|---|---|
| Total EV Registrations | 600 vehicles |
| BEV Registrations | 522 (87%) |
| PHEV Registrations | 78 (13%) |
| Leading EV Model | Tesla Model Y – 259 |
| Leading County | King County – 435 |
| Leading City | Seattle – 109 |
| Leading Utility Group | Puget Sound Energy Inc / City of Tacoma – 310 |
| Average PHEV Electric Range | 40.14 miles |

### Major Findings

- **BEV Market Dominance:** Battery Electric Vehicles account for 87% of total registrations.
- **Popular EV Model:** Tesla Model Y leads the dataset with 259 registrations.
- **Geographical Concentration:** King County accounts for 72.50% of total EV registrations.
- **City-wise Adoption:** Seattle and Bellevue are the leading EV registration cities.
- **Utility Distribution:** The top four utility entries account for 95.67% of registrations.
- **PHEV Range Performance:** PHEVs have an average electric-only range of approximately 40.14 miles.

## 📈 Project Outcome

This project demonstrates how raw EV registration data can be transformed into meaningful business insights through Excel and Power BI.

The interactive dashboard helps users understand:
- EV adoption trends.
- Vehicle type preferences.
- Popular manufacturers and models.
- Electric range distribution.
- Geographical registration patterns.
- Electric utility distribution.

## 🏁 Conclusion

The Electric Vehicle Population Analysis Dashboard provides an interactive overview of 2026 electric vehicle registrations in Washington State.

By combining Excel data preprocessing, PivotTable analysis, Power BI data modeling, DAX calculations, and interactive visualizations, this project converts raw registration data into meaningful analytical insights.

It demonstrates practical data analytics skills, including data cleaning, transformation, exploratory analysis, dashboard development, and data storytelling.

---

### 👩‍💻 Project Information

**Project Name:** Electric Vehicle Population Analysis Dashboard

**Location:** Washington State, USA

**Year:** 2026

**Dataset Size:** 600 Records

**Tools Used:** Microsoft Excel and Power BI Desktop

**Project Type:** Data Analytics Mini Project
