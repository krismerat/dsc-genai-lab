# dsc-genai-lab
# Lab: Generative AI for Data Science

Akademi AI & Data Science Bootcamp, Course 4, Module 6.

This lab uses Claude (Anthropic) to generate, debug and optimize data science code through prompt engineering. Each notebook follows the same structure: **Your Prompt → Generated Code → Follow-up Prompts → Final Solution**.

| # | Scenario | Notebook | What the follow-up prompt improved |
|---|---|---|---|
| 1 | Retail inventory analysis (Python, pandas, seaborn) | [scenario1_inventory.ipynb](scenario1_inventory.ipynb) | Used `last_restock_date` in the analysis, one shared reference date, readable charts (log scale, risk-focused view), plus a manual fix of a pandas warning |
| 2 | Website analytics debug (Python) | [scenario2_debug.ipynb](scenario2_debug.ipynb) | Fixed a cleaning bias: dropping rows with invalid durations removed bounced sessions and underestimated the bounce rate (20.3% → 22.3%) |
| 3 | Customer segmentation (SQLite) | [scenario3_sql.ipynb](scenario3_sql.ipynb) | Index-friendly date filters, a quadratic join replaced by a scalar subquery (about 50x faster, verified with `EXPLAIN QUERY PLAN`), and a preference lift versus all active users |

## How to run
- Python 3.11 with `pandas`, `numpy`, `matplotlib` and `seaborn` (`sqlite3` is built in).
- Each notebook generates its own synthetic data, so no external dataset is needed.
- Run the cells in order.