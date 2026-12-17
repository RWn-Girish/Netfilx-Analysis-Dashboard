<div align="center">

# -- ! Netflix Content & Audience Analytics Dashboard ! --
### *A 5-Page Power BI Report on Netflix's Global Content Library and Viewer Engagement*

[![PowerBI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Measures-E50914?style=for-the-badge&logo=microsoft&logoColor=white)](https://dax.guide/)
[![PowerQuery](https://img.shields.io/badge/Power%20Query-ETL-0078D4?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://learn.microsoft.com/en-us/power-query/)
[![Star Schema](https://img.shields.io/badge/Data%20Model-Star%20Schema-221F1F?style=for-the-badge&logo=netflix&logoColor=E50914)](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)

<br/>

> *"Great content tells a story — great analytics tells you which story your audience wants next."*

</div>

---

## 📋 Table of Contents

- [🖼️ Dashboard Preview](#️-dashboard-preview)
- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [🗃️ Part A — Data Model & ETL](#️-part-a--data-model--etl)
- [📊 Part B — Dashboard Pages](#-part-b--dashboard-pages)
- [📁 Part C — Dataset Reference](#-part-c--dataset-reference)
- [🛠️ Tech Stack](#️-tech-stack)
- [⚙️ How to Run](#️-how-to-run)
- [📈 Results & Insights](#-results--insights)
- [🏆 Advantages](#-advantages)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 🖼️ Dashboard Preview

<div align="center">

**1. Overview**

<img src="outputs/1_overview.png" alt="Overview Page" width="90%"/>

**2. Content Analysis**

<img src="outputs/2_Content_Analysis.png" alt="Content Analysis Page" width="90%"/>

**3. Country & Genre**

<img src="outputs/3_Country&Genre.png" alt="Country and Genre Page" width="90%"/>

**4. Trends & Insights**

<img src="outputs/4_Trends&Insights.png" alt="Trends and Insights Page" width="90%"/>

**5. Audience Analysis**

<img src="outputs/5_Audient_Analysis.png" alt="Audience Analysis Page" width="90%"/>

</div>

---

## 📌 Overview

The **Netflix Content & Audience Analytics Dashboard** is an interactive Power BI report that explores Netflix's global content catalogue and its viewer engagement. It is built on a **star-schema data model** that combines real Netflix title metadata with synthetic audience and viewing data.

The report has **five themed pages** with a shared navigation panel and four global slicers (Year, Type, Genre, Country), covering:

- The size and shape of the content library
- Content mix by type, genre, rating, and duration
- Country-level and genre-level distribution
- Release and addition trends over time
- Audience demographics, engagement, and viewing behavior

---

## 🎯 Problem Statement

> **Objective:** Turn raw Netflix catalogue and viewing data into a single interactive report that answers *what content exists, where it comes from, how it is trending, and who is watching it*.

| 📂 Data Layer | 📄 Source Type | 🔍 Content |
|--------------|----------------|-----------|
| Title, Country, Genre dimensions | **Real** Netflix data | 8,701 titles, 122 countries, 42 genres |
| Date dimension | Generated | Calendar attributes for time analysis |
| Audience, views, performance, trend facts | **Synthetic** | Viewer demographics, views, watch time, ratings |

The goal is to give content strategists and analysts one place to monitor the library, spot growth patterns, and understand audience engagement.

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 📑 **5 Report Pages** | Overview, Content Analysis, Country & Genre, Trends & Insights, Audience Analysis |
| 🎛️ **4 Global Slicers** | Year · Type · Genre · Country on every page |
| 📐 **KPI Cards** | Titles, Movies, TV Shows, Countries, Genres, Active Users, Completion %, Like Rate, and more |
| 🌍 **Geo Map** | Bubble map of title distribution across 122 countries |
| 🔥 **Heatmaps** | Ratings distribution, Country vs Genre matrix, Age × Weekday engagement |
| 🔻 **Funnels** | Content pipeline and viewer engagement funnels |
| 📈 **Trend Analysis** | Content added over time, release trends, yearly average rating, genre growth |
| 🧭 **Sidebar Navigation** | Netflix-themed layout with page navigation buttons |
| 🗃️ **Star Schema** | Dimension, bridge, and fact tables for flexible slicing |

---

## 🏗️ Project Structure

```
📦 netflix-analytics-dashboard/
│
├── 📊 netfilx_dashboard.pbix                  ← Power BI report file
│
├── 📂 data/
│   ├── dim_title_REAL_NETFLIX.csv             ← Title dimension (real)
│   ├── dim_country_REAL_NETFLIX.csv           ← Country dimension (real)
│   ├── dim_genre_REAL_NETFLIX.csv             ← Genre dimension (real)
│   ├── dim_date.csv                           ← Date dimension
│   ├── bridge_title_country_REAL.csv          ← Title ↔ Country bridge
│   ├── bridge_title_genre_REAL.csv            ← Title ↔ Genre bridge
│   ├── fact_views_SYNTHETIC_batch_01..12.csv  ← View-level batches (merged → FactViews)
│   ├── fact_audience_daily_SYNTHETIC.csv      ← Daily audience facts
│   ├── fact_title_performance_SYNTHETIC.csv   ← Title performance facts
│   └── fact_monthly_content_trend_SYNTHETIC.csv ← Monthly content trend facts
│
├── 🖼️ screenshots/
│   ├── 1_overview.png
│   ├── 2_Content_Analysis_1.png
│   ├── 3_Country_Genre.png
│   ├── 4_Trends_Insights.png
│   └── 5_Audient_Analysis.png
│
└── 📄 README.md                               ← Project documentation
```

---

## 🔄 Project Workflow

```
Raw CSV Files (Real + Synthetic)
            │
            ▼
┌──────────────────────────────────┐
│  Power Query: Import & Clean     │  ← Data types, nulls, naming
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  Append fact_views batches 1–12  │  ← Combined into one table: FactViews
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  Star-Schema Data Model          │  ← Dims + Bridges + Facts, relationships
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  DAX Measures                    │  ← Counts, rates, averages, growth
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  5-Page Interactive Dashboard    │  ← Visuals, slicers, navigation
└──────────────────────────────────┘
                 │
                 ▼
        Content & Audience Insights ✅
```

---

## 🗃️ Part A — Data Model & ETL

### 🔗 1. FactViews — Combining the 12 Batch Files

The view-level data is split across **12 files** (`fact_views_SYNTHETIC_batch_01.csv` to `batch_12.csv`) with identical columns. In Power Query they are **appended into one table named `FactViews`**.

**Option 1 — Combine from a folder (recommended):**

1. `Home → Get Data → Folder`, select the folder containing the batch files.
2. Filter the **Name** column to files starting with `fact_views_SYNTHETIC_batch_`.
3. Click **Combine & Transform Data**.
4. Rename the resulting query to **`FactViews`**.

**Option 2 — Append queries manually:**

1. Import each batch file as its own query.
2. `Home → Append Queries as New` and choose **Three or more tables**.
3. Add all 12 batch queries and rename the result to **`FactViews`**.
4. Disable load on the 12 source queries so only `FactViews` appears in the model.

**Option 3 — M code:**

```m
let
    Source   = Folder.Files("C:\Netflix\data"),
    Filtered = Table.SelectRows(Source, each Text.StartsWith([Name], "fact_views_SYNTHETIC_batch_")),
    Parsed   = Table.AddColumn(Filtered, "Data", each Table.PromoteHeaders(Csv.Document([Content], [Delimiter=",", Encoding=65001]))),
    Combined = Table.Combine(Parsed[Data]),
    Typed    = Table.TransformColumnTypes(Combined, {
                  {"ViewID", type text}, {"DateKey", Int64.Type}, {"TitleKey", type text},
                  {"CountryKey", type text}, {"AgeGroup", type text}, {"Gender", type text},
                  {"Device", type text}, {"Plan", type text}, {"WatchTimeMin", type number},
                  {"CompletionRate", type number}, {"Views", Int64.Type}, {"SessionCount", Int64.Type},
                  {"CompletedFlag", Int64.Type}, {"LikedFlag", Int64.Type}, {"RatingGiven", type number}
              })
in
    Typed
```

> Each batch holds 25,000 rows, so the 12 files combine into a single **FactViews** table of **300,000 rows**.

---

### 🧩 2. Data Model Overview

| Table | Type | Grain | Key Columns |
|-------|------|-------|-------------|
| `dim_title` | Dimension | One row per title | `TitleKey`, `Title`, `Type`, `Rating`, `ReleaseYear`, `DateAdded` |
| `dim_country` | Dimension | One row per country | `CountryKey`, `Country`, `Region`, `Continent` |
| `dim_genre` | Dimension | One row per genre | `GenreKey`, `Genre` |
| `dim_date` | Dimension | One row per day | `DateKey`, `Date`, `Year`, `Quarter`, `Month`, `DayName` |
| `bridge_title_country` | Bridge | Title × Country | `TitleKey`, `CountryKey`, `CountryRole` |
| `bridge_title_genre` | Bridge | Title × Genre | `TitleKey`, `GenreKey`, `GenreRole` |
| `FactViews` | Fact | One row per view record | `ViewID`, `DateKey`, `TitleKey`, `CountryKey` |
| `fact_audience_daily` | Fact | Day × Age × Gender × Country | `DateKey`, `AgeGroup`, `Gender`, `CountryKey` |
| `fact_title_performance` | Fact | One row per title | `TitleKey`, `ViewsM`, `WatchHoursK`, `LikesM` |
| `fact_monthly_content_trend` | Fact | One row per month | `MonthKey`, `MovieAdditions`, `TVShowAdditions` |

---

### 🔗 3. Relationships

```
dim_date ──────────< FactViews >────────── dim_title
                        │                       │
                        │                       ├──< bridge_title_genre >── dim_genre
dim_country ────────────┘                       └──< bridge_title_country >── dim_country

dim_date ───< fact_audience_daily >─── dim_country
dim_title ──< fact_title_performance
```

| From | To | Cardinality |
|------|----|-------------|
| `dim_title[TitleKey]` | `FactViews[TitleKey]` | One-to-Many |
| `dim_date[DateKey]` | `FactViews[DateKey]` | One-to-Many |
| `dim_country[CountryKey]` | `FactViews[CountryKey]` | One-to-Many |
| `dim_title[TitleKey]` | `bridge_title_genre[TitleKey]` | One-to-Many |
| `dim_genre[GenreKey]` | `bridge_title_genre[GenreKey]` | One-to-Many |
| `dim_title[TitleKey]` | `bridge_title_country[TitleKey]` | One-to-Many |
| `dim_country[CountryKey]` | `bridge_title_country[CountryKey]` | One-to-Many |
| `dim_date[DateKey]` | `fact_audience_daily[DateKey]` | One-to-Many |
| `dim_country[CountryKey]` | `fact_audience_daily[CountryKey]` | One-to-Many |
| `dim_title[TitleKey]` | `fact_title_performance[TitleKey]` | One-to-One |

> Bridge tables handle the many-to-many links, since a title can belong to several genres and countries.

---

## 📊 Part B — Dashboard Pages

### 🏠 Page 1 — Overview

![Overview](screenshots/1_overview.png)

A high-level view of the whole Netflix library.

| KPI | Value |
|-----|-------|
| 🎞️ Total Titles | 8,701 |
| 🎬 Movies | 6,125 |
| 📺 TV Shows | 2,576 |
| 🌍 Countries | 122 |
| 🧬 Genres | 42 |

**Visuals:** Content Added over Time (stacked column) · Content Type Distribution (donut) · Top 10 Genre by Titles · Top 10 Countries by Titles · Top 5 Recent Additions (table)

> **Insight:** International (4,269), Drama (3,190), and Comedy (2,620) lead the genres. The United States (3,690) leads the countries by a wide margin, followed by India (1,046) and the United Kingdom (806). Content additions climb steadily from 2010 and peak around 2018.

---

### 🎞️ Page 2 — Content Analysis

![Content Analysis](screenshots/2_Content_Analysis_1.png)

A deep dive into content by type, genre, rating, and duration.

| KPI | Value |
|-----|-------|
| 🎞️ Total Titles | 8,701 |
| 🎬 Movies | 6,125 |
| 📺 TV Shows | 2,576 |
| ⏱️ Avg Movie Duration | 99.6 min |
| 🧬 Genres | 42 |

**Visuals:** Content Type Distribution · Top 10 Genre by Titles · Rating Distribution · Content Duration Distribution (Movie) · Content by Genre and Type (treemap) · Top 10 Titles by Views (table)

| Rating | Titles | | Duration (min) | Movies |
|--------|--------|-|----------------|--------|
| TV-MA | 3,183 | | < 60 | 456 |
| TV-14 | 2,133 | | 60–80 | 592 |
| TV-PG | 837 | | 80–100 | 2,156 |
| R | 799 | | 100–120 | 1,723 |
| PG-13 | 490 | | 120–140 | 770 |

> **Insight:** **TV-MA** and **TV-14** are the most common ratings, so the library skews toward mature and teen audiences. Most movies run **80 to 120 minutes**, with 80–100 minutes the most common band (2,156 titles).

---

### 🌍 Page 3 — Country & Genre

![Country & Genre](screenshots/3_Country_Genre.png)

Global distribution and genre popularity across countries.

| KPI | Value |
|-----|-------|
| 🌍 Countries | 122 |
| 🎬 Movies | 6,125 |
| 📺 TV Shows | 2,576 |
| ⭐ Avg Titles | 82.07 |
| 🔟 100+ Titles | 16 |

**Visuals:** Total Titles by Country (bubble map) · Top 10 Countries by Titles · Content Type by Top 5 Countries (donut with country selector) · Top 10 Genre by Total Titles (treemap) · Country vs Genre (stacked bar) · Country vs Genre Matrix (heatmap)

> **Insight:** The United States dominates in titles, and the Country vs Genre matrix shows it is especially strong in **Comedy (1,146)** and **Action & Adventure (493)**. India follows with Comedy (355) and Action & Adventure (142). With the United States selected, its catalogue is about **72% movies** (2,105) and **28% TV shows** (817).

---

### 📈 Page 4 — Trends & Insights

![Trends & Insights](screenshots/4_Trends_Insights.png)

How the catalogue and its ratings have changed over time.

| KPI | Value |
|-----|-------|
| 🎞️ Total Titles | 8,701 |
| 🎬 Movies | 6,125 |
| 📺 TV Shows | 2,576 |
| ⏱️ Avg Movie Duration | 99.6 min |
| ⭐ Avg Rating | 2.71 |

**Visuals:** Content Added over Time (with total line) · Content Release Trend by Year (area) · Content Pipeline (funnel) · Year-wise Average Rating (Movie vs TV Show) · Ratings Distribution Heatmap · Top 10 Genres by Growth Rate (treemap)

> **Insight:** The pipeline splits into **70.39% Movies** and **29.61% TV Shows**. Additions and releases rise steeply from 2014, peak near 2018, and then fall. Year-wise average rating stays in a narrow band of roughly 2.70 to 2.75, and the ratings heatmap shows **TV-14** concentrated in International (1,556) and Drama (952).

---

### 👥 Page 5 — Audience Analysis

![Audience Analysis](screenshots/5_Audient_Analysis.png)

Viewer demographics, engagement, and preferences.

| KPI | Value |
|-----|-------|
| 👥 Active Users | 19,697,340 |
| ⏱️ Avg Movie Duration | 99.6 min |
| ✅ Completion | 76.35% |
| 👍 Like Rate | 54.50% |
| 📡 Reach | 705,200.40 M |

**Visuals:** Audience by Age Group · Audience by Gender (donut) · User Engagement Heatmap (Age × Weekday) · Viewer Engagement Funnel · Audience by Country (Top 5) · Audience by Genre (treemap)

| Funnel Stage | Value | % of Total Views |
|--------------|-------|------------------|
| Total Views (M) | 493,029.70 | 100% |
| Total Watch Hours | 401,000.03 | 81.33% |
| Liked Views | 369,574.00 | 74.96% |
| Completed Views | 285,309.00 | 57.87% |

> **Insight:** The audience splits almost evenly by gender (**Female 49.99%**, **Male 50.01%**) and is spread evenly across age groups. Engagement is highest on **Sundays** across every age group, and about **58%** of views are watched to completion.

---

### 🎛️ Global Slicers

| Slicer | Purpose |
|--------|---------|
| **Year** | Filter by release or addition year |
| **Type** | Movie or TV Show |
| **Genre** | Filter by any of the 42 genres |
| **Country** | Filter by any of the 122 countries |

---

## 📁 Part C — Dataset Reference

### 🔹 FactViews (combined from `fact_views_SYNTHETIC_batch_01` to `batch_12`)

| Column | Description |
|--------|-------------|
| `ViewID` | Unique view record ID |
| `DateKey` | Date of viewing (`YYYYMMDD`), links to `dim_date` |
| `TitleKey` | Links to `dim_title` |
| `CountryKey` | Links to `dim_country` |
| `AgeGroup` | `< 18`, `18-24`, `25-34`, `35-44`, `45-54`, `55+` |
| `Gender` | Male / Female |
| `Device` | Viewing device (TV, Mobile, Laptop, etc.) |
| `Plan` | Subscription plan (Basic, Standard, Premium) |
| `WatchTimeMin` | Minutes watched |
| `CompletionRate` | Share of the title completed (0 to 1) |
| `Views` | Number of views |
| `SessionCount` | Number of viewing sessions |
| `CompletedFlag` | 1 = completed, 0 = not completed |
| `LikedFlag` | 1 = liked, 0 = not liked |
| `RatingGiven` | User rating given (may be blank) |

### 🔹 Other Tables

| File | Key Columns |
|------|-------------|
| `dim_title_REAL_NETFLIX.csv` | `TitleKey`, `Title`, `Type`, `ReleaseYear`, `DateAdded`, `Rating`, `DurationMin`, `Seasons`, `Director`, `Cast`, `Country`, `Description`, `GenreKeyPrimary` |
| `dim_country_REAL_NETFLIX.csv` | `CountryKey`, `Country`, `TitleAssociationCount`, `Region`, `Continent` |
| `dim_genre_REAL_NETFLIX.csv` | `GenreKey`, `Genre`, `TitleAssociationCount` |
| `dim_date.csv` | `Date`, `DateKey`, `Year`, `Quarter`, `MonthNo`, `Month`, `MonthYear`, `WeekNo`, `Day`, `DayName`, `IsWeekend` |
| `bridge_title_country_REAL.csv` | `TitleKey`, `CountryKey`, `CountryRole` |
| `bridge_title_genre_REAL.csv` | `TitleKey`, `GenreKey`, `GenreRole` |
| `fact_audience_daily_SYNTHETIC.csv` | `DateKey`, `AgeGroup`, `Gender`, `CountryKey`, `ActiveUsers`, `AvgWatchTimeMin`, `CompletionRate` |
| `fact_title_performance_SYNTHETIC.csv` | `TitleKey`, `ViewsM`, `WatchHoursK`, `AvgCompletionRate`, `LikesM`, `AudienceReachM`, `AwardNominatedFlag`, `AwardWinnerFlag` |
| `fact_monthly_content_trend_SYNTHETIC.csv` | `MonthKey`, `Year`, `MonthNo`, `MovieAdditions`, `TVShowAdditions`, `TotalAdditions`, `AvgRating`, `AvgMovieDurationMin` |

> ⚠️ **Data note:** Files marked `REAL` contain real Netflix catalogue metadata. Files marked `SYNTHETIC` are generated for analysis and demonstration, so audience and performance figures do not reflect real Netflix viewership.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| 📊 **Power BI Desktop** | Report building, visuals, and navigation |
| 🔄 **Power Query (M)** | Data import, cleaning, and appending the 12 view batches into `FactViews` |
| 📐 **DAX** | Measures for counts, rates, averages, and growth |
| 🗃️ **Star Schema Modeling** | Dimension, bridge, and fact table design |
| 📄 **CSV** | Source data format |

---

## ⚙️ How to Run

**Step 1 — Download the project**
```
Download or clone the repository, including the data folder and netfilx_dashboard.pbix
```

**Step 2 — Open the report**
```
Open netfilx_dashboard.pbix in Microsoft Power BI Desktop
```

**Step 3 — Point the data source to your folder**
```
Home → Transform Data → Data source settings → Change Source
Update the path to the folder where the CSV files are stored
```

**Step 4 — Confirm FactViews**
```
In Power Query, check that FactViews appends all 12 fact_views_SYNTHETIC_batch files
(300,000 rows expected), then click Close & Apply
```

**Step 5 — Explore**
```
Use the sidebar to switch pages and the Year / Type / Genre / Country slicers to filter
```

---

## 📈 Results & Insights

- ✅ **Library size** — 8,701 titles across 122 countries and 42 genres
- 🎬 **Movie-heavy catalogue** — about 70% Movies vs 30% TV Shows
- 🌍 **US dominance** — 3,690 titles, more than 3× India (1,046), the next largest
- 🧬 **Top genres** — International (4,269), Drama (3,190), Comedy (2,620)
- 🔞 **Mature skew** — TV-MA (3,183) and TV-14 (2,133) are the leading ratings
- ⏱️ **Typical length** — Average movie runs 99.6 min, most between 80 and 120 min
- 📈 **Growth era** — Additions climbed steeply from 2014 and peaked around 2018
- 👥 **Balanced audience** — Near 50/50 gender split and even spread across age groups
- ❤️ **Engagement** — 76.35% completion and 54.50% like rate, with peak activity on Sundays

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🗃️ **Scalable Model** | Star schema with bridge tables supports many-to-many genre and country links |
| 🔁 **Single Fact Table** | 12 batch files unified into one `FactViews` table for simple, fast reporting |
| 🎛️ **Interactive** | Four global slicers filter every page consistently |
| 📊 **Rich Visual Variety** | Maps, heatmaps, funnels, treemaps, donuts, and trend charts |
| 🎨 **Branded Design** | Netflix-style dark theme with sidebar navigation |
| 🔍 **Actionable** | Highlights content gaps, genre growth, and audience engagement patterns |
| 🔄 **Refreshable** | Drop new batch files in the folder and refresh to update `FactViews` |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

> *This is an educational analytics project. Netflix and its logos are trademarks of Netflix, Inc. and are used here for demonstration only. This project is not affiliated with or endorsed by Netflix.*

---

## 👤 Author

<div align="center">

### Girish Gondaliya

> *"Data tells you what happened — good dashboards tell you what to do next."*

**🎓 Role:** Data Analyst | Power BI Developer \
**📍 Location:** India\
**🛠️ Skills:** Power BI · DAX · Power Query · Data Modeling · Data Visualization

</div>

---

## 🙏 Acknowledgements

- 📚 [Power BI Documentation](https://learn.microsoft.com/en-us/power-bi/) — Official Power BI learning resources
- 🔢 [DAX Guide](https://dax.guide/) — DAX function reference
- 🔄 [Power Query Documentation](https://learn.microsoft.com/en-us/power-query/) — M language and data transformation
- 🌟 [Star Schema Guidance](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) — Data modeling best practices
- 🎬 [Netflix Movies and TV Shows (Kaggle)](https://www.kaggle.com/datasets/shivamb/netflix-shows) — Source of the real catalogue metadata
- 💬 [Power BI Community](https://community.powerbi.com/) — Dashboard design help and inspiration

---

<div align="center">

---

*Made with ❤️ and ☕ — Last updated: 17 December, 2026*

</div>
