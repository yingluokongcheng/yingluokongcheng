# Chenghao (Kris) Fan

**Statistics · Data Analytics · Machine Learning**

I study Statistics at Columbia University, with a focus on Advanced Machine Learning. My background combines mathematics, actuarial science, and computer science coursework at the University of Connecticut.

I am interested in using data to understand problems, evaluate models, and support decisions. I am seeking 2027 new graduate opportunities in data analytics, data science, and risk analytics.

## Featured projects

### [TransE Link Prediction](https://github.com/yingluokongcheng/transe-link-prediction)

A PyTorch implementation of knowledge graph embeddings with deterministic data preparation, negative sampling, L1/L2 experiments, and raw/filtered ranking evaluation.

- Trace the workflow from data validation to training and model evaluation.
- Run a small synthetic example locally, without downloading a dataset.
- Inspect recorded results with explicit dataset and evaluation limits.

### [Olist Repeat Purchase](https://github.com/yingluokongcheng/olist-repeat-purchase)

An observational study of whether fulfillment experience and regional purchase mix help predict repeat purchases in public Olist data.

- Audit the customer cohort and build historical features using only information available at the time.
- Compare logistic regression, probability calibration, and a fixed LightGBM benchmark, retaining unsuccessful changes.
- Regional features showed no stable incremental benefit; LightGBM did not establish a clear overall advantage. Later comparisons reused the evaluation set and remain exploratory.

### [GA4 Event Quality & Observed Purchase Paths](https://github.com/yingluokongcheng/ga4-event-quality-sql)

A local DuckDB SQL project auditing a third-party GA4 event extract and examining how missing records and tied timestamps affect observed purchase paths.

- Build composite-key sessions and ordered paths with CTEs, inequality joins, conditional aggregation, and correlated subqueries.
- Keep metric denominators explicit, preserve full session histories before filtering, and validate the SQL with semantic tests and a local Streamlit dashboard.
- Retain all 92 dates, including 18 flagged dates. Incomplete paths are not labeled as true churn; the extract cannot establish tracking causes or business uplift.

### [Hillstrom Email Incrementality](https://github.com/yingluokongcheng/hillstrom-email-incrementality)

A reproducible retrospective analysis of a public three-arm email experiment, focusing on experimental design principles and statistical inference.

- Define the assignment-based population, primary outcome, effect estimand, and comparison family; audit allocation ratios, baseline balance, missingness, and identical records.
- Estimate absolute purchase-rate effects with score-based confidence intervals and Bonferroni correction; compare uncertainty with a fixed practical-effect scenario and validate numerical inference independently.
- Keep regional and secondary outcomes exploratory, including intervals crossing zero. Results rely on source and independence assumptions and do not establish profitability, regional heterogeneity, or deployed business uplift.

## Tools and methods

Python · PyTorch · pandas · NumPy · SQL · Excel · Neo4j / Cypher

Experimental design · Statistical inference · Multiple comparisons · Statistical analysis · Time series forecasting · Knowledge graphs · Model evaluation

## Education

- **Columbia University** — M.A. in Statistics, Advanced Machine Learning Track
- **University of Connecticut** — B.A. in Mathematics/Actuarial Science; Minor in Computer Science

I value readable code, reproducible experiments, and clear explanations of what results do—and do not—show.
