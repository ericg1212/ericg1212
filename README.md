<div align="center">

<img src="assets/banner.png" alt="Eric Grynspan, Data Engineer: I build data pipelines that catch claim and payment errors before they cost money." width="100%" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Eric%20Grynspan-0A66C2?style=flat-square)](https://www.linkedin.com/in/ericgrynspan/) [![Site](https://img.shields.io/badge/Site-ericg1212.github.io-1f2937?style=flat-square)](https://ericg1212.github.io/)

</div>

---

Data Engineer with extensive production data experience across healthcare and finance. I build audit-ready pipelines in Python, SQL, Snowflake, and dbt, with deterministic controls that catch claim errors before submission, backed by 600+ automated tests across the four systems below. Earlier, at Siemens, I ran the financial ETL behind month-end reporting and cut it from 4-6 hours to 30 minutes.

---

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

> Denied classifies denials retrospectively &nbsp;→&nbsp; Cleared prevents them in real time &nbsp;→&nbsp; Trust but Verify governs the AI that touches the records

#### [Cleared: Agentic RCM Prevention Pipeline](https://github.com/ericg1212/agentic-rcm-pipeline)

> Intercepts claims before submission instead of analyzing denials after the fact — a deterministic NCCI gate plus LLM tool-use prevent the two largest denial root causes at the source.

| | |
|:--|:--|
| **Stack** | Apache Kafka (KRaft) · LLM tool-use · Snowflake · dbt · Dagster · Python |
| **Result** | A rules gate clears ~85% of claims with no LLM call; Claude tool-use handles the rest and every action is audit-logged |
| **Proof** | 10% holdout control arm · intervention vs. control lift · $0.0119/claim measured live · 316 tests · CI green |

#### [Denied: Healthcare Claims Intelligence Pipeline](https://github.com/ericg1212/healthcare-claims-pipeline)

> Sorts 257K denied claims into systematic denials with a defined upstream fix vs. the default CARC 16 bucket — where the remediation path differs for each.

| | |
|:--|:--|
| **Stack** | Synthea FHIR R4 · Python · Snowflake (RAW → staging → mart) · dbt · Dagster |
| **Scale** | 495K total claims · 51.9% denial rate · $1.2M+ systematic denied amount · 12 dbt models · 73 tests |
| **RWE** | T2D/CKD cohort · 104 patients · 54.8% metformin utilization |

#### [Trust but Verify: Clinical AI Governance Engine](https://github.com/ericg1212/ai-healthcare-pipeline)

> Dual-validation AI governance — LLM enrichment cross-validated by a deterministic rules engine. Every record routes to Gold (trusted) or Review (explainable reason). No black-box outputs.

| | |
|:--|:--|
| **Stack** | FHIR R4 · Python · Snowflake · dbt · Dagster · LLM API · Pydantic |
| **Design** | LLM-as-Judge blind audit · prompt caching · confidence threshold routing |
| **Data** | 226 patients · 25,958 source rows · 6 enrichment categories · 6 rules engine domains |

#### [Sharpe Premium: Own the Model, Own the Returns](https://github.com/ericg1212/sharpe-premium-pipeline)

> Proprietary AI builders generate a **+92.0% Sharpe ratio premium** over third-party integrators (directional) across 10 major tech stocks — visualized in an interactive Power BI dashboard.

| | |
|:--|:--|
| **Stack** | Airflow · S3 · Glue · Athena · Power BI · Terraform · GitHub Actions |
| **Storage** | Hive-partitioned S3 data lake · Parquet/Snappy · Glue catalog · serverless Athena |
| **Quality** | 184 pytest unit tests · moto AWS mocking · GitHub Actions CI/CD · Terraform IaC |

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
