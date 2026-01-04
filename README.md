# Airbnb Investment Analysis: Which City is Best for Investment?  
**New York • London • Paris**

![Airbnb Logo](https://via.placeholder.com/800x400?text=Airbnb+Investment+Analysis)  
*(Replace with a relevant banner image later)*

## Project Overview

This portfolio project analyzes Airbnb listing and calendar data for **New York**, **London**, and **Paris** to determine which city currently offers the most attractive opportunity for an Airbnb investment property.

Unlike basic comparisons, this analysis goes deeper by:
- Using actual booking availability from calendar data (not just the `availability_365` proxy)
- Estimating realistic occupancy and annual rental revenue
- Incorporating average property purchase prices in each city
- Evaluating rental performance against acquisition costs
- Discussing regulatory risks that impact real-world viability

**Key Question:** Considering both potential rental income and property purchase costs, which city offers the best balance for an Airbnb investor in 2025–2026?

**Data Sources:**
- Inside Airbnb (detailed listings + calendar files) – snapshots from late 2025
- External real estate data (sourced from reliable public sites)

**Tools Used:**
- Python (pandas, matplotlib, seaborn) in Jupyter Notebook
- Excel for final client-friendly summary and dashboards

## Repository Structure
airbnb-investment-analysis/
├── data/
│   ├── raw/
│   │   ├── new_york_listings.csv.gz
│   │   ├── new_york_calendar.csv.gz
│   │   ├── london_listings.csv.gz
│   │   ├── london_calendar.csv.gz
│   │   ├── paris_listings.csv.gz
│   │   └── paris_calendar.csv.gz
│   └── external/
│       └── property_prices.csv          # To be added later
├── notebooks/
│   └── Airbnb_Investment_Analysis.ipynb
├── outputs/
│   ├── excel_summary.xlsx
│   └── charts/                          # Exported images
├── images/                              # For README screenshots
└── README.md
text## Notebook Sections (Detailed Outline)

1. **Introduction & Project Goals**  
2. **Project Setup & Data Sources**  
3. **Loading the Listings Data**  
4. **Exploring the Calendar Data (The Challenge)**  
5. **Calculating True Occupancy from Calendar Files**  
6. **Data Cleaning & Standardization**  
7. **Feature Engineering (Revenue, Occupancy, etc.)**  
8. **Integrating Real Estate Purchase Prices**  
9. **Exploratory Data Analysis & Visualizations**  
10. **Investment Comparison & ROI Estimation**  
11. **Regulatory Risks Overview**  
12. **Final Recommendation**  
13. **Exporting Results to Excel**  
14. **Conclusion & Reflections**

## Final Deliverables

- Fully documented Jupyter Notebook (`.ipynb`) with clear Markdown explanations
- Clean Excel file (`excel_summary.xlsx`) containing:
  - Summary tables by city
  - Key metrics dashboard
  - Exported charts
- GitHub repository with professional README and structure


## Data Source

Raw listings and calendar data obtained from Inside Airbnb (late 2025 snapshots for New York and London).  
Full datasets not included in repo due to size — downloadable directly from:  
- http://insideairbnb.com/get-the-data/


---