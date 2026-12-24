# 🏥 Hospital Operations Analytics
### Patient Flow, Admissions & Healthcare Performance

## 📌 Project Overview

Hospital Operations Analytics is an end-to-end data analytics project designed to analyze hospital operations, patient flow, admission trends, procedure volumes, and organizational workload.

The project transforms raw healthcare data into meaningful insights using **Python, PostgreSQL, and Microsoft Power BI**, helping identify operational patterns and supporting data-driven healthcare decisions.

## 🎯 Project Objectives

- Analyze patient demographics and healthcare encounters.
- Understand monthly inpatient admission trends.
- Examine encounter class distribution.
- Calculate average inpatient length of stay.
- Identify frequently performed medical procedures.
- Analyze organization-level workload.
- Identify repeat patient visits.
- Develop an interactive Power BI dashboard.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data cleaning and EDA |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Data visualization |
| PostgreSQL | Database management and SQL analysis |
| SQL | Business insights and aggregations |
| Power BI | Interactive dashboard development |
| Excel/CSV | Raw data handling |

## 📂 Dataset Summary

The project uses five healthcare datasets:

| Dataset | Records |
|---|---:|
| Patients | 112 |
| Encounters | 7,548 |
| Organizations | 280 |
| Providers | 280 |
| Procedures | 19,245 |

## 🔍 Project Workflow

1. **Data Collection:** Imported five raw healthcare CSV datasets.
2. **Data Cleaning:** Handled missing values, checked duplicates, and converted date columns using Python.
3. **Exploratory Data Analysis:** Examined patient demographics, encounter categories, and admission duration.
4. **SQL Analysis:** Used PostgreSQL to perform joins, aggregations, filtering, and business analysis.
5. **Dashboard Development:** Created an interactive Power BI dashboard with KPIs, charts, and filters.
6. **Insights & Recommendations:** Identified operational patterns and proposed improvements.

## 📊 Key Performance Indicators (KPIs)

- Total Patients: **112**
- Total Encounters: **7,548**
- Total Procedures: **19,245**
- Inpatient Admissions: **148**
- Average Length of Stay: **4.67 Days**
- Repeat Patients: **112** (subject to validation)

## 📈 Key Business Insights

- Ambulatory encounters represent approximately 61.71% of total encounters.
- Wellness encounters account for approximately 18.57%.
- The 60+ age group represents the largest patient segment.
- Average inpatient stay is approximately 4.67 days.
- Renal dialysis is among the most frequently recorded procedures.
- Monthly admission trends show variations in hospital activity.
- Organization workload analysis highlights differences in encounter volumes.

## 📊 Power BI Dashboard

The interactive dashboard includes:

1. Monthly Admission Trends
2. Encounter Class Distribution
3. Patient Age Group Analysis
4. Top 10 Organization Workload
5. Top 10 Medical Procedures
6. Monthly Procedure Trends

**Interactive Features:**
- Admission Year slicer
- Month-based navigation
- Dynamic KPI cards
- Interactive charts and cross-filtering

## 💡 Strategic Recommendations

- Improve hospital capacity and admission planning.
- Monitor inpatient length of stay.
- Optimize resource allocation based on organization workload.
- Monitor frequently performed procedures.
- Improve patient flow and discharge coordination.
- Introduce additional KPIs such as Bed Occupancy Rate, Readmission Rate, and Average Waiting Time.

## ⚠️ Data Validation Notes

Some metrics require further validation before operational use, particularly gender classification, repeat-patient calculations, age-group visualizations, and organization workload rankings.

All dashboard metrics should be reconciled with the underlying SQL results.

## 🏁 Conclusion

This project demonstrates an end-to-end data analytics workflow, from raw healthcare data preparation to interactive reporting. It showcases practical skills in Python, SQL, PostgreSQL, data visualization, Power BI, KPI development, and business analysis.

The solution provides a foundation for improving healthcare reporting, operational monitoring, and data-driven decision-making.

---

**Developed using:** Python | PostgreSQL | SQL | Power BI

**Project Domain:** Healthcare Analytics

**Project Type:** End-to-End Data Analytics Project
