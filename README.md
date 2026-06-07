# End-to-End Video Game Market Analytics Pipeline

**Project Overview**
Designed and built a full-stack data analytics pipeline that connects a relational database back-end to a Python environment. The system extracts, transforms, and aggregates over 16,000 global software records to deliver a centralized, production-grade business intelligence dashboard on a single screen.

**Technical Contributions**
* **Data Engineering & Database Connection:** Configured a local **MySQL Server** instance and managed user authentication permissions. Established a secure database connection to Python using **SQLAlchemy** and **PyMySQL** to streamline automated data retrieval pipelines.
* **Query Optimization & Data Reshaping:** Authored complex SQL queries utilizing aggregation functions (`SUM`, `ROUND`) and structural conditioning (`GROUP BY`, `ORDER BY`). Leveraged **Pandas** to ingest schemas into flexible DataFrames, executing advanced data reshaping via `pd.melt()` to optimize regional metrics for multi-variable plotting.
* **Dashboard Design & Visualization:** Engineered a compact executive dashboard layout using **Matplotlib** and **Seaborn** (`plt.subplot2grid`). Integrated four diverse charts in the upper grid with a full-width spanned competitor leaderboard across the bottom row.

**Strategic Insights Delivered**
* **Market Lifecycle & Volume Drivers:** Isolated the Sony PS2 as the historical market leader with over **1.2bn** software units sold. Identified *Action* and *Sports* as the primary global revenue drivers across the entire dataset.
* **Chronological Industry Trajectory:** Charted an industry-wide physical retail peak between **2008–2009**, cleanly mapping the subsequent structural consumer migration toward untracked digital storefronts.
* **Geographical Demographics:** Uncovered distinct consumer behavior patterns, contrasting homogeneous Western market preferences against an overwhelming localized demand for *Role-Playing Games (RPGs)* within Japan.
* **Competitive Landscape Analysis:** Evaluated corporate market share to establish *Nintendo* as the leading industry publisher by volume, driven by standalone blockbuster legacy software titles.
*
