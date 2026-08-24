# HR Employee Management System — SQL Analytics Project

An end-to-end SQL project built for placement-season interview prep. It simulates a realistic company HR database (500 employees, 10 departments, a 4-level org hierarchy, 2 years of attendance, salary history, and performance reviews) and demonstrates SQL skills ranging from basic joins to recursive CTEs and query optimization — all inside a single, fully-runnable Jupyter Notebook.

## Why this project

Most beginner SQL projects stop at `SELECT`, `JOIN`, and `GROUP BY`. This one goes further and deliberately targets the concepts that come up most often in SQL interview rounds:

- Self-joins
- Window functions (`RANK`, `DENSE_RANK`, `LAG`, running aggregates)
- Recursive CTEs (org hierarchy traversal)
- Query optimization with `EXPLAIN QUERY PLAN` and indexing

## Tech Stack

- **Database:** SQLite (file-based, no server setup needed)
- **Language:** Python 3 (`sqlite3`, `pandas`)
- **Data generation:** [Faker](https://faker.readthedocs.io/)
- **Visualization:** matplotlib, seaborn

## Project Structure

```
├── HR_SQL_Analytics_Project.ipynb   # Main notebook — schema, data gen, all queries, charts
├── hr_analytics.db                  # Pre-built SQLite database (ready to query directly)
└── README.md
```

## Database Schema

Designed to 3NF (Third Normal Form) with enforced primary keys, foreign keys, and check constraints.

| Table | Description |
|---|---|
| `departments` | Department names and locations |
| `employees` | Employee details, salary, department, and manager (self-referencing FK) |
| `salary_history` | Historical salary changes per employee |
| `performance_reviews` | Ratings given to employees by their reviewer |
| `attendance` | Daily attendance status per employee |

**Key design decision:** `employees.manager_id` is a self-referencing foreign key (points back to `employees.employee_id`). This models the reporting hierarchy within a single table and is what powers the self-join and recursive CTE sections below.

## What's Inside the Notebook

1. **Schema creation** — all 5 tables with constraints
2. **Synthetic data generation** — 500 employees across a realistic 4-level hierarchy (CEO → Department Heads → Team Leads → Individual Contributors), 2 years of attendance (~250K rows), multi-step salary history, and performance reviews
3. **Basic queries** — headcount and average salary per department, recent hires
4. **Intermediate queries** — self-joins (employees earning more than their manager), department performance ranking, attendance rate per employee
5. **Window functions** — Nth highest salary (overall and per department), salary growth via `LAG()`, running average department salary
6. **Recursive CTEs** — full org chart reconstruction, direct + indirect report counts per manager
7. **Query optimization** — `EXPLAIN QUERY PLAN` before/after indexing to show scan-to-search improvement
8. **Visualizations** — salary distribution by department, headcount by hierarchy level, attendance trend over time

## How to Run

**Option 1 — Run the notebook from scratch:**
```bash
pip install pandas numpy matplotlib seaborn faker jupyter
jupyter notebook HR_SQL_Analytics_Project.ipynb
```
Run all cells top to bottom — this regenerates `hr_analytics.db` fresh each time.

**Option 2 — Just explore the pre-built database:**
```bash
sqlite3 hr_analytics.db
sqlite> .tables
sqlite> SELECT * FROM departments;
```
Or open it in [DB Browser for SQLite](https://sqlitebrowser.org/) for a GUI, or query it directly with `pandas`:
```python
import sqlite3, pandas as pd
conn = sqlite3.connect("hr_analytics.db")
pd.read_sql_query("SELECT * FROM employees LIMIT 10", conn)
```

## SQL Concepts Covered

`PRIMARY KEY` / `FOREIGN KEY` / `CHECK` constraints · self-joins · `GROUP BY` / `HAVING` · conditional aggregation (`CASE WHEN`) · subqueries · CTEs · **recursive CTEs** (`WITH RECURSIVE`) · window functions (`RANK`, `DENSE_RANK`, `PARTITION BY`, `LAG`) · window frames · indexing · `EXPLAIN QUERY PLAN`

## Sample Insight

Using the recursive CTE, the notebook reconstructs the entire company hierarchy from just the `employees` table and computes, for every manager, their total headcount — direct reports plus everyone under those reports — with a single query.

## License

Free to use for learning and interview prep.
