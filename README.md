<div align="center">

<img src="assets/banner.png" alt="Eric B. Grynspan, Data Engineer, Healthcare and Financial Data" width="100%" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Eric%20Grynspan-0A66C2?style=flat-square)](https://www.linkedin.com/in/ericgrynspan/) [![Site](https://img.shields.io/badge/Site-ericg1212.github.io-1f2937?style=flat-square)](https://ericg1212.github.io/)

</div>

---

I build data pipelines from ingestion through controls, tests, and monitoring, with production experience across healthcare and finance. At Siemens I ran the financial ETL behind month-end reporting and cut it from 4-6 hours to 30 minutes.

### How I work

| | |
|:--|:--|
| **Deterministic first, AI where it earns its cost** | Rules resolve ~85% of claims with no model call; the LLM takes only the ambiguous and high-value cases, at $0.0119 per claim measured live |
| **Impact proven against a control** | A 10% holdout arm measures lift against a baseline instead of asserting it; drift monitoring trips a kill-switch when results degrade |
| **Audit-ready by design** | Every automated action records the rule behind it; every AI output is cross-checked and routed to trusted or review with a stated reason |
| **Production discipline** | 600+ automated tests · CI and CodeQL on every repo · idempotent MERGE loads · dead-letter queue with durable quarantine |
| **End-to-end ownership** | Design, build, testing, deployment, and monitoring on all four pipelines below |

---

### Selected work

![Three projects, one claim lifecycle: Cleared before submission, Denied after a denial, Trust but Verify wherever AI touches data](assets/series.png)

<table>
<tr>
<td width="50%"><a href="https://github.com/ericg1212/agentic-rcm-pipeline"><img src="assets/cleared.png" alt="Cleared: stops claim denials before submission" /></a></td>
<td width="50%"><a href="https://github.com/ericg1212/healthcare-claims-pipeline"><img src="assets/denied.png" alt="Denied: finds which denied claims are fixable" /></a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/ericg1212/ai-healthcare-pipeline"><img src="assets/trust.png" alt="Trust but Verify: makes AI-enriched clinical records auditable" /></a></td>
<td width="50%"><a href="https://github.com/ericg1212/sharpe-premium-pipeline"><img src="assets/sharpe.png" alt="Sharpe Premium: AI builders vs AI buyers on risk-adjusted return" /></a></td>
</tr>
</table>

> Cleared stops denials before submission &nbsp;→&nbsp; Denied finds which past denials are fixable &nbsp;→&nbsp; Trust but Verify governs the AI that touches the records

#### [Cleared: Agentic RCM Prevention Pipeline](https://github.com/ericg1212/agentic-rcm-pipeline)

> Streams claims through a deterministic rules gate before submission; an LLM handles only the edge cases, and every action is audit-logged with the rule behind it.

| | |
|:--|:--|
| **Result** | A deterministic rules gate clears ~85% of claims with no LLM call; Claude tool-use handles the rest, and every action is audit-logged |
| **Proof** | 10% holdout control arm · intervention vs. control lift · $0.0119/claim measured live · 316 tests · CI green |
| **Stack** | Apache Kafka (KRaft) · LLM tool-use · Snowflake · dbt · Dagster · Python |

#### [Denied: Healthcare Claims Intelligence Pipeline](https://github.com/ericg1212/healthcare-claims-pipeline)

> Separates denials with a fixable upstream cause from the catch-all bucket, so teams fix root causes instead of reworking claims one at a time.

| | |
|:--|:--|
| **Result** | 257K denied claims sorted by cause · $1.2M+ systematic denied amount (modeled) · 51.9% denial rate across 495K claims |
| **Proof** | 12 dbt models · 73 dbt tests · RAW → staging → mart in Snowflake |
| **Stack** | Synthea FHIR R4 · Python · Snowflake · dbt · Dagster |

#### [Trust but Verify: Clinical AI Governance Engine](https://github.com/ericg1212/ai-healthcare-pipeline)

> LLM enrichment is cross-checked by a deterministic rules engine and an LLM-as-Judge blind audit, so no model grades its own work.

| | |
|:--|:--|
| **Result** | 25,958 source rows across 226 patients · 6 enrichment categories · 6 rules-engine domains |
| **Proof** | LLM-as-Judge blind audit · confidence-threshold routing · prompt caching |
| **Stack** | FHIR R4 · Python · Snowflake · dbt · Dagster · LLM API · Pydantic |

#### [Sharpe Premium: Own the Model, Own the Returns](https://github.com/ericg1212/sharpe-premium-pipeline)

> Four Airflow DAGs load market, SEC filing, and macro data into a partitioned S3 lake, queried through Glue and Athena and surfaced in Power BI.

| | |
|:--|:--|
| **Result** | Four Airflow pipelines feed market prices, SEC 10-K filings, and FRED macro data into a Power BI dashboard |
| **Proof** | 184 pytest tests · moto AWS mocking · GitHub Actions CI/CD · Terraform IaC |
| **Stack** | Airflow · S3 (Parquet/Snappy) · Glue · Athena · Power BI · Terraform |

---

### Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Dagster](https://img.shields.io/badge/Dagster-4F4FE6?style=flat-square)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
