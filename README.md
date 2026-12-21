<div align="center">

<img src="assets/banner.png" alt="Eric B. Grynspan, Data Engineer, Healthcare and Fintech" width="100%" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Eric%20Grynspan-0A66C2?style=flat-square)](https://www.linkedin.com/in/ericgrynspan/) [![Site](https://img.shields.io/badge/Site-ericg1212.github.io-1f2937?style=flat-square)](https://ericg1212.github.io/)

</div>

---

I build data pipelines from ingestion through controls, tests, and monitoring, with production experience across healthcare and finance. In production, I ran the financial ETL behind month-end reporting and cut it from 4-6 hours to 30 minutes.

### Engineering highlights

| | |
|:--|:--|
| **Rules before AI** | Rules resolve ~85% of claims with no model call; the LLM takes only the ambiguous and high-value cases, at 1.19¢ per claim measured live |
| **Measured results** | A 10% holdout arm measures lift against a baseline instead of asserting it; drift monitoring trips a kill-switch when results degrade |
| **Audit trail** | Every automated action records the rule behind it; every AI output is cross-checked and routed to trusted or review with a stated reason |
| **Testing and CI** | 700+ automated tests · CI and CodeQL on every repo · idempotent MERGE loads · dead-letter queue with durable quarantine |
| **End-to-end delivery** | Design, build, testing, deployment, and monitoring on all four pipelines below |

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

<table width="100%">
<tr><td width="90" valign="top"><b>Result</b></td><td width="1000">A deterministic rules gate clears ~85% of claims with no LLM call; Claude tool-use handles the rest, and every action is audit-logged</td></tr>
<tr><td width="90" valign="top"><b>Proof</b></td><td width="1000">Rules check p99 under 0.01 ms · 1.19¢/claim measured live · 10% holdout control arm · 316 tests · CI green</td></tr>
<tr><td width="90" valign="top"><b>Stack</b></td><td width="1000">Apache Kafka (KRaft) · LLM tool-use · Snowflake · dbt · Dagster · Python</td></tr>
</table>

#### [Denied: Healthcare Claims Intelligence Pipeline](https://github.com/ericg1212/healthcare-claims-pipeline)

> Separates denials with a fixable upstream cause from the catch-all bucket, so teams fix root causes instead of reworking claims one at a time.

<table width="100%">
<tr><td width="90" valign="top"><b>Result</b></td><td width="1000">257K denied claims sorted by cause · $1.2M+ systematic denied amount (modeled) · 51.9% denial rate across 495K claims</td></tr>
<tr><td width="90" valign="top"><b>Proof</b></td><td width="1000">12 dbt models · 113 tests · RAW → staging → mart in Snowflake</td></tr>
<tr><td width="90" valign="top"><b>Stack</b></td><td width="1000">Synthea FHIR R4 · Python · Snowflake · dbt · Dagster</td></tr>
</table>

#### [Trust but Verify: Clinical AI Governance Engine](https://github.com/ericg1212/ai-healthcare-pipeline)

> LLM enrichment is cross-checked by a deterministic rules engine and an LLM-as-Judge blind audit, so no model grades its own work.

<table width="100%">
<tr><td width="90" valign="top"><b>Result</b></td><td width="1000">26K source rows across 226 patients · 100% of judged records routed with a stated reason · 13 rule checks</td></tr>
<tr><td width="90" valign="top"><b>Proof</b></td><td width="1000">131 tests · LLM-as-Judge blind audit · confidence-threshold routing · prompt caching</td></tr>
<tr><td width="90" valign="top"><b>Stack</b></td><td width="1000">FHIR R4 · Python · Snowflake · dbt · Dagster · LLM API · Pydantic</td></tr>
</table>

#### [Sharpe Premium: Own the Model, Own the Returns](https://github.com/ericg1212/sharpe-premium-pipeline)

> Five Airflow DAGs load market, SEC filing, and macro data into a partitioned S3 lake, queried through Glue and Athena and surfaced in Power BI.

<table width="100%">
<tr><td width="90" valign="top"><b>Result</b></td><td width="1000">+92% Sharpe premium for companies that build their own AI (directional) · 5 Airflow DAGs feed market prices, SEC 10-K filings, and FRED macro data into Power BI</td></tr>
<tr><td width="90" valign="top"><b>Proof</b></td><td width="1000">184 pytest tests · moto AWS mocking · GitHub Actions CI/CD · Terraform IaC</td></tr>
<tr><td width="90" valign="top"><b>Stack</b></td><td width="1000">Airflow · S3 (Parquet/Snappy) · Glue · Athena · Power BI · Terraform</td></tr>
</table>

