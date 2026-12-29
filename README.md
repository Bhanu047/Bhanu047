<div align="center">

# Bhanu Manideep Vejendla

### Senior Data Engineer · Azure · AWS · GCP

I design and build reliable data platforms from ingestion and distributed processing to production-ready lakehouse and warehouse systems.

[Portfolio](https://bhanuvejendla.com) · [LinkedIn](https://www.linkedin.com/in/vejendlabhanu) · [Email](mailto:bhanumanideepvejendla@gmail.com)

</div>

---

## About me

I’m a Senior Data Engineer with seven years of experience across insurance, gaming, financial services and healthcare. I have built batch and streaming pipelines, migrated large datasets, modeled analytics-ready data and automated cloud infrastructure across Azure, AWS and GCP.

I care most about what happens after a pipeline reaches production. Can it handle late data? Can it be rerun safely? Will a schema change be caught before it reaches a report? Can the team understand why it failed? Those questions shape how I design, test and operate data systems.

## Technical stack

| Area | Technologies |
|---|---|
| Languages | Python, SQL, PySpark, Scala, Java, Bash |
| Processing & orchestration | Apache Spark, Databricks, Kafka, Airflow, Azure Data Factory, AWS Glue, Apache Beam |
| Lakehouse & warehouse | Delta Lake, Snowflake, Amazon Redshift, BigQuery, Synapse Analytics, ADLS, Amazon S3, Parquet |
| Cloud | Microsoft Azure, AWS, Google Cloud |
| Platform & delivery | Terraform, Docker, Kubernetes, Jenkins, GitHub Actions, Git |
| Quality & operations | Data contracts, automated testing, idempotency, checkpointing, backfills, monitoring, lineage |

## Featured engineering projects

These projects show how I turn an idea into a working product and how I make engineering decisions around reliability, usability and delivery.

### [Kingdom846 — Live Community Platform](https://kingdom846.com)

My flagship production project is a live platform built for the Kingdom 846 gaming community. I designed it to organize alliance information, guides and interactive voting in one responsive experience, then deployed and maintained it for real users.

In its first 19 days, the platform generated **3,298 pageviews from 596 visitors across 49 countries**, averaging **4.4 pages per visit**.

`Production Website` `Responsive Design` `Interactive Voting` `Community Platform`

### [Sagi AI](https://github.com/Bhanu047/sagi-ai)

A free, open source AI assistant that runs on your own Windows PC or Mac. Say "Hey Sagi" to talk, ask it to find a file, read your email or draft a reply, search the web, set reminders and practice job interviews. The AI, chats and voice run on the computer, and it asks for a yes before it sends, changes or deletes anything.

[![Sagi AI in conversation mode](https://raw.githubusercontent.com/Bhanu047/sagi-ai/main/docs/conversation.png)](https://github.com/Bhanu047/sagi-ai)

`Local AI` `Speech Recognition` `JavaScript` `PowerShell` `C#`

### [Sagi Phone](https://github.com/Bhanu047/sagi-phone)

I turned an old Android phone into a companion for my desk. Left alone, it shows a face. Touched, it becomes a deck of keys for apps, meetings, focus time and music. It can connect to a computer as a Bluetooth keyboard, so nothing has to be installed there. It is free, open source and still a test version. [Read the story](https://bhanuvejendla.com/blog/phone-control-deck).

[![Sagi Phone as a deck of keys](https://raw.githubusercontent.com/Bhanu047/sagi-phone/main/docs/deck-sagi.webp)](https://github.com/Bhanu047/sagi-phone)

`Android` `Java` `JavaScript` `WebGL` `Bluetooth`

### [Weblog Stream](https://github.com/Bhanu047/weblog-stream)

I built an end-to-end streaming pipeline that receives weblog events through Kafka, processes them with Spark Structured Streaming and writes reliable results to Delta Lake. It handles late, duplicate and malformed events through watermarks, bounded-state deduplication, checkpoints and a separate dead-letter path.

`Kafka` `PySpark` `Structured Streaming` `Delta Lake` `Docker`

### [NYC Taxi Lakehouse](https://github.com/Bhanu047/nyc-taxi-lakehouse)

I used public NYC taxi data to build a bronze, silver and gold lakehouse pipeline in PySpark. The pipeline enforces schemas, quarantines invalid records instead of silently dropping them, supports safe reruns and uses a two-stage salted aggregation for high-volume zones.

`PySpark` `Parquet` `Data Quality` `Lakehouse` `pytest`

### [Retail Warehouse](https://github.com/Bhanu047/retail-warehouse)

I built a retail analytics warehouse with dbt and DuckDB, taking raw records through staging models into tested facts and dimensions. Monetary values stay precise, late-arriving orders are recovered through an incremental lookback and customer history is preserved with a Type 2 snapshot.

`dbt` `DuckDB` `SQL` `Dimensional Modeling` `SCD Type 2`

### [Data Platform Terraform](https://github.com/Bhanu047/data-platform-terraform)

I created reusable Terraform modules for a layered S3 data lake, an AWS Glue catalog and a least-privilege pipeline role. The permissions deliberately prevent transformation jobs from rewriting raw source data, and the infrastructure can be tested without a live AWS account.

`Terraform` `AWS S3` `AWS Glue` `IAM` `GitHub Actions`

## Experience

| Company | Role | Period |
|---|---|---|
| MetLife | Azure Data Engineer | Apr 2024 – Present |
| Epic Games | AWS Data Engineer | May 2023 – Mar 2024 |
| InCred Financial Services | GCP Data Engineer | Nov 2020 – Nov 2022 |
| Siemens Healthineers | Data Engineer | Oct 2018 – Oct 2020 |

My work has included cloud migrations, batch and streaming pipelines, warehouse performance tuning, infrastructure automation and reusable patterns for ingestion, CDC, deduplication and recovery. I have worked across the full delivery cycle, including design, code review, deployment and production support.

## Education

**Master of Science in Information Systems — Data Management**  
Dakota State University · GPA: 3.91/4.00

## Let’s connect

If your team is solving difficult data-platform problems, I’d be glad to hear what you’re building.

[bhanuvejendla.com](https://bhanuvejendla.com) · [LinkedIn](https://www.linkedin.com/in/vejendlabhanu) · [bhanumanideepvejendla@gmail.com](mailto:bhanumanideepvejendla@gmail.com)
