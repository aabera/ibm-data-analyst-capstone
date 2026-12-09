# Developer Technology Trends: IBM Data Analyst Capstone

**Which programming languages, databases, platforms and web frameworks do developers use today, and which do they want to learn next?**

An end-to-end analysis of about 65,000 responses to the Stack Overflow Developer Survey, completed as the capstone project of the **IBM Data Analyst Professional Certificate** (December 2026).

![Executive summary](images/01_executive_summary.png)

---

## Key findings

| Area | Finding |
|---|---|
| **Languages** | JavaScript, SQL, HTML/CSS, TypeScript and Python are the top 5, both now and next year. TypeScript climbs to 3rd. |
| **Rising skills** | Go and Rust enter next year's top 10, while PHP and PowerShell drop out. |
| **Databases** | PostgreSQL is #1 and the only major database still growing (11,514 → 12,193 respondents). Redis jumps from 6th to 2nd. |
| **Declining databases** | MySQL (8,556 → 6,204), SQL Server (5,870 → 4,345) and Oracle lose interest. |
| **Platforms and frameworks** | AWS leads, followed by Azure and Google Cloud. React and Node.js lead web frameworks. |
| **Salaries** | Swift ($130.8k), Python ($114.4k) and C++ ($113.9k) have the highest average salaries. |
| **Jobs** | Job postings concentrate in Washington DC, Detroit, Seattle and New York. |
| **Who responded** | Mostly 25–44 years old (69%), with a Bachelor's or Master's degree, concentrated in the USA and India. |

**What it means:** job seekers should pair a core skill (JavaScript, SQL, Python) with one growing skill (TypeScript, Go or Rust). Employers should prioritise PostgreSQL and cloud skills, and plan migrations away from legacy stacks.

---

## Charts

### Programming language trends
![Language trends](images/04_language_trends.png)

### Database trends
![Database trends](images/05_database_trends.png)

### Job postings and salaries
| Job postings by location | Average salary by language |
|---|---|
| ![Job postings](images/02_job_postings_by_location.png) | ![Salaries](images/03_salary_by_language.png) |

---

## IBM Cognos Analytics dashboard

A three-tab interactive dashboard built in IBM Cognos Analytics.

**Tab 1: Current technology usage**
![Dashboard tab 1](images/06_dashboard_current_usage.png)

**Tab 2: Future technology trends**
![Dashboard tab 2](images/07_dashboard_future_trends.png)

**Tab 3: Demographics**
![Dashboard tab 3](images/08_dashboard_demographics.png)

---

## Methodology

| Step | What I did |
|---|---|
| **Data collection** | Survey data (about 65,000 rows × 114 columns); job postings from a Jobs API; salaries by language via web scraping with `requests` and `BeautifulSoup`. |
| **Data wrangling** | Removed duplicate rows. Imputed missing values (median for compensation, mode for categories, forward-fill for `CodingActivities`). Removed compensation outliers with the IQR method. Applied Min-Max and Z-score normalisation. |
| **Analysis** | Split multi-answer columns (separated by `;`) into one row per technology, then counted the top 10 for each category, for "worked with" (current year) and "want to work with" (next year). |
| **Visualisation** | Charts with matplotlib and seaborn; the interactive dashboard in IBM Cognos Analytics. |

**Tools:** Python (pandas, matplotlib, seaborn, requests, BeautifulSoup) · SQL / SQLite · IBM Cognos Analytics · Jupyter Notebook

---

## Repository contents

```
ibm-data-analyst-capstone/
├── report/
│   ├── Data_Analyst_Capstone_Project_Report.pdf    # full 20-slide report
│   └── Data_Analyst_Capstone_Project_Report.pptx   # editable slides
├── images/                                         # charts and dashboard screenshots used above
└── data/
    └── top10/                                      # top-10 counts behind each chart
        ├── LanguageHaveWorkedWith_Top10.csv        # current year
        ├── LanguageWantToWorkWith_Top10.csv        # next year
        └── ... (databases, platforms, web frameworks)
```

**About the data:** the raw survey file (about 58 MB) isn't included here. It comes from the [Stack Overflow Developer Survey](https://survey.stackoverflow.co/), provided through the IBM Skills Network course labs. The `data/top10` files hold the aggregated counts behind every chart.

## Limitations

The survey reflects Stack Overflow users, who may not represent all developers. "Next year" figures show what respondents *want* to use, not what they will actually use.

---

**Ashenafi Abera** · Data Analyst · Edmonton, Alberta · [GitHub](https://github.com/aabera)
