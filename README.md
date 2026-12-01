# Douglas Geraldi
 
Applied data scientist and data analyst with a power systems and energy background. I have 15 years in the energy sector, from utility metering and data management at CPFL to joining a solar company as an early partner and scaling it through 100+ delivered projects. I build Python models that turn operational data into decisions, and I have run the business those decisions affected.
 
Based in Brazil (UTC-3). Open to remote Data Analyst and Applied Data Scientist roles worldwide, with a focus on energy, utilities, climate, and industrial analytics.
 
---
 
## What the projects found
 
| Project | The question | The answer |
|---|---|---|
| **[ons_forecast](https://github.com/dogeraldi05/ons_forecast)** | Does a machine learning model actually beat a well-chosen naive baseline? | Yes, but modestly: **+8.9%** skill overall, **+29.2%** on the largest subsystem |
| **[beyond-automl](https://github.com/dogeraldi05/beyond-automl)** | Does the model with the best AUC make the best business decision? | No. **AUC 0.845 → BRL 10.5M**, while **AUC 0.935 → BRL 4.6M** |
| **[PV-anomaly-detection](https://github.com/dogeraldi05/PV-anomaly-detection)** | Which solar inverters lost energy, why, and how much? | Alarms reliable from **~10% loss**, validated on **22 inverters** |
| **[solar-rag](https://github.com/dogeraldi05/solar-rag)** | Can a small RAG know when to stay silent? | **7/7** hit@3, **MRR 1.00**, **2/2** out-of-scope questions refused |
 
Every project states its own limitations. That part is not decoration.
 
---
 
## Featured projects
 
### [beyond-automl](https://github.com/dogeraldi05/beyond-automl) — the best AUC is not the best decision
 
![AUC versus business impact across 20 trained models](https://raw.githubusercontent.com/dogeraldi05/beyond-automl/main/assets/auc_vs_impact.png)
 
An LLM reads only an aggregated profile of a telecom dataset (7,043 customers, never the rows) and proposes business problems. Code guardrails validate each one, 20 models are trained, and the winner is picked by profit over a no-model baseline instead of by AUC.
 
<details>
<summary>More</summary>
- Live run with DeepSeek via OpenRouter for **US$ 0.003**: churn wins (AUC 0.845, BRL 10.5M per cycle) over the highest-AUC model (contract conversion, 0.935, BRL 4.6M).
- Guardrails mapped to real generative-AI failure modes: invented columns, implausible values, biased targets, undeclared leakage, and privacy.
- A demo with a deliberately flawed LLM response shows them working: 3 of 8 problems rejected, and a model with AUC 1.000 flagged as a leak and sent to human review.
- Profit-optimal threshold per model, recall-gap check across sensitive groups, Streamlit dashboard, pytest.
- **Limits:** the ranking depends on the LLM's value assumptions, the threshold is tuned on the test set, and targets are propensity proxies.
Stack: Python, pandas, scikit-learn, XGBoost, LightGBM, OpenRouter, Streamlit, pytest.
 
</details>
---
 
### [ons_forecast](https://github.com/dogeraldi05/ons_forecast) — forecasting daily peak electricity demand
 
![Seven-day-ahead forecast against actual demand on the held-out period](https://raw.githubusercontent.com/dogeraldi05/ons_forecast/main/docs/figures/05_holdout_se.png)
 
Daily peak demand for Brazil's national grid, on ONS open data. The feature layer is SQL on DuckDB, with every window at least 7 days old so nothing leaks at a 7-day horizon.
 
<details>
<summary>More</summary>
- Walk-forward cross-validation over five folds, plus a holdout touched once.
- **+8.9%** skill over the seasonal naive across subsystems, **+29.2%** on Southeast/Midwest.
- The same pipeline runs on CSV and Parquet, with the trade-off measured rather than asserted: 358 KB vs 138 KB on disk, ~1,400 ms vs ~30 ms ingestion, typed on read or not.
- A 2027 long-horizon forecast using a linear trend per subsystem times an XGBoost seasonal ratio, backtested at **+24.4%** over the annual naive.
- **Limits:** no weather data, three years of history, point forecasts only, and a linear trend fitted on under three years.
Stack: DuckDB, SQL, Python, pandas, XGBoost, matplotlib.
 
</details>
---
 
### [PV-anomaly-detection](https://github.com/dogeraldi05/PV-anomaly-detection) — which inverters lost energy, and why
 
![Inverters ranked by energy lost, with probable cause](https://raw.githubusercontent.com/dogeraldi05/PV-anomaly-detection/main/figures/ranking.png)
 
Each inverter is compared against a weather baseline learned from its own history. Plant-level events, such as a grid trip, are separated from individual faults, and alarms carry a probable cause and the energy lost in kWh.
 
<details>
<summary>More</summary>
- Four detection rules: zero output in daylight, missing data, new fault, and chronic underperformance.
- A step report that dates the day a lasting drop started, such as a string opening.
- **17 automated tests** with pytest.
- Validated on a synthetic plant with injected faults and on two public plants (22 inverters, 34 days).
- **Limits:** daily alarms are reliable from about 10% loss, the step report catches about 5%, and the real-data validation has no labelled faults.
Stack: Python, pandas, scikit-learn, matplotlib, pytest.
 
</details>
---
 
### [solar-rag](https://github.com/dogeraldi05/solar-rag) — a RAG that refuses to guess
 
A retrieval-augmented generation pipeline in about 150 lines of Python, on a small photovoltaic corpus. It cites its sources, and says it could not find something rather than inventing an answer.
 
<details>
<summary>More</summary>
- Hybrid search: BM25 plus dense embeddings, merged with Reciprocal Rank Fusion, with an optional reranker.
- Abstention threshold calibrated on sample questions, sitting between the highest off-topic similarity (0.45) and the lowest answerable one (0.69).
- Answers with numbered citations, through any OpenAI-compatible model or as extracted passages.
- Evaluation: hit rate@3 **7/7**, MRR **1.00**, out-of-scope refused **2/2**.
- **Limits:** a tiny demo corpus, section-based chunking, in-memory index.
Stack: Python, sentence-transformers, NumPy.
 
</details>
---
 
## Other projects
 
- **[OutagesUSA_1](https://github.com/dogeraldi05/OutagesUSA_1)** — PySpark analysis of 77,000+ US power outage records (2023). Random Forest to classify outage events, Linear Regression to predict duration.
- **[etl-toolkit-test01](https://github.com/dogeraldi05/etl-toolkit-test01)** — small ETL utilities and studies on retry strategies, timing, and decorators.
---
 
## Skills
 
| Area | Tools |
|---|---|
| Programming and data | Python (pandas, NumPy, scikit-learn, XGBoost, matplotlib), SQL (window functions, CTEs), DuckDB, PySpark, Jupyter, Git |
| LLM applications | RAG (hybrid search, reranking, citations, abstention), LLM output validation and guardrails, OpenRouter, sentence-transformers, LangChain |
| Analytics and BI | Power BI, Tableau, Excel (Power Query), dashboards, KPI design |
| Methods | time series forecasting, walk-forward validation, baseline benchmarking, anomaly detection, predictive modeling, exploratory data analysis, data quality |
| Business | P&L ownership, business development, pricing, contract negotiation, commercial forecasting, stakeholder management |
| Domain | photovoltaic performance, power systems, electricity demand, distributed generation, meter data management |
 
---
 
## Background
 
**Entrepreneur and business developer.** Partner at Solstício Energia, where I came in early to lead the electrical engineering side and stayed 10 years running the company from both sides of the table: P&L ownership, business development, pricing and contract negotiation, and a B2B commercial unit I coordinated from 2018 to 2024 with two direct reports. 100+ solar projects delivered, 50+ MWp commissioned, USD 2.5M+ in new business closed.
 
That work is where my analytics habit started. An account scoring model doubled qualified B2B leads in three months. A KPI-driven contract tracking framework over 10+ concurrent contracts cut client disputes by half. Both were built because the business needed them, not as exercises.
 
**Utility engineering.** Metering and data management at CPFL Energia, including the MDM implementation for 25,000+ commercial and industrial customers, and the statistical checks that kept that measurement data trustworthy.
 
**Education.** Electrical Engineering (B.Sc. and M.Sc.) at UNICAMP. MBA in Strategic Business Management at Fundação Getulio Vargas (FGV), one of Brazil's leading business schools. DataCamp Associate Data Scientist.
 
**Languages.** Portuguese (native) and English (full professional).
 
---
 
## Contact
 
[LinkedIn](https://www.linkedin.com/in/douglas-geraldi) · [dogeraldi@gmail.com](mailto:dogeraldi@gmail.com)
