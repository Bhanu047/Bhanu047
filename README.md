# Bhanu Manideep Vejendla

### Senior Data Engineer — Azure, AWS, GCP

[![LinkedIn](https://img.shields.io/badge/LinkedIn-vejendlabhanu-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/vejendlabhanu)
[![Email](https://img.shields.io/badge/Email-bhanumanideepvejendla%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:bhanumanideepvejendla@gmail.com)
![Location](https://img.shields.io/badge/Raleigh,%20North%20Carolina-USA-555?style=flat&logo=googlemaps&logoColor=white)

I've been building data pipelines for about seven years, mostly on Azure, AWS and GCP. Most of that has been in places where the data mattered a bit more than usual: insurance, banking, healthcare, and one stint in gaming.

I work mainly in Python, Spark and Databricks. What I tend to focus on is the unglamorous part that decides whether anyone actually trusts the numbers. Checking data before it lands. Making sure a job can run twice without causing a mess. Writing schemas that don't fall over the week the source system changes. I've owned pipelines end to end, on-call included.

## Projects

Five things I built to show how I work. They all run, they all have tests and CI, and in every README I've written down why I made each choice rather than just describing what the code does.

### [nyc-taxi-lakehouse](https://github.com/Bhanu047/nyc-taxi-lakehouse) &nbsp; [![CI](https://github.com/Bhanu047/nyc-taxi-lakehouse/actions/workflows/ci.yml/badge.svg)](https://github.com/Bhanu047/nyc-taxi-lakehouse/actions/workflows/ci.yml)

PySpark. Bronze, silver, gold, over New York taxi trip records.

I declare the schema instead of letting Spark work it out, because the source ships `airport_fee` as two different types and two different spellings depending on which month you read. Bad rows go to a quarantine table tagged with the rule that caught them, rather than being dropped, so I can measure what's being thrown away and put it back if a rule turns out to be too strict.

The zone aggregation is salted in two stages. Spark's adaptive execution handles skewed joins by itself, but it can't split a groupBy key, and JFK has roughly ten times the trips of an average zone.

### [weblog-stream](https://github.com/Bhanu047/weblog-stream) &nbsp; [![CI](https://github.com/Bhanu047/weblog-stream/actions/workflows/ci.yml/badge.svg)](https://github.com/Bhanu047/weblog-stream/actions/workflows/ci.yml)

Kafka into Spark Structured Streaming, with a dead-letter path.

The watermark is the whole design — it decides how late an event can arrive and still count, and everything else follows from it. Too short and you drop real events during any upstream hiccup; too long and state grows until the executors die. So lateness is written out as a column, and the threshold comes from the measured distribution rather than a round number.

Three bugs in this one I found by running it and comparing counts, not from the tests. Each has a regression test now, and the README explains all three. The best of them: deduplicating on `event_id` collapsed every malformed record into one row, because they all carry a null id and Spark treats nulls as equal.

### [retail-warehouse](https://github.com/Bhanu047/retail-warehouse) &nbsp; [![CI](https://github.com/Bhanu047/retail-warehouse/actions/workflows/ci.yml/badge.svg)](https://github.com/Bhanu047/retail-warehouse/actions/workflows/ci.yml)

dbt on DuckDB. Staging through marts, 57 tests, a type-2 snapshot, and an incremental fact table.

Money stays in integer cents until the mart boundary and converts through one macro, because floats can't represent `0.10` and the error compounds across a sum. Cancelled orders are kept and flagged rather than filtered, since dropping them makes the cancellation rate unmeasurable.

The incremental model has a three-day lookback. Filtering only on dates after the current maximum misses orders that arrive late for a day already loaded, and nothing reports it.

### [weather-pipeline](https://github.com/Bhanu047/weather-pipeline) &nbsp; [![CI](https://github.com/Bhanu047/weather-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/Bhanu047/weather-pipeline/actions/workflows/ci.yml)

An Airflow pipeline you can safely run twice.

It keeps its own watermark instead of relying on Airflow's catchup, so a DAG paused for a month makes one capped request rather than thirty. Every run also re-fetches the last few days, because the source quietly revises recent readings — only safe because the load replaces whole partitions inside a transaction.

Quality checks are split in two. Errors stop the load; warnings get logged and let through, because a pipeline that halts every time a day is slightly incomplete is one whose alerts everybody mutes.

### [data-platform-terraform](https://github.com/Bhanu047/data-platform-terraform) &nbsp; [![CI](https://github.com/Bhanu047/data-platform-terraform/actions/workflows/ci.yml/badge.svg)](https://github.com/Bhanu047/data-platform-terraform/actions/workflows/ci.yml)

The AWS side: a layered S3 lake, a Glue catalog, and a least-privilege role, tested with mocked providers so the suite runs without an AWS account.

The pipeline reads raw and writes curated, and has no write access to raw at all. Raw is often the only copy of what the source actually sent, and a transform job that can rewrite its own input can destroy it. No care in the job prevents that — only the policy does.

## Experience

| Company | Role | When |
| :--- | :--- | :--- |
| **MetLife** | Azure Data Engineer | Apr 2024 – present |
| **Epic Games** | AWS Data Engineer | May 2023 – Mar 2024 |
| **InCred Finance** | GCP Data Engineer | Nov 2020 – Nov 2022 |
| **Siemens Healthineers** | Data Engineer | Oct 2018 – Oct 2020 |

Some things I've worked on:

- At MetLife I wrote a reusable Python pattern covering Synapse integration, change data capture, dedup, aggregation and high-watermark logic. Other teams start from it now instead of rewriting the same thing, and it settled how we handle late-arriving data.
- Kafka and Spark Streaming jobs for real-time weblog ingestion, with checks that catch bad records before they reach downstream tables instead of after.
- Terraform for the AWS infrastructure at Epic Games. Management time dropped by around 90% and uptime improved, mostly because environments stopped drifting apart from each other.
- Snowflake tuning through query profiling and automatic clustering, which brought down both query times and compute cost.

## Tech I work with

- **Languages** &nbsp;Python · SQL · PL/SQL · Scala · Java · Bash
- **Azure** &nbsp;Data Factory · Databricks · Synapse Analytics · ADLS Gen2 · Azure SQL DW · Azure AD
- **AWS** &nbsp;S3 · Redshift · Glue · Lambda · EMR · Athena · Kinesis · DynamoDB · RDS · EC2 · IAM
- **GCP** &nbsp;BigQuery · Dataproc · Dataflow · Cloud Storage · Cloud Functions · Data Studio
- **Data platforms** &nbsp;Databricks · Snowflake · Spark (SQL, Streaming, DataFrames) · Kafka · Airflow · Hive · HDFS · Sqoop
- **Databases** &nbsp;Oracle · SQL Server · Teradata · MySQL · MongoDB · Cassandra · HBase
- **Infrastructure** &nbsp;Terraform · Docker · Kubernetes · Jenkins · Git · CI/CD · Elasticsearch · Kibana
- **Ways of working** &nbsp;Agile/Scrum · TDD · code review · mentoring · on-call ownership

## Education & certifications

**MSc Information Systems**, specialisation in Data Management  
Dakota State University · Jan 2023 – May 2024 · GPA 3.91 / 4.00

Microsoft Certified: Azure Data Fundamentals &nbsp;·&nbsp; Google Cloud Certified

## Get in touch

Happy to talk about senior data engineering roles.

📧 [bhanumanideepvejendla@gmail.com](mailto:bhanumanideepvejendla@gmail.com) &nbsp;·&nbsp; 💼 [linkedin.com/in/vejendlabhanu](https://linkedin.com/in/vejendlabhanu)
