## Hi, I'm Akshit Malik

I build the data models, pipelines and CI/CD that turn messy operational data into metrics people can trust, and I add LLMs where an evaluation shows they beat the rules. **Data & Analytics Engineer** in Atlanta, GA.

I run production Oracle → OneLake ingestion on Microsoft Fabric, designed the 12-fact, 8-dimension constellation schema beneath it, and ship daily Git-based CI/CD for 12+ Power BI semantic models that serve 5,000+ users at Georgia State University. That work is internal. The repositories here are personal projects built in the open.

### Featured projects

**[Revenue & Operations Lakehouse](https://github.com/malikakshit24-web/revenue-ops-lakehouse)**: a Bronze/Silver/Gold lakehouse in dbt that turns 1,067,371 raw retail transactions into a tested star schema and KPI tables. Profiling found overlapping source files and 11,812 duplicate rows; every cleaning rule is tested, and every Gold number reconciles to the layer below. Runs as a scheduled Databricks job: PySpark Auto Loader lands raw files into Delta exactly once, then dbt builds and tests every layer.
`PySpark` `Databricks` `Delta Lake` `dbt` `SQL` `DuckDB` `GitHub Actions`

**14 models · 51 data tests · runs on Databricks and DuckDB with identical results · a failing test skips everything downstream**

**[Forecasting & Segmentation Analysis](https://github.com/malikakshit24-web/forecasting-segmentation)**: weekly revenue forecasting and customer segmentation on that lakehouse's Gold layer. statsmodels and scikit-learn models are tested against naive baselines with time-series cross-validation and a held-out peak season. k-means RFM segments are checked on held-out customers.
`Python` `pandas` `scikit-learn` `statsmodels` `Matplotlib`

| Result | |
|---|---|
| Held-out test MAPE, best model vs naive | **18.0%** vs 24.0% (25% lower error) |
| Customer segments (k = 4), silhouette train / held-out | 0.369 / 0.364 |
| Top segment: share of customers → share of revenue | 19% → **72%** |

**[ClaimExtract](https://github.com/malikakshit24-web/claimextract)**: a document AI API that extracts, validates and routes healthcare claim data from PDFs and scans. A vision LLM returns schema-checked structured output, code (not the model) re-checks every total and code, and anything uncertain goes to a human review queue. An evaluation harness compares it with an OCR + rules baseline and counts silent errors: wrong values that passed every check.
`Python` `LLM` `Claude vision` `structured outputs` `evaluation` `FastAPI` `Pydantic` `PostgreSQL` `Docker`

| On 100 noisy synthetic scans | OCR + rules | Vision LLM |
|---|---|---|
| Documents extracted exactly | 2% | **98%** |
| Documents sent to human review | 96% | **25%** |
| Injected defects caught | 23 / 23 | 23 / 23 |
| Silent errors (wrong value passed every check) | 3 | **1** |
| Cost per document | $0 | $0.025 |

### Currently building

**ClaimLedger**: a double-entry ledger for healthcare claim payments that recreates messy real-world remittance data on purpose, then proves every discrepancy is caught. It uses FastAPI, PostgreSQL, property-based tests and reconciliation against bank deposits.

### What I've delivered at work

5+ years in data engineering and BI. Highlights:

- **Cut a nightly warehouse batch from ~4 hours to 1.5** by tuning stored procedures, packages and query plans, which brought it inside the morning refresh window.
- **Ship daily Git-based CI/CD** for 12+ shared semantic models and 40+ reports used by 5,000+ people, across Dev, QA and Prod.
- **Built an LLM-powered data observability service** (Python, Azure OpenAI) that checks executive reports against freshness SLAs and alerts the data team.
- **Automated release regression testing across 100+ reports** with a Python framework that checks published numbers against their source queries before promotion.
- **Cut processing latency 20%** for an application serving 1,000+ users by refactoring its MySQL schemas and stored procedures.
- **Resolved 350+ data and API incidents** in Oracle-backed Java services, including regulated clinical-trial platforms for a pharmaceutical client.

M.S. Information Systems · Microsoft Certified: Power BI Data Analyst Associate (PL-300)

### Toolkit

- **SQL & modeling:** Oracle SQL, PL/SQL, MySQL, MongoDB · star schema and fact constellation design · SCD · window functions
- **Lakehouse & pipelines:** Microsoft Fabric (OneLake, Direct Lake, Data Factory) · Databricks · Delta Lake · dbt · medallion architecture · ETL/ELT
- **Semantic layer & BI:** Power BI semantic models · DAX · Power Query (M) · RLS/RBAC · Power BI REST API
- **AI & ML:** LLM APIs (Claude, Azure OpenAI) · vision document extraction · structured outputs · evaluation sets and baselines · human-in-the-loop review · scikit-learn · statsmodels · forecasting and clustering
- **Python & engineering:** pandas · NumPy · PySpark · FastAPI · Pydantic · Docker · REST APIs
- **Delivery & quality:** Git-based CI/CD across Dev/QA/Prod · automated regression testing · freshness SLAs · reconciliation · column-level lineage

### Contact

[LinkedIn](https://www.linkedin.com/in/akshitmalik/) · malikakshit24@gmail.com
