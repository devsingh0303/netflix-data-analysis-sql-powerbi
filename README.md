# 🎬 Netflix Data Analysis | SQL + Power BI

An end-to-end data analysis project on Netflix content. Raw data is cleaned and explored in **MySQL** using 35 business questions (aggregations, subqueries, CTEs and window functions), then visualized in an interactive **Power BI** dashboard.

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Tech Stack](#-tech-stack)
- [Dataset](#-dataset)
- [Repository Structure](#-repository-structure)
- [Data Cleaning](#-data-cleaning)
- [SQL Analysis](#-sql-analysis)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Key Insights](#-key-insights)
- [How to Run](#-how-to-run)
- [About Me](#-about-me)

---

## 📖 Project Overview
Netflix hosts thousands of Movies and TV Shows across many genres, countries and languages. This project answers questions such as:
- What type of content dominates the platform?
- Which genres, countries and languages contribute the most titles?
- How do IMDb scores and votes vary across content types, genres and countries?
- How has content release changed over the years?

## 🎯 Objectives
- Clean and validate raw Netflix data (nulls, whitespace, invalid scores/votes)
- Answer 35 business questions using SQL, from basic to advanced
- Build an interactive Power BI dashboard for quick, visual decision-making

## 🛠 Tech Stack
| Tool | Purpose |
|------|---------|
| MySQL | Data cleaning and analysis |
| Power BI | Dashboard and visualization |
| DAX | Measures and KPIs |
| GitHub | Version control and portfolio |

## 📂 Dataset
Table: `netflix_data` (cleaned version: `netflix_clean`)

| Column | Description |
|--------|-------------|
| show_id | Unique title ID |
| title | Title name |
| type | Movie / TV Show |
| genre | Genre |
| country | Country of production |
| release_year | Year of release |
| rating | Content rating |
| language | Language |
| duration_minutes | Duration (Movies) |
| seasons | Number of seasons (TV Shows) |
| imdb_score | IMDb rating (0 to 10) |
| votes | Number of IMDb votes |

## 📁 Repository Structure
```
├── netflix_data_analysis.sql     # Data cleaning + 35 SQL queries
├── netflixs_dashboard.pbix       # Power BI dashboard
├── images/                       # Dashboard screenshots
└── README.md
```

## 🧹 Data Cleaning
Performed in SQL before analysis:
- Checked total records vs. unique `show_id` (duplicate check)
- Profiled missing values in `duration_minutes`, `seasons`, `country`, `imdb_score`, `votes`
- Validated ranges: `imdb_score` between 0 and 10, `votes` not negative
- Created `netflix_clean` using `TRIM()` on text columns and `NULLIF()` to convert blank countries to `NULL`

## 🔍 SQL Analysis
35 questions grouped by difficulty:

| Level | Questions | Concepts Used |
|-------|-----------|---------------|
| **Basic Aggregations** | Q1 to Q10 | `COUNT`, `AVG`, `MIN/MAX`, `GROUP BY`, `ORDER BY`, `LIMIT` |
| **Filtering and Grouping** | Q11 to Q19 | `HAVING`, scalar subqueries, multi-condition filters |
| **Window Functions and CTEs** | Q20 to Q25 | `DENSE_RANK()`, `ROW_NUMBER()`, `PARTITION BY`, CTEs |
| **Advanced Subqueries** | Q26 to Q35 | Correlated subqueries, nested subqueries, derived tables |

**Sample query: Top 3 highest-rated movies per genre (with ties)**
```sql
WITH movie_rank AS (
    SELECT title, genre, imdb_score,
           DENSE_RANK() OVER (PARTITION BY genre ORDER BY imdb_score DESC) AS rnk
    FROM netflix_clean
    WHERE type = 'Movie' AND genre IS NOT NULL AND imdb_score IS NOT NULL
)
SELECT title, genre, imdb_score, rnk
FROM movie_rank
WHERE rnk <= 3
ORDER BY genre, rnk;
```

## 📊 Power BI Dashboard
> Add your screenshots in the `images/` folder and update the paths below.

![Dashboard Overview](images/dashboard_overview.png)

The dashboard includes KPI cards (total titles, average IMDb score, total votes), content split by type, top genres and countries, release trend by year, and slicers for type, genre, country and language.

## 💡 Key Insights
> Replace these with your actual findings from the queries and dashboard.

- Movies vs. TV Shows: *(add share and average IMDb score comparison)*
- Top genres by title count: *(add)*
- Countries with the most content: *(add)*
- Release trend: *(add which years peaked)*
- Highest-rated genres/languages with sufficient volume: *(add)*

## ▶️ How to Run
1. Clone the repo
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Import the Netflix dataset into MySQL as `netflix_data` inside the database `netflixs`
3. Run `netflix_data_analysis.sql` step by step
4. Open `netflixs_dashboard.pbix` in Power BI Desktop

## 👤 About Me
**Deep Dev**
Aspiring Data Analyst | SQL • Excel • Power BI

- 💼 LinkedIn: [linkedin.com/in/deep-dev-b18949387](https://www.linkedin.com/in/deep-dev-b18949387/)
- 📧 Email: your.email@example.com
- 💻 GitHub: [github.com/your-username](https://github.com/your-username)
- 📍 Location: Delhi, India

⭐ If you found this project useful, please star the repo!
