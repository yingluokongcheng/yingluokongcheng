# Chenghao (Kris) Fan

**Data Analytics · Product Analytics** | SQL · Python · Experimentation

I’m pursuing an M.A. in Statistics at Columbia University and seeking **2027 Data Analyst and Product Analyst roles**. I focus on purchase funnels, experimentation, and customer retention.

**One-page business cases**

- **GA4** · [Can we trust the purchase funnel?](https://github.com/yingluokongcheng/ga4-event-quality-sql/blob/main/docs/BUSINESS_CASE.md)
- **Hillstrom** · [Did the emails increase purchases?](https://github.com/yingluokongcheng/hillstrom-email-incrementality/blob/main/docs/BUSINESS_CASE.md)
- **Olist** · [Should regional buying patterns guide retention?](https://github.com/yingluokongcheng/olist-repeat-purchase/blob/main/docs/BUSINESS_CASE.md)

## [GA4](https://github.com/yingluokongcheng/ga4-event-quality-sql) · Auditing an e-commerce funnel with SQL

**[Explore the interactive GA4 case](https://yingluokongcheng.github.io/ga4-event-quality-sql/)**

I used DuckDB SQL to reconstruct 360,129 sessions from 4.3 million events in a third-party GA4 extract. Among 4,848 sessions with a recorded purchase, **42.7% lacked the full sequence** of product view → cart → checkout → purchase in strict timestamp order.

On 18 days, the data showed purchases but no add-to-cart events. I’d check tracking and export logs before recommending a checkout redesign.

[Funnel SQL](https://github.com/yingluokongcheng/ga4-event-quality-sql/blob/main/sql/02_paths.sql) · [SQL walkthrough](https://github.com/yingluokongcheng/ga4-event-quality-sql/blob/main/docs/SQL_WALKTHROUGH.md) · [Dashboard preview (Chinese)](https://github.com/yingluokongcheng/ga4-event-quality-sql/blob/main/reports/screenshots/purchase-paths.png)

## [Hillstrom](https://github.com/yingluokongcheng/hillstrom-email-incrementality) · Measuring the effect of email on purchases

**[Explore the interactive Hillstrom case](https://yingluokongcheng.github.io/hillstrom-email-incrementality/)**

I analyzed 64,000 records from a historical three-arm experiment. Compared with no email, the estimated two-week increase per 10,000 assignments was **68 additional purchasers** for the men’s merchandise email and **31** for the women’s merchandise email.

Both adjusted 97.5% confidence intervals were above a hypothetical benchmark of 10 per 10,000. I’d check margins, contact costs, and unsubscribes before expanding either campaign.

[Study design](https://github.com/yingluokongcheng/hillstrom-email-incrementality/blob/main/docs/STUDY.md) · [Analysis code](https://github.com/yingluokongcheng/hillstrom-email-incrementality/blob/main/scripts/analyze.py)

## [Olist](https://github.com/yingluokongcheng/olist-repeat-purchase) · Predicting repeat purchases

Of 51,981 customers, 567 had another order approved within 90 days of first delivery. State-level category mix showed **no consistent predictive gain**. Later comparisons reused the evaluation set and remain exploratory.

[Experiment history](https://github.com/yingluokongcheng/olist-repeat-purchase/blob/main/docs/experiment_history.md) · [Model results](https://github.com/yingluokongcheng/olist-repeat-purchase/blob/main/reports/v3/metrics.csv) · [Model comparison code](https://github.com/yingluokongcheng/olist-repeat-purchase/blob/main/analysis/v3/run_fixed.py)

## [TransE](https://github.com/yingluokongcheng/transe-link-prediction) · Knowledge graph link prediction

This PyTorch project compares L1 and L2 distances. The reported rankings cover only the first 100 test triples in an FB15k-237 subset.

[Evaluation protocol](https://github.com/yingluokongcheng/transe-link-prediction/blob/main/docs/EXPERIMENTS.md) · [Ranking code](https://github.com/yingluokongcheng/transe-link-prediction/blob/main/src/evaluate.py)

**Academic background** · Advanced Machine Learning track at Columbia University. B.A. in Mathematics/Actuarial Science with a minor in Computer Science from the University of Connecticut.
