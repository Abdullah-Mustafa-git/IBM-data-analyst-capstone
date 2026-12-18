<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2415,50:2f5d34,100:7fae6b&height=160&section=header&text=Developer%20Technology%20Trends&fontColor=ffffff&fontSize=38&fontAlignY=40&desc=Stack%20Overflow%202024%20Survey%20%C2%B7%20IBM%20Data%20Analyst%20Capstone&descSize=16&descAlignY=62" width="100%" />

![Python](https://img.shields.io/badge/Python-2f5d34?style=for-the-badge&logo=python&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-4a7c3f?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-7fae6b?style=for-the-badge&logo=looker&logoColor=white)

[![Dashboard](https://img.shields.io/badge/📊%20Live%20Dashboard-2f5d34?style=for-the-badge)](https://datastudio.google.com/reporting/5dd14476-8607-4c01-9c05-dbb2dd55c58c)


</div>

---

## 🎯 The question

**Which technologies are developers using today, which do they want to use next, and who are they?**

This project combines two data sources to answer it:

- 🟢 **Survey data**: a subset of the **Stack Overflow 2024 Developer Survey** (~18,800 responses), explored in an interactive three-tab dashboard
- 🟠 **Job market data**: job postings collected through **APIs and web scraping**, analyzed in Python for locations and salaries

It is aimed at tech recruiters, engineering leaders, and anyone planning their upskilling path.

> Completed as the capstone of the **IBM Data Analyst Professional Certificate**.

---

## 🔄 Process

```
 survey data  ─────────►  clean  ─────────►  Looker Studio dashboard ─┐
 (~18,800 rows)           remove duplicates                           ├──►  findings
                                                                      │     
 APIs + web scraping ──►  collect & normalize ──►  Python charts ─────┘
 (job postings)           salaries
```

| Step | What I did |
|---|---|
| **Survey data** | Stack Overflow 2024 survey subset, cleaned by removing duplicates and null values |
| **Job data** | Collected job postings with REST APIs and web scraping |
| **Wrangling** | Deduplication, splitting multi-valued entries, salary normalization |
| **Dashboard** | Three-tab Looker Studio dashboard built on the survey data |
| **Charts** | Job postings by location and average salary by language, built from the collected job data |

---

## 🔍 Key findings

### 🟢 From the survey (dashboard)

| | Finding |
|---|---|
| 🌐 **Web core** | JavaScript and SQL lead in both current use (14,943 and 12,602 respondents) and future interest |
| 📈 **TypeScript is rising** | It moves ahead of HTML/CSS in what developers *want* to use next year |
| 🔁 **Systems shift** | Go and Rust enter the future top 10, replacing PHP and PowerShell |
| 🐘 **PostgreSQL leads** | #1 database today (11,514) and in demand (12,193) |
| ⚡ **Redis surges** | Jumps to #2 in future database demand (6,384) |
| 🆕 **Supabase enters** | Takes Oracle's place in the future top 10 |
| ☁️ **Cloud first** | AWS and Azure lead platforms; React and Node.js lead web frameworks |
| 👥 **Workforce** | 41.4% of respondents are aged 25–34, and 68.8% are aged 25–44 |
| 🎓 **Education** | Over 13,600 respondents hold a Bachelor's or Master's degree |

### 🟠 From job postings (APIs and web scraping)

| | Finding |
|---|---|
| 📍 **Job hubs** | Washington DC and Detroit have the most job postings in the collected data |
| 💰 **Salary premium** | Swift (about $130k) and Python (about $114k) show the highest average salaries |

> *Modern software engineering is converging around TypeScript, Python, PostgreSQL, and cloud-native architectures.*

### What it means

- **Prioritize TypeScript and SQL** training for full-stack roles
- **Upskill teams in Go and Rust** for cloud-native work
- **Redis and managed Postgres skills** are increasingly valuable
- **Python** pairs high demand with strong average pay

---

## 📊 Dashboard (survey data)

An interactive report with three tabs. **[Open it live →](https://datastudio.google.com/reporting/5dd14476-8607-4c01-9c05-dbb2dd55c58c)**

### 1 · Current technology usage
![Current Technology Usage](dashboards/Current%20Technology%20Trends.png)

### 2 · Future technology trends
![Future Technology Trends](dashboards/Future%20Technology%20Trends.png)

### 3 · Demographics
![Demographics](dashboards/Demographics.png)

---

## 📈 Job market charts (APIs and web scraping)

<p align="center">
  <img src="visuals/Job%20postings%20by%20locations.png" width="48%" alt="Job postings by location" />
  <img src="visuals/Avg%20annual%20salary%20by%20programming%20language.png" width="48%" alt="Average annual salary by programming language" />
</p>

---

## 📁 Repository structure

```
IBM-data-analyst-capstone/
├── data/          survey data (raw and cleaned, splitting multi-valued entries)
├── scripts/       Data wrangling (Python), API collection and web scraping (Python)
├── visuals/       job postings and salary charts
└── dashboards/    screenshots of the three dashboard tabs
```

---

## 📚 Data sources

- **Survey:** Stack Overflow Developer Survey 2024 (subset of about 18,800 rows). Data belongs to Stack Overflow; see their [survey page](https://survey.stackoverflow.co/) for the full dataset and license terms.
- **Job postings:** collected by me through APIs and web scraping (see the `scripts/` folder).
  > *APIs and web scraping labs are provided through the IBM Data Analysis course.*


<div align="center">

**Abdullah Mustafa** · Data Analyst · Cairo, Egypt

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7fae6b,50:2f5d34,100:0f2415&height=80&section=footer" width="100%" />

</div>
