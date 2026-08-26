# GDP per Capita Analysis (2000–2025)

## 📊 Project Overview
This project analyzes GDP per capita trends across **244 countries** from **2000 to 2025** using data from the **World Bank World Development Indicators (WDI)**.  
The goal was to clean the data, explore trends, identify top-performing economies, and present insights through an interactive Power BI dashboard.

**Project Type:** Data Analysis & Visualization  
**Internship:** AnalystLab Africa Data Analytics Internship  
**Week:** Week 8 (Capstone Project)


## 📁 Dataset
- **Source:** World Bank World Development Indicators (WDI)
- **Indicator:** GDP per capita (constant 2015 US$)
- **Time Period:** 2000–2025
- **Countries:** 244 countries and regions
- **Key Columns:** Country Name, Country Code, Indicator Name, Indicator Code, Year, GDP


## 🛠️ Tools Used
- **Python (Pandas)** – Data cleaning and transformation
- **Power BI** – Dashboard creation and visualization
- **Jupyter Notebook** – Data exploration and cleaning process


## 🔍 Data Cleaning Process
| Step | Action |
|------|--------|
| 1 | Loaded the dataset and explored its structure |
| 2 | Filtered to GDP per capita indicator |
| 3 | Filtered data to years 2000–2025 |
| 4 | Removed countries with more than 4 missing values |
| 5 | Checked and confirmed no duplicate rows |
| 6 | Verified data types |
| 7 | Transformed data from wide to long format |

Final dataset: **244 countries**, **26 years** (2000–2025)


## 📊 Dashboard Features
- **KPIs:** Average GDP, Highest GDP, Lowest GDP, Total Countries
- **Line Chart:** GDP trends over time for top countries
- **Bar Charts:** Top 10 countries by GDP (2025)
- **Donut Chart:** GDP distribution by country
- **Table:** GDP per country (2025)


## 🔑 Key Insights
| Insight | Detail |
|---------|--------|
| Average GDP | **13.95K** |
| Highest GDP | **247.17K** |
| Lowest GDP | **233.03** |
| Top Country (2025) | **Ireland** |
| GDP Growth | Most countries show consistent upward trends from 2000 to 2025 |
| Wealth Disparity | A small number of countries (Ireland, Luxembourg, Switzerland) dominate GDP per capita |


## 💡 Recommendations
- **Invest in high-growth economies** – Countries like Ireland and Singapore show strong growth
- **Address regional disparities** – Targeted policies to support lower-income regions
- **Monitor outlier economies** – Small high-GDP countries can serve as benchmarks
- **Use data dashboards for decision-making** – Interactive dashboards help policymakers and investors


## 📂 Repository Contents
- `GDP_Analysis_Capstone_Project.ipynb` – Jupyter Notebook 
- `gdp_final_cleaned.xls` – Cleaned dataset
- `Power BI GDP dashboard week 8.pbix` – Power BI dashboard file


*This project was completed as part of the AnalystLab Africa Data Analytics Internship Program.*
