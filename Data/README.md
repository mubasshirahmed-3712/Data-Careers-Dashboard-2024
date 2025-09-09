# 📘 Data Folder – Background & Schema

This folder contains the **2024 Data Job Postings dataset**, which powers the dashboards in this project.  

The dataset was collected from **Google job postings** using a custom bot and enriched with additional processing for structured analysis.  

---

## 📂 Data Sources & Formats  

The dataset is provided in multiple formats for flexibility in analysis:  

- **`job_postings_flat.csv`** → A single flat file containing all job postings.  
- **`job_postings_monthly.xlsx`** → Excel file with job postings split into monthly sheets.  
- **`/monthly_files/`** → Individual monthly Excel files (Jan–Dec 2024).  
- **`/star_schema_files/`** → A dimensional model (star schema) optimized for BI reporting.  

> ⚠️ All files contain the **same underlying data**, only organized differently for convenience.  

---

## 📖 Data Dictionary  

| Column Name             | Description                                                                 | Type         | Source           |
|--------------------------|-----------------------------------------------------------------------------|--------------|------------------|
| `job_title_short`       | Cleaned/standardized job title using ML classification (10-class BERT model) | Calculated   | From `job_title` |
| `job_title`             | Full original job title as scraped                                          | Raw          | Scraped          |
| `job_location`          | Location string from job posting                                            | Raw          | Scraped          |
| `job_via`               | Platform where the job was posted (e.g., LinkedIn, Jobijoba)                | Raw          | Scraped          |
| `job_schedule_type`     | Type of schedule (Full-time, Part-time, Contract, etc.)                     | Raw          | Scraped          |
| `job_work_from_home`    | Indicates if the job is remote (`true`/`false`)                             | Boolean      | Parsed           |
| `search_location`       | Location used in the bot’s search queries                                   | Generated    | Bot logic        |
| `job_posted_date`       | Date & time when the job was posted                                         | Raw          | Scraped          |
| `job_no_degree_mention` | Indicates if posting mentions no degree required                            | Boolean      | Parsed           |
| `job_health_insurance`  | Indicates if posting mentions health insurance                              | Boolean      | Parsed           |
| `job_country`           | Country derived from job location                                           | Calculated   | Parsed           |
| `salary_rate`           | Whether salary is annual or hourly                                          | Raw          | Scraped          |
| `salary_year_avg`       | Average yearly salary (calculated from ranges if available)                 | Calculated   | Derived          |
| `salary_hour_avg`       | Average hourly salary (calculated from ranges if available)                 | Calculated   | Derived          |
| `company_name`          | Company name as listed in job posting                                       | Raw          | Scraped          |
| `job_skills`            | List of relevant skills extracted via NLP                                   | Parsed List  | PySpark + NLP    |
| `job_type_skills`       | Dictionary mapping skill types (e.g., cloud, libraries) to extracted skills | Parsed Dict  | NLP Extracted    |

---

## ⭐ Star Schema Overview  

For optimized BI reporting, a **star schema** version of the dataset is provided under `/star_schema_files/`.  

<img src="../Resources/images/Data_star_schema.png" alt="Star Schema Diagram">  

### Tables  
1. **`job_postings_fact`** → Core fact table (1 row = 1 job posting).  
2. **`company_dim`** → Company-level details.  
3. **`skills_dim`** → Unique skills with categorization.  
4. **`skills_job_dim`** → Bridge table mapping jobs ↔ skills.  

### Relationships  
- `job_postings_fact.company_id` → `company_dim.company_id`  
- `job_postings_fact.skill_id` → `skills_dim.skill_id`  
- `job_postings_fact.skill_id` → `skills_job_dim.skill_id`  

---

## 🔗 Data Credits  

- Data collected and curated via [datanerd.tech](https://datanerd.tech).  
- Powered by [Serpapi](https://serpapi.com/) for job scraping API support.  

> Special thanks to **Serpapi** for supporting this project. Use code *“datanerd”* for a discount on paid plans.  
