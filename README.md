<div align="center">

<img src="assets/banner.png" alt="Eric B. Grynspan, Data Engineer, Healthcare and Fintech" width="100%" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Eric%20Grynspan-0A66C2?style=flat-square)](https://www.linkedin.com/in/ericgrynspan/) [![Site](https://img.shields.io/badge/Site-ericg1212.github.io-1f2937?style=flat-square)](https://ericg1212.github.io/)

</div>

---

I build data pipelines from ingestion through controls, tests, and monitoring, with production experience across healthcare and finance. In production, I ran the financial ETL behind month-end reporting and cut it from 4-6 hours to 30 minutes.

### Engineering highlights

| | |
|:--|:--|
| **Rules before AI** | Rules resolve 87% of claims with no model call in a stress mix with 35% injected violations; the LLM takes only the ambiguous and high-value cases, at about 1.5¢ per claim measured live |
| **Measured results** | A 10% holdout arm is built to measure lift, and none is claimed until it does; drift monitoring trips a kill-switch when denial rates shift |
| **Audit trail** | Every model-scored claim gets an audit record; AI output is cross-checked and routed to trusted or review with a stated reason |
| **Testing and CI** | 700+ automated tests · CI and CodeQL on every repo · idempotent MERGE loads · dead-letter queue with durable quarantine |
| **End-to-end delivery** | Design, build, testing, and CI on all four pipelines below |

---

### Selected work

![Three projects, one claim lifecycle: Cleared before submission, Denied after a denial, Trust but Verify wherever AI touches data](assets/series.png)

<table>
<tr>
<td width="50%"><a href="https://github.com/ericg1212/agentic-rcm-pipeline"><img src="assets/cleared.png" alt="Cleared: checks claims before submission; 87% resolved by rules, 1.5 cents per claim sent to AI, 324 tests" /></a></td>
<td width="50%"><a href="https://github.com/ericg1212/healthcare-claims-pipeline"><img src="assets/denied.png" alt="Denied: a 102x overcount, caught and fixed; 534M claims, 83.9M denied (15.7%)" /></a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/ericg1212/ai-healthcare-pipeline"><img src="assets/trust.png" alt="Trust but Verify: AI output, checked two ways; 166 judged records, 37 checks, 131 tests" /></a></td>
<td width="50%"><a href="https://github.com/ericg1212/sharpe-premium-pipeline"><img src="assets/sharpe.png" alt="Sharpe Premium: five Airflow pipelines, one tested data lake; 184 automated tests, AI builders beat AI renters by 92% on average Sharpe ratio (1.77 vs. 0.92) and legacy software by 6.5x (1.77 vs. 0.27)" /></a></td>
</tr>
</table>

> Cleared is built to catch likely denials before submission &nbsp;→&nbsp; Denied shows why claims get denied, from CMS data &nbsp;→&nbsp; Trust but Verify governs the AI that touches the records

#### [Cleared: Agentic RCM Prevention Pipeline](https://github.com/ericg1212/agentic-rcm-pipeline)

> Streams claims through a deterministic rules gate before submission; an LLM handles only the edge cases, and every model-scored claim gets an audit record. Tested on generated claims.

<table width="100%">
<tr><td width="90" valign="top"><b>Result</b></td><td width="1000">Rules resolve 87% of claims with no LLM call in a 35% violation stress mix · an AI model judges the rest at about 1.5¢ each, measured live</td></tr>
<tr><td width="90" valign="top"><b>Proof</b></td><td width="1000">Rules check p99 under 0.01 ms · right rule applied on 96% of 300 test claims, all five quality criteria met on 60%, graded by a second AI · 10% holdout arm built in · 324 tests · CI green</td></tr>
<tr><td width="90" valign="top"><b>Stack</b></td><td width="1000">Apache Kafka (KRaft) · LLM tool-use · Snowflake · dbt · Dagster · Python</td></tr>
</table>

#### [Denied: Healthcare Claims Intelligence Pipeline](https://github.com/ericg1212/healthcare-claims-pipeline)

> CMS repeats each insurer's totals on every plan row, so Denied counts each of the 135 insurers once and shows why they deny claims. Process reasons outnumber medical necessity more than 5 to 1.

<table width="100%">
<tr><td width="90" valign="top"><b>Result</b></td><td width="1000">A 102x overcount, caught and fixed: 54.4B claims becomes the true 534M · 15.7% denied · administrative, referral and eligibility are 37% of reported reasons, medical necessity 6.5%</td></tr>
<tr><td width="90" valign="top"><b>Proof</b></td><td width="1000">15 dbt models · 138 tests · source file pinned by SHA-256 · published totals tested in CI</td></tr>
<tr><td width="90" valign="top"><b>Stack</b></td><td width="1000">CMS public data · Python · dbt · Snowflake · Dagster · FHIR R4</td></tr>
</table>

#### [Trust but Verify: Clinical AI Governance Engine](https://github.com/ericg1212/ai-healthcare-pipeline)

> LLM enrichment is cross-checked by a deterministic rules engine and an LLM-as-Judge blind audit, so the scoring call never grades itself.

<table width="100%">
<tr><td width="90" valign="top"><b>Result</b></td><td width="1000">Every enriched record is checked two ways: 6 live rules and a blind AI judge, with 7 more rules in an offline audit · all 166 judged records routed with a stated reason</td></tr>
<tr><td width="90" valign="top"><b>Proof</b></td><td width="1000">131 tests · 26K source rows across 226 patients · LLM-as-Judge blind audit · confidence-threshold routing · prompt caching</td></tr>
<tr><td width="90" valign="top"><b>Stack</b></td><td width="1000">FHIR R4 · Python · Snowflake · dbt · Dagster · LLM API · Pydantic</td></tr>
</table>

#### [Sharpe Premium: Own the Model, Own the Returns](https://github.com/ericg1212/sharpe-premium-pipeline)

> Five Airflow DAGs load market, SEC filing, and macro data into a partitioned S3 lake, queried through Glue and Athena and surfaced in Power BI.

<table width="100%">
<tr><td width="90" valign="top"><b>Result</b></td><td width="1000">184 automated tests across five Airflow pipelines covering stock prices, SEC filings and economic data · Directional finding: AI builders beat AI renters by 92% on average Sharpe ratio (1.77 vs. 0.92) over 39 months, two companies per group</td></tr>
<tr><td width="90" valign="top"><b>Proof</b></td><td width="1000">pytest · moto AWS mocking · GitHub Actions CI/CD · Terraform IaC</td></tr>
<tr><td width="90" valign="top"><b>Stack</b></td><td width="1000">Airflow · S3 (Parquet/Snappy) · Glue · Athena · Power BI · Terraform</td></tr>
</table>

