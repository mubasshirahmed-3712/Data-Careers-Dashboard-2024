# 🌍 Data Careers Dashboard: Insights into the 2024 Job Market

A **Power BI Portfolio Project** exploring the 2024 data job market through interactive dashboards.  
This project transforms raw job posting data into **actionable career insights** for job seekers, job transitioners, and professionals planning their next move.  

---

## 📌 Project Overview  
The data job market is vast and constantly evolving — job postings vary across locations, salaries, skills, and roles. This project consolidates that scattered information into an **end-to-end analytics solution**:  

1. **Data Collection & Preparation**  
   - Job postings scraped from Google (via a custom bot & SerpAPI).  
   - Multiple formats: **flat file**, **monthly breakdown**, and **star schema**.  
   - Cleaned, shaped, and transformed with **Power Query**.  

2. **Data Modeling**  
   - Transition from flat file to **star schema** (fact & dimension tables).  
   - Relationships defined for efficient, scalable reporting.  
   - Dataset includes job titles, salaries, skills, company info, and locations.  

3. **Dashboard Development**  
   - **Version 1 (V1):** Multi-page exploration (summary + drill-through).  
   - **Version 2 (V2):** Optimized single-page design (faster insights, advanced DAX, star schema).  

---

## 📂 Repository Structure  

```
Power_BI_Dashboards-main/
├─ Data/                # Dataset files (flat, monthly, star schema) + Data Dictionary
├─ Data_jobs_v1/        # Version 1: Multi-page Dashboard
├─ Data_jobs_v2/        # Version 2: Optimized Single-page Dashboard
├─ Resources/images/    # Schema diagrams, screenshots, GIF demos
└─ README.md            # Root portfolio README (this file)
```

---

## 📊 Featured Dashboards  

### 📉 Data Jobs Dashboard (V1 – Multi-Page Exploration)  
[![V1 Dashboard Demo](Resources/images/Project1_Dashboard_Overview.gif)](./Data_jobs_v1/README.md)  

- **2 Pages:**  
  - **Page 1:** High-level market summary (job counts, median salary, top roles).  
  - **Page 2:** Drill-through per job title (salary ranges, WFH stats, hiring platforms, global map).  
- **Key Skills:**  
  - Power Query ETL, implicit measures, slicers, drill-through, bookmarks.  
  - Core charts, map visuals, KPI cards.  

👉 [View Full V1 Project Details](./Data_jobs_v1/README.md)  

---

### 📊 Data Jobs Dashboard 2.0 (V2 – Optimized Single Page)  
[![V2 Dashboard Demo](Resources/images/Project2_Dashboard_Overview.gif)](./Data_jobs_v2/README.md)  

- **1 Page:** A concise “mission control” for job seekers.  
  - KPIs: Job Count, Median Salaries, Skills per Job.  
  - Salary comparisons by job title.  
  - Skill popularity by frequency and share.  
- **Key Skills:**  
  - Star schema modeling, explicit DAX measures, parameters & what-if analysis.  
  - Advanced dashboard design & performance optimization.  

👉 [View Full V2 Project Details](./Data_jobs_v2/README.md)  

---

## 🔄 V1 vs V2: Evolution of the Dashboard  

| Feature                | V1: Multi-Page Exploration         | V2: Optimized Single Page          |
|-------------------------|------------------------------------|------------------------------------|
| **Layout**             | 2 pages (summary + drill-through) | Single-page, focused UX            |
| **Modeling**           | Flat model with basic relations   | Star schema for efficiency         |
| **Measures**           | Mostly implicit                   | Explicit DAX with CALCULATE, etc.  |
| **UX Features**        | Slicers, bookmarks, drill-through | Advanced slicers, dynamic params   |
| **Focus**              | Broad exploration                 | Critical insights at a glance       |
| **Performance**        | Moderate                         | Optimized & faster                  |

---

## 📘 Dataset  

- Source: Scraped job postings via **Google + SerpAPI**.  
- Scope: Data-related roles across 2024 (global).  
- Key fields: Job title, salary, skills, company, location, remote/work type.  
- **Data Dictionary & Star Schema:** [View Here](./Data/README.md)  

---

## 🎯 Key Learnings  

- Transitioning from **implicit to explicit measures** for robust calculations.  
- Designing for **user experience (UX)**: moving from exploration → decision-focused insights.  
- Applying **data modeling best practices** (Star Schema).  
- Leveraging **advanced Power BI features**: DAX, parameters, drill-through, bookmarks.  
- Iterative improvement: refining dashboards to balance detail with clarity.  

---

## 🚀 Next Steps  

- Add **row-level security (RLS)** for user-based views.  
- Explore **Power BI + Power Automate** integration for job alerts.  
- Extend analysis with **time-series trends** (multi-year comparisons).  

---

## 📂 Project Files  

- 📁 [Data (raw & modeled)](./Data)  
- 📊 [Dashboard V1](./Data_jobs_v1)  
- 📊 [Dashboard V2](./Data_jobs_v2)  

---

✨ This project demonstrates how **end-to-end BI workflows** — from raw data to optimized dashboards — can create **real-world impact** for job seekers navigating the data careers landscape.  

---

🔗 **Download Project Files (GitHub Repo):**  
[👉 data-careers-dashboard-2024](https://github.com/mubasshirahmed-3712/Data-Careers-Dashboard-2024)  
