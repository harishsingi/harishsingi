# Harish Reddy Singi Reddy

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=2F81F7&center=true&vCenter=true&width=500&lines=Senior+Data+Engineer;Python+%E2%80%A2+SQL+%E2%80%A2+PySpark+%E2%80%A2+AWS;Lakehouses+%E2%80%A2+ETL+%E2%80%A2+ML+on+data)](https://git.io/typing-svg)

[![Senior Data Engineer](https://img.shields.io/badge/Senior%20Data%20Engineer-7%2B%20yrs-blue?style=for-the-badge)](https://github.com/harishsingi)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/harishsingi)
[![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://github.com/harishsingi)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)](https://github.com/harishsingi)
[![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)](https://github.com/harishsingi)

> I build data pipelines that business teams can trust: governed, quality-checked, and tied to a clear outcome.

<details>
<summary><b>About me</b></summary>

<br>

Senior Data Engineer with 7+ years building production data pipelines, lakehouses, and analytics platforms.

- End-to-end ownership: ingestion, transformation, orchestration, quality checks, and the analytics layer on top
- I care about the boring parts that make data usable: contracts, tests, monitoring, and on-call ownership
- I mentor junior data engineers and I like turning messy, real-world data into something a team can decide on

</details>

<details>
<summary><b>What I do best</b></summary>

<br>

| Area | What that means in practice |
|---|---|
| Lakehouses | Hive to Apache Iceberg migrations, snapshot time travel, Spark at petabyte scale |
| Pipelines | PySpark, Airflow, AWS Glue, EMR, Lambda, S3, Athena, Kafka, Kinesis |
| Modelling | Dimensional modelling, SCD Type 1/2, dbt, Trino, governed gold layers |
| ML on data | Demand forecasting, fraud and risk scoring, BERT classification for customer topics |
| Platform | Terraform, Docker, GitHub Actions CI/CD, CloudWatch, data quality frameworks |

</details>

## 📊 GitHub stats

![Harish's GitHub stats](https://github-readme-stats.vercel.app/api?username=harishsingi&show_icons=true&theme=default&hide_border=true&count_private=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=harishsingi&layout=compact&theme=default&hide_border=true&count_private=true)

## 🛠️ Stack at a glance

[![My Skills](https://skillicons.dev/icons?i=python,aws,apachekafka,terraform,docker,git,githubactions,snowflake,postgres,mysql,linux&theme=light)](https://skillicons.dev)

## 🧭 How a pipeline I build looks

This is my base platform architecture, the standard blueprint every project starts from, covering all sources and both consumption paths, unless a pipeline needs a specific change.

**Interactive version, on GitHub Pages:** [harishsingi.github.io/harishsingi](https://harishsingi.github.io/harishsingi/) — full explorer with Before / After flows, no external site.

**Live portfolio:** [harishsingi.github.io/harishsingi/portfolio](https://harishsingi.github.io/harishsingi/portfolio/) — projects fetched live from GitHub, methods field guide, and a guided portfolio assistant.

![Base platform pipeline — Before / After](docs/architecture/generic-pipeline-elaborated.svg)

Hover any component to see what it is and why it is needed.
<details>
<summary><b>Gate + semantic layer — click to expand the 4 steps</b></summary>

Collapsed, this is just: Sources -> Gate: schema + DQ -> Glue source layer -> PySpark transforms -> Prepared tables

1. Sources land — APIs, SQL databases, MySQL, files, MFT and SFTP, single or multi-source per use case.
2. The gate runs schema and data quality checks; failures are quarantined, nothing bad lands.
3. Glue loads data as-arrived with full fidelity, replayable, nothing lost.
4. PySpark transformations join, clean and dedupe, applying business rules once, here.

Promoted next into the Iceberg semantic layer with row, table and field filter packages, feeding dashboards and SQL/REST access.
</details>

### Earlier issues, risk, and impact after

| Aspect | Detail |
|---|---|
| Earlier issues | One source pulled by hand, so the pipeline only worked for one use case; no schema or quality gate, so bad data landed and broke downstream tables; transforms run by hand in no fixed order, so results were hard to repeat; tables scattered with no model, so teams built their own conflicting versions; dashboards queried raw data directly; no monitoring, so failures were found by users. |
| Risk | One bad file could break every downstream table; one upstream change could break every dashboard; failures were found by users, after decisions were already made on bad data. |
| Impact after | Every source passes the same gate, so bad data is quarantined before it lands; the medallion layers give one version of the truth; the same gold layer feeds both BI dashboards and ML features, so the two never drift apart; Airflow orchestration, daily DQ checks and CloudWatch monitoring catch failures first. |


![Pipeline at a glance](docs/architecture/pipeline-clipart.svg)
![Streaming at a glance](docs/architecture/streaming-clipart.svg)

![Base platform architecture](docs/architecture/base-platform-architecture.svg)

```mermaid
flowchart LR
    A[Sources<br/>APIs, files, events, CRM] --> B[Ingestion<br/>Glue / Kafka / Kinesis]
    B --> C[Bronze<br/>Raw, immutable]
    C --> D[Silver<br/>Cleaned, validated, DQ checks]
    D --> E[Gold<br/>Dimensional, SCD 1/2]
    E --> F[BI dashboards<br/>QuickSight / Power BI]
    E --> G[ML features<br/>Forecasting / risk scoring]
    D -.-> H[Alerts<br/>CloudWatch, on-call]
```

<details>
<summary><b>🏗️ Base architecture, step by step</b></summary>

<br>

1. **Ingest:** Glue downloaders, Kafka, or Kinesis land data raw and immutable, per source.
2. **Bronze:** raw JSON or files, schema checked on the way in.
3. **Silver:** cleaned and validated, duplicates removed, quality checks before anything moves on.
4. **Gold:** dimensionally modelled, SCD Type 1/2, governed with access controls.
5. **Consume:** the same gold layer feeds BI dashboards and ML features, so the two never drift apart.
6. **Operate:** daily DQ checks on the latest timestamp, alerts if no new data, on-call ownership.

</details>

## 📈 Activity

![Harish's activity graph](https://github-readme-activity-graph.vercel.app/graph?username=harishsingi&theme=github-compact&hide_border=true)

<details>
<summary><b>🔍 Project deep dives, click to open</b></summary>

<br>

- **AWS pipeline starter kit:** Glue job, Lambda validator, Athena queries, Terraform for the whole stack, data quality checks before anything lands in gold.
- **Iceberg lakehouse:** Hive tables migrated to Iceberg, snapshot time travel to roll back a bad load, Airflow orchestrating the migration in stages.
- **Demand forecasting:** lag and rolling features, seasonal patterns, backtest on the last 90 days with no leakage, plain-English driver summary per product.
- **Credit fraud risk:** feature store style inputs, a transparent scoring model, and a score entry point you can run on a single record.
- **People analytics:** lifecycle data into governed layers, row and column level access controls, attrition and headcount reporting.
- **Incentive analytics:** heavy Snowflake transformations, tiering by historic patterns, dashboard-ready gold table.
- **Salesforce CRM ingestion:** Glue downloaders, SRC overwrites that day, PRE upserts with dedupe on record Id, SEM applies deletes via is_deleted, and a target-timestamp catch-up that self-heals after outages.
- **Data quality validation:** rules as config, schema, null, duplicate, range and freshness checks before data lands in gold, failed records quarantined, pass/fail report and alerts.

</details>

<details>
<summary><b>💬 Ask me about</b></summary>

<br>

- Lakehouse migrations, Hive to Iceberg, and when not to migrate
- Data quality that actually catches bad loads before dashboards do
- Dimensional modelling, SCD Type 1/2, and gold layer design
- PySpark performance tuning and Airflow orchestration
- Demand forecasting and fraud scoring on real, messy data

</details>

## Featured projects

The base architecture above is the main one. Each project below is one application of it — click a project to explore that project's own architecture, including its Before / After and its expandable sub-levels. Every repo runs locally with synthetic data, no setup beyond Python.

| Project | Try it | What it demonstrates |
|---|---|---|
| [aws-data-pipeline-starter-kit](https://github.com/harishsingi/aws-data-pipeline-starter-kit) | `make demo` | Production-grade AWS pipeline: Glue, EMR, Lambda, S3, Athena, Terraform, Docker, data quality |
| [hive-to-iceberg-lakehouse](https://github.com/harishsingi/hive-to-iceberg-lakehouse) | `python -m src.migrate` | Lakehouse migration, snapshot time travel, Spark, Airflow orchestration |
| [demand-forecasting-ml](https://github.com/harishsingi/demand-forecasting-ml) | `python -m src.score` | ML demand forecasting: feature engineering, backtesting, plain-English driver summary |
| [credit-fraud-risk-model](https://github.com/harishsingi/credit-fraud-risk-model) | `python -m src.score` | Fraud and risk scoring for credit eligibility decisions |
| [people-analytics-warehouse](https://github.com/harishsingi/people-analytics-warehouse) | `python -m src.build` | Governed HR warehouse: lifecycle data, SCD 1/2, attrition and headcount reporting, access controls |
| [incentive-analytics-snowflake](https://github.com/harishsingi/incentive-analytics-snowflake) | `python -m src.build_gold` | Snowflake-style transformations for incentive dashboards, invoice and cost reporting |
| [salesforce-crm-ingestion](https://github.com/harishsingi/salesforce-crm-ingestion) | `python -m src.src_to_pre` | Salesforce CRM ingestion: SRC/PRE/SEM, dedupe on record Id, deletes via is_deleted, self-healing incremental loads |
| [data-quality-validation-framework](https://github.com/harishsingi/data-quality-validation-framework) | `python -m src.run_validation` | Data quality validation: rules as config, schema/null/duplicate/range/freshness checks, quarantine, pass/fail reporting |
| [spark-performance-tuning](https://github.com/harishsingi/spark-performance-tuning) | `spark-tuning-run` | Spark tuning analysis: partition skew, shuffle sizing, broadcast vs shuffle join advice, validation + quarantine |
| [snowflake-analytics-patterns](https://github.com/harishsingi/snowflake-analytics-patterns) | `snowflake-patterns-build` | Warehouse analytics patterns: staging, incremental merge, daily revenue mart, warehouse operating notes |
| [api-ingestion-service](https://github.com/harishsingi/api-ingestion-service) | `api-ingestion-run` | API ingestion: paginated fetch with retries and backoff, schema validation, quarantine, watermark |
| [ci-cd-data-pipelines](https://github.com/harishsingi/ci-cd-data-pipelines) | `bash ci/run_ci.sh` | CI/CD for data pipelines: schema contracts, quality gates, quarantine with reasons, deterministic artifact manifests |
| [pyspark-medallion-lakehouse](https://github.com/harishsingi/pyspark-medallion-lakehouse) | `medallion-run --generate` | Databricks-style medallion lakehouse: Auto Loader-style ingestion, PySpark Bronze/Silver/Gold, Unity Catalog layout, star-schema gold marts |
| [data-observability-monitoring](https://github.com/harishsingi/data-observability-monitoring) | `python -m data_observability` | Data observability: freshness, volume, schema-drift, null-rate and SLA checks with severity-based alert routing |
| [dbt-databricks-deployment](https://github.com/harishsingi/dbt-databricks-deployment) | `python -m dbt_deploy plan` | dbt deployment: branch policy, main-only production deploys, scheduled jobs with service-token hygiene, semantic metrics and lineage |
| [kinesis-stream-processing](https://github.com/harishsingi/kinesis-stream-processing) | `python -m kinesis_stream` | Stream processing: per-shard checkpointing, watermark with allowed lateness, idempotent versioned sink, quarantine with reasons |
| [snowflake-cost-governance](https://github.com/harishsingi/snowflake-cost-governance) | `python -m snowflake_cost` | Warehouse cost governance: sizing advice from queue/spill evidence, auto-suspend/resume policy, resource-monitor coverage, cost attribution, RBAC review |
| [delta-lake-time-travel](https://github.com/harishsingi/delta-lake-time-travel) | `python -m delta_time_travel` | Versioned table: JSON transaction log, time travel by version or timestamp, restore that rolls a bad load back as a new commit, atomic schema validation, optimistic concurrency |
| [llm-data-automation](https://github.com/harishsingi/llm-data-automation) | `python -m llm_data_automation` | LLM-assisted data automation: deterministic gates first, redacted LLM triage with audit log, human approval before any action, cross-source reconciliation, MCP-style tools, n8n-style workflow export |
| [fleet-telemetry-reliability-analytics](https://github.com/harishsingi/fleet-telemetry-reliability-analytics) | `python -m fleet_telemetry` | Fleet telemetry reliability: micro-batch ingestion with checkpointing, validation and quarantine, transparent failure-risk scoring with top driver, maintenance windows, fleet drift checks |
| [lead-scoring-pipeline](https://github.com/harishsingi/lead-scoring-pipeline) | `python -m lead_scoring` | Lead scoring: point-in-time features with leakage guard, interpretable logistic model, per-lead driver explanations, PSI drift monitoring, quarantine |
| [lending-risk-analytics](https://github.com/harishsingi/lending-risk-analytics) | `python -m lending_risk` | Lending portfolio analytics: vintage cumulative defaults, roll-rate transitions, 30+/60+/90+ delinquency curves, grade and purpose segmentation, DQ gates and quarantine |
| [kubernetes-data-pipelines](https://github.com/harishsingi/kubernetes-data-pipelines) | `python -m k8s_data_pipelines` | Kubernetes data pipelines: workload-driven Job and HPA planning, deterministic manifest rendering, Airflow pod-per-step orchestration sketch, validated local ETL with quarantine |
| [causal-inference-experiments](https://github.com/harishsingi/causal-inference-experiments) | `python -m causal_inference` | Causal inference: difference-in-differences with placebo pre-trend check, synthetic control with simplex weights, A/B tests separating statistical and practical significance, validation and quarantine |
| [nlp-text-classification](https://github.com/harishsingi/nlp-text-classification) | `python -m nlp_text_classification` | NLP text classification: TF-IDF + Naive Bayes topic and sentiment models with per-token explanations, low-confidence review routing, PSI drift checks, BERT fine-tuning sketch, validation and quarantine |
| [bi-migration-quicksight](https://github.com/harishsingi/bi-migration-quicksight) | `python -m bi_migration` | BI migration toolkit: legacy dashboard inventory, complexity scoring, retire-or-migrate disposition, visual mapping with unsupported visuals named, wave planning, legacy vs rebuilt parity validation, quarantine |
| [datadog-infra-observability](https://github.com/harishsingi/datadog-infra-observability) | `python -m infra_observability` | Datadog-style infra observability for data pipelines: per-host pod monitors (CPU, memory, restarts), ETL and DAG failure monitors, log aggregation with per-service error rates, custom metrics with duration percentiles, pipeline success SLO with error budget, dashboard-as-code spec, validation and quarantine |
| [qlik-to-quicksight-migration-agent](https://github.com/harishsingi/qlik-to-quicksight-migration-agent) | `python -m qlik_migration_agent` | AI multi-agent Qlik to QuickSight migration: inventory, assessment and KB-driven mapping agents, set analysis to calculated fields, unsupported constructs named, parity validation, human approval gate, dry-run deploy plan, Step Functions and Bedrock deployment definitions |

> These repos are clean-room portfolio recreations of production work. All data is synthetic, and no proprietary code, data, schema names, or internal system details from any employer are included.

<details>
<summary><b>Core stack</b></summary>

<br>

- **Languages:** Python, SQL, PySpark, C
- **AWS:** Glue, EMR, Lambda, S3, Athena, CloudWatch, Step Functions
- **Data platform:** Apache Iceberg, Apache Spark, Airflow, Databricks, Snowflake, dbt, Trino, Kafka, Kinesis
- **Engineering:** Terraform, Docker, GitHub Actions CI/CD, Git, data quality frameworks, dimensional modelling (SCD Type 1/2)
- **BI and ML:** QuickSight, Power BI, demand forecasting, fraud and risk models, BERT classification

</details>

<details>
<summary><b>Education</b></summary>

<br>

- MS, Business Analytics, concentration in Data Engineering and Infrastructure
- Bachelor's, Computer Science

</details>

## Get in touch

- Email: sharishreddy.2023@gmail.com
- Open to relocate anywhere in the USA
- 🌱 Currently exploring: streaming ingestion, data observability, and agentic data infrastructure
