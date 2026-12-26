# Data Engineering Roadmap (Free, Verified, In Order)

An ordered path from "I know some Python and SQL" to "I can design, build, ship and run a data platform".

Every course, book and playlist below is **free**: no trial that expires, no free chapter that leads to a paywall, no card needed. Every link was opened and checked in **December 2026**. Where a site needs a free account (Kaggle, dbt Learn, Microsoft Learn, AWS Skill Builder), the account is free and asks for no payment details.

The sources come from many places, not just YouTube: freeCodeCamp, Kaggle Learn, Microsoft Learn, Google Skills (formerly Cloud Skills Boost), IBM SkillsBuild, dbt Learn, Astronomer Academy, Confluent Developer, the Linux Foundation, MIT OpenCourseWare, CMU and Berkeley course sites, official docs and tutorials, plus Arabic platforms and playlists. Each stage mixes a structured course, something to practise on, and a reference to keep open.

If a link dies, open an issue here and it gets replaced.

---

## How to use this roadmap

- **12 stages, then projects, then interview prep.** Each stage follows the same shape: *why it matters → what to learn → free sources → what to build → how you know you are done.*
- **70% building, 30% watching.** A stage is finished when the thing you built runs, not when the playlist ends.
- **Do not skip SQL or modeling.** Tools (Airflow, Spark, dbt) change every few years. SQL, data modeling and Python do not. Most interviews are still SQL plus modeling plus "explain your pipeline".
- **One course per topic is enough.** Every stage lists several free options so you can pick the teaching style you like, not so you can watch all of them.
- **Time estimate:** 6 to 9 months at 8 to 10 hours a week. Stages 1 and 2 go faster if you already code.
- **Already built a pipeline?** Skim stages 1 and 2, then use the *Done when* checklist of stages 6, 7 and 8 to find the gaps you skipped (internals, idempotency, failure handling) instead of redoing the tutorials.

### The path

```mermaid
flowchart TD
    S1["1. Shell, Linux, Git"] --> S2["2. Python for data work"]
    S2 --> S3["3. SQL at a professional level"]
    S3 --> S4["4. Data modeling"]
    S4 --> S5["5. Files, formats, storage layout"]
    S5 --> S6["6. Batch processing with Spark"]
    S6 --> S7["7. Orchestration with Airflow"]
    S7 --> S8["8. Streaming with Kafka"]
    S4 --> S9["9. Warehouse, lakehouse, dbt"]
    S8 --> S9
    S9 --> S10["10. Containers, cloud, IaC"]
    S10 --> S11["11. Quality, security, cost"]
    S11 --> S12["12. Capstone projects"]
    S12 --> S13["Interview prep"]
```

| # | Stage | Weeks | Can you skip it? |
|---|-------|-------|------------------|
| 1 | Shell, Linux, Git | 1 to 2 | Skim if you live in a terminal |
| 2 | Python for data work | 3 | Skim if you write Python daily |
| 3 | SQL at a professional level | 4 | Never |
| 4 | Data modeling | 2 to 3 | Never |
| 5 | Files, formats, storage layout | 1 to 2 | Never |
| 6 | Batch processing with Spark | 4 | Skim if you have shipped a Spark job, but read the internals part |
| 7 | Orchestration with Airflow | 3 | Skim if you wrote DAGs yourself, not if a teammate did |
| 8 | Streaming with Kafka | 3 | Skim if you ran a real consumer group |
| 9 | Warehouse, lakehouse, dbt | 4 | Never |
| 10 | Containers, cloud, IaC | 3 to 4 | Never |
| 11 | Quality, security, cost | 2 to 3 | Never |
| 12 | Capstone projects | 4 to 6 | Never |

Source types used below: **course** (structured lessons), **book** (free full text), **video** (free YouTube course), **practice** (exercises, no lessons), **reference** (docs you keep open).

---

## Stage 1: Shell, Linux and Git (1 to 2 weeks)

**Why it matters.** Every pipeline you run, you run from a terminal. Every change you ship, you ship through Git. A data engineer who is slow in the shell loses hours a week, and "I only work in notebooks" is a red flag in interviews.

**What to learn**
- Files, permissions, processes, environment variables, `ssh`, `cron`
- Pipes, redirection, `grep`, `sed`, `awk`, `find`, `xargs`
- Bash scripting: arguments, exit codes, `set -e`, logging
- Git: commits, branches, merge vs rebase, conflicts, `.gitignore`, tags
- Pull requests, code review, and what a clean commit history looks like

| Source | Type | What it gives you |
|---|---|---|
| [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/) | course | The best free intro to the shell, scripting, Git and data wrangling. MIT, no signup. |
| [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | practice | 30+ levels of real shell puzzles over SSH. This is how the shell actually sticks. |
| [Introduction to Linux (LFS101)](https://training.linuxfoundation.org/free-courses/introduction-to-linux/) | course | The Linux Foundation's own free course, listed at $0. A proper syllabus with chapters and quizzes if you prefer structure to puzzles. |
| [Pro Git](https://git-scm.com/book/en/v2) | book | The official Git book, full text online. Chapters 1 to 3 and 6 cover 95% of daily use. |
| [Learn Git Branching](https://learngitbranching.js.org/) | practice | Visual, interactive branching and rebasing. Do this before your first merge conflict. |
| [GitHub Learn](https://learn.github.com/) | course | Short official modules on repos, pull requests, issues and Actions. |
| [GitHub Actions documentation](https://docs.github.com/en/actions) | reference | You will need it in stage 10. Read the "understanding GitHub Actions" pages now. |

**Build.** A repo called `data-scripts` with: a bash script that downloads a public CSV, checks it is not empty, and appends a line to a log file; a `cron` entry that runs it daily; at least 10 commits across 2 branches and one pull request you review and merge yourself.

**Done when.** You can find and kill a process, grep a 2 GB log without loading it in an editor, write a script that fails loudly instead of silently, and explain the difference between merge and rebase to someone else.

---

## Stage 2: Python for data work (3 weeks)

**Why it matters.** Python is the glue: APIs, file handling, validation, orchestration glue, testing. Data engineering Python is not computer-science Python. The job is reading messy files, calling APIs, failing loudly, and being re-runnable.

**What to learn**
- Virtual environments and dependency pinning (`venv`, `pip`, `uv`), project layout
- `pathlib`, `csv`, `json`, `datetime` with timezones, `requests` with retries and timeouts
- Type hints, dataclasses, exceptions, logging (not `print`)
- Testing with `pytest`, including a test for a bad row in your input
- `pandas` and `polars` basics: read, select, group, join, write parquet
- Reading and writing Parquet, and why it beats CSV

| Source | Type | What it gives you |
|---|---|---|
| [Python for Everybody (PY4E)](https://www.py4e.com/) | course | Full free course plus free book and exercises. Best starting point if Python is still shaky. |
| [CS50's Introduction to Programming with Python](https://cs50.harvard.edu/python/) | course | Harvard's CS50P, free with problem sets. Stronger on rigor than most paid intros. |
| [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) | book | Free full text. Excellent for files, spreadsheets, regex and scripting. |
| [The Python Tutorial (official)](https://docs.python.org/3/tutorial/) | reference | The language reference you will keep coming back to. |
| [Learn Python - Full Course for Beginners](https://www.youtube.com/watch?v=rfscVS0vtbw) | video | freeCodeCamp, 4.5 hours. A single-sitting overview if you prefer video. |
| [Exercism Python track](https://exercism.org/tracks/python) | practice | 140+ exercises with mentor feedback, free. |
| [Python for Data Analysis, 3rd edition](https://wesmckinney.com/book/) | book | Wes McKinney (pandas author), free online. The pandas reference that is actually readable. |
| [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html) | reference | The one-page pandas cheat sheet to keep open. |
| [Kaggle: Pandas](https://www.kaggle.com/learn/pandas) | course | Short, hands-on pandas micro-course with exercises. Free account. |
| [Kaggle: Data Cleaning](https://www.kaggle.com/learn/data-cleaning) | course | Handling missing values, scaling, parsing dates, character encodings. Exactly the messy part of the job. |
| [Polars user guide](https://docs.pola.rs/) | reference | The modern fast dataframe library. Worth knowing before you need it on a big file. |
| [MIT OpenCourseWare 6.100L](https://ocw.mit.edu/courses/6-100l-introduction-to-cs-and-programming-using-python-fall-2022/) | course | MIT's intro Python course: lecture videos, slides and problem sets, free. Use it when you want the fundamentals taught properly. |
| [freeCodeCamp: Data Analysis with Python](https://www.freecodecamp.org/learn/data-analysis-with-python/) | course | Free certification track on NumPy and pandas, project-based. Good if you need to be forced to build. |
| [Berkeley Data 100](https://ds100.org/) | course | Public course site with notebooks on pandas, SQL, data quality and exploratory analysis. The most realistic analyst-grade Python material here. |

**Build.** `pipeline.py`, a command-line script that: fetches JSON from a public API, flattens it, validates required columns and types, rejects bad rows into a `rejects/` file, writes partitioned Parquet, logs each step with timestamps, and exits non-zero on failure. Add 5 `pytest` tests, including one that feeds it a broken row.

**Done when.** Someone else can clone the repo, run one command, and get the same output; and when the API is down your script says so clearly instead of writing an empty file.

---

## Stage 3: SQL at a professional level (4 weeks)

**Why it matters.** SQL is the most used and most tested data engineering skill. Interview loops are SQL-heavy, and the difference between a query that finishes in 2 seconds and one that takes 20 minutes is usually understanding, not hardware.

**What to learn**
- `JOIN` types including self joins, anti joins, `LEFT JOIN ... WHERE IS NULL` tricks
- Aggregation, `GROUP BY`, `HAVING`, `FILTER`, conditional aggregation
- Window functions: `ROW_NUMBER`, `RANK`, `LAG`/`LEAD`, running totals, `PARTITION BY`
- CTEs and readable query structure; recursive CTEs at a basic level
- `NULL` semantics, `COALESCE`, three-valued logic traps
- Indexes, `EXPLAIN`/`EXPLAIN ANALYZE`, why a sequential scan happens
- Transactions, isolation levels, `UPSERT`/`MERGE`
- Date and time handling, timezones, deduplication patterns

| Source | Type | What it gives you |
|---|---|---|
| [SQLBolt](https://sqlbolt.com/) | practice | 18 interactive lessons in the browser. The fastest honest start. |
| [SQLZoo](https://sqlzoo.net/) | practice | Classic interactive tutorial with harder exercises, including window functions. |
| [SQL Tutorial (ThoughtSpot, formerly Mode)](https://mode.com/sql-tutorial) | course | Analyst-grade tutorial: joins, windows, `EXPLAIN`, performance. Free, no signup. |
| [PostgreSQL Tutorial](https://www.postgresqltutorial.com/) | course | Structured lessons on PostgreSQL specifically, including indexes and functions. |
| [PostgreSQL: The Tutorial (official docs)](https://www.postgresql.org/docs/current/tutorial.html) | reference | The official walkthrough. Read it once, refer back forever. |
| [Use The Index, Luke](https://use-the-index-luke.com/) | book | The best free explanation of how indexes work and why your query is slow. Vendor-neutral. |
| [CMU 15-445/645: Intro to Database Systems](https://15445.courses.cs.cmu.edu/fall2026/) | course | The best free database course anywhere: storage, indexes, query execution, transactions. Slides and homeworks are public. |
| [CMU 15-445 lecture videos](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYMAgsGH-GtY5rJYZ6zjsd5) | video | The same course, recorded. Watch the indexing and query planning lectures to understand why a query is slow. |
| [Select Star SQL](https://selectstarsql.com/) | book | Free interactive book that teaches SQL through one real dataset, including window functions. |
| [The SQL Murder Mystery](https://mystery.knightlab.com/) | practice | A detective game you solve with SQL. Good for joins and subqueries under pressure. |
| [Kaggle: Intro to SQL](https://www.kaggle.com/learn/intro-to-sql) | course | BigQuery-based, with in-browser exercises. Free account. |
| [Kaggle: Advanced SQL](https://www.kaggle.com/learn/advanced-sql) | course | Joins, nested queries, window functions on BigQuery. |
| [SQL Tutorial - Full Database Course for Beginners](https://www.youtube.com/watch?v=HXV3zeQKqGY) | video | freeCodeCamp, 4 hours, from installation to joins and normalisation. |
| [DataLemur SQL Tutorial](https://datalemur.com/sql-tutorial) | course | Interview-oriented SQL lessons with free practice questions. |

**Build.** Load a public dataset (2 or more tables, 100k+ rows) into PostgreSQL. Write 25 saved queries: 8 with joins, 5 with window functions, 3 with CTEs, 3 dedup queries, 2 with `UPSERT`. Then take one slow query, run `EXPLAIN ANALYZE`, add an index, and commit both plans as proof of what changed.

**Done when.** You can read a query plan and point at the slow step, and you can write a "top N per group" query from memory.

---

## Stage 4: Data modeling (2 to 3 weeks)

**Why it matters.** This is the line between someone who moves files and a data engineer. Every pipeline is a model of somebody's business: orders, visits, sessions, payments. Get the grain wrong and every dashboard built on top is wrong.

**What to learn**
- Entities, relationships, keys (natural vs surrogate), constraints
- Normalisation: 1NF to 3NF, and when denormalising is the right call
- OLTP vs OLAP: row stores vs column stores, why analytics wants a different shape
- Dimensional modeling: fact tables, dimension tables, grain, additive vs non-additive measures
- Slowly changing dimensions (type 1 and type 2), bridge tables, degenerate dimensions
- Naming conventions, documentation, and a data dictionary
- Where data vault and wide tables fit, at a concept level

| Source | Type | What it gives you |
|---|---|---|
| [Kimball: Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) | reference | The original technique list, free from the Kimball Group. Read the fact table and SCD entries twice. |
| [The Analytics Setup Guidebook (Holistics)](https://www.holistics.io/books/setup-analytics/) | book | Free full book on modeling analytics data properly, from raw tables to a served model. |
| [dbt: What is dbt?](https://docs.getdbt.com/docs/introduction) | reference | Explains the staging to marts layering you will use from stage 9 onwards. |
| [Start Data Engineering](https://www.startdataengineering.com/) | reference | Practical articles on pipeline design, incremental loads and modeling decisions. Free. |

**Build.** Pick a domain you know (clinic visits, an online shop, a university). Produce: an ER diagram; DDL for a normalised schema in PostgreSQL; a star schema (2 fact tables, 4 dimensions, SCD type 2 on one dimension); load scripts; and 5 analytical queries that answer business questions the model is supposed to support.

**Done when.** You can state the grain of every fact table in one sentence, and explain to a non-technical person why the same sale appears once in the fact table but three rows in the dimension history.

---

## Stage 5: Files, formats and storage layout (1 to 2 weeks)

**Why it matters.** Half of production data problems are file problems: too many small files, the wrong format, a schema change nobody noticed, a partition key that kills pruning. This stage is cheap to learn and pays back every week.

**What to learn**
- CSV vs JSON vs JSONL vs Avro vs Parquet vs ORC: when each one is the right answer
- Row-oriented vs columnar storage, compression, encoding, predicate pushdown
- Schema evolution: adding, renaming and dropping columns safely
- Partitioning strategy, file sizing (the small-files problem), compaction
- Bronze/silver/gold (raw/clean/serving) zones in a lake
- Table formats at concept level: Delta Lake, Apache Iceberg, Hudi, and why they exist
- Query engines over files: DuckDB locally, Trino/Athena in the cloud

| Source | Type | What it gives you |
|---|---|---|
| [Apache Parquet documentation](https://parquet.apache.org/docs/) | reference | What the format actually stores, and why column pruning works. |
| [DuckDB documentation](https://duckdb.org/docs/) | reference | Query Parquet and CSV files directly on your laptop. The cheapest way to feel columnar storage. |
| [Apache Iceberg documentation](https://iceberg.apache.org/docs/latest/) | reference | The open table format you will meet in lakehouses. Read the concepts pages, not the whole spec. |
| [Delta Lake documentation](https://docs.delta.io/) | reference | The other table format you will meet. Compare its guarantees with Iceberg's. |
| [Spark: Quick Start](https://spark.apache.org/docs/latest/quick-start.html) | reference | Shows reading and writing Parquet and partitioned datasets, which is how this stage connects to stage 6. |
| [Data Engineering Zoomcamp: Batch module (2026 archive)](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/06-batch) | course | Free module that reads CSV, writes Parquet and partitions output for real. |

**Build.** Take one 1M-row CSV. Write it five ways: plain CSV, JSONL, Parquet unpartitioned, Parquet partitioned by month, Parquet partitioned by month with a bad partition key. Time a filtered query on each with DuckDB and write down the numbers. Then take a Parquet dataset with 500 tiny files and compact it into 5.

**Done when.** You can predict, before running anything, which of two layouts will be faster and say why.

---

## Stage 6: Batch processing with Spark (4 weeks)

**Why it matters.** At some size, pandas stops working and single-machine scripts stop finishing. Spark is still the default engine for large batch work, and it is the tool most often asked about in data engineering interviews after SQL.

**What to learn**
- Driver, executors, cluster modes; what runs where
- Lazy evaluation, transformations vs actions, the DAG
- Partitions and shuffles: which operations trigger one and why that is the cost
- Joins: broadcast vs sort-merge, and when to force a broadcast
- Caching and persistence, when it hurts
- Reading and writing Parquet, partitioning on write, coalesce vs repartition
- The Spark UI: stages, tasks, spill, skew
- UDFs and why built-in functions are better; when a UDF is unavoidable
- Basic optimisation checklist: filter early, select fewer columns, fix skew, tune partitions

| Source | Type | What it gives you |
|---|---|---|
| [PySpark: Getting Started](https://spark.apache.org/docs/latest/api/python/getting_started/index.html) | reference | Official install and first-steps guide. Use the local mode instructions. |
| [Spark: Quick Start](https://spark.apache.org/docs/latest/quick-start.html) | reference | The official walkthrough of DataFrames, SQL and caching. |
| [SparkByExamples](https://sparkbyexamples.com/) | reference | Hundreds of worked PySpark snippets: joins, windows, partitioning, tuning. Ugly site, excellent content. |
| [PySpark Tutorial (full course)](https://www.youtube.com/watch?v=_C8kWso4ne4) | video | A long hands-on PySpark walkthrough. Good for the first two weeks. |
| [Data Engineering Zoomcamp: Batch module (2026 archive)](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/06-batch) | course | Free module with videos, code and homework: Spark reading CSV, writing Parquet, running in a container. |

**Build.** A PySpark job that: reads two datasets (100k+ rows total), cleans and types them, joins them, aggregates to a gold table, writes partitioned Parquet, and prints the row counts per partition. Then read the Spark UI for that run and write a short `NOTES.md`: where the shuffle happened, how many tasks, and what you changed to make it faster.

**Done when.** You can look at a job and say which line causes a shuffle, and you have made one job measurably faster and can prove it.

---

## Stage 7: Orchestration with Airflow (3 weeks)

**Why it matters.** Pipelines that run once are scripts. Pipelines that run every night, retry when an API fails, backfill three months, and tell someone when they break, are data engineering. Airflow is the most common answer, and writing DAGs yourself is a common interview ask.

**What to learn**
- DAGs, tasks, dependencies, schedules, catchup and backfills
- TaskFlow API vs operators; passing small data with XComs and why not to pass big data
- Idempotency: the same run twice must produce the same result
- Connections, variables, secrets; separating config from code
- Retries, timeouts, SLAs, alerting on failure
- Sensors and deferrable operators; avoiding a sensor that burns a worker slot
- Testing DAGs (import test, DAG integrity test) and local development with the Astro CLI or Docker
- When a different orchestrator (Dagster, Prefect) fits better, at concept level

| Source | Type | What it gives you |
|---|---|---|
| [Airflow: Tutorial](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/) | course | The official hands-on tutorial. Write and run your first DAG from it. |
| [Airflow: Core Concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/) | reference | The mental model: DAGs, operators, scheduling, executors. Read it before you debug anything. |
| [Astronomer Academy](https://academy.astronomer.io/) | course | Free Airflow courses, including the fundamentals track used to prepare for the Astronomer certification. Free account, no card. |
| [Data with Marc (Marc Lamberti)](https://www.youtube.com/c/MarcLamberti) | video | The clearest free Airflow tutorials on YouTube, by Airflow's best-known instructor. |
| [Data Engineering Zoomcamp: Workflow Orchestration (2026 archive)](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/02-workflow-orchestration) | course | Free module that puts Airflow around a real pipeline, including a backfill exercise. |

**Build.** A DAG with at least 4 tasks that runs your stage 6 job end to end: extract, transform, load, and a data-quality check that fails the run if the row count drops by more than 20%. Make it idempotent (re-running a date replaces that date's output), set 2 retries, and backfill one week of dates. Add a `README.md` with the DAG graph.

**Done when.** You can explain what happens when task 3 fails at 2am, and you have actually re-run a failed date without duplicating data.

---

## Stage 8: Streaming with Kafka (3 weeks)

**Why it matters.** Batch answers "what happened yesterday". Streaming answers "what is happening now": clicks, payments, sensors, ride locations. Even if you work mostly in batch, you will be asked to design for near-real-time.

**What to learn**
- Topics, partitions, offsets, retention, replication
- Producers, consumers, consumer groups, rebalancing, lag
- Delivery semantics: at-most-once, at-least-once, exactly-once, and what each costs
- Keys and ordering guarantees, partition count choices
- Schema management and schema registry; why unversioned JSON bites you
- Kafka Connect for sources and sinks, at concept level
- Stream processing patterns: stateless vs stateful, windows, watermarks, late data
- Micro-batch as a middle ground (Spark Structured Streaming writing small files)

| Source | Type | What it gives you |
|---|---|---|
| [Confluent Developer: Courses](https://developer.confluent.io/courses/) | course | The best free Kafka curriculum anywhere, from the company behind Kafka. Free account for progress tracking. |
| [Apache Kafka 101](https://developer.confluent.io/courses/apache-kafka/events/) | course | The entry course: events, topics, partitions, producers, consumers. Start here. |
| [Apache Kafka documentation](https://kafka.apache.org/documentation/) | reference | The official docs. Read "Design" once; it explains why Kafka is built the way it is. |
| [Data Engineering Zoomcamp: Stream Processing (2026 archive)](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/07-streaming) | course | Free module: producers, consumers and a stream processing job, with homework. |

**Build.** A producer that emits 1000 fake order events per minute (keyed by customer), a consumer that writes them to Parquet in 1-minute micro-batches, and a second consumer in a different consumer group that computes a running total per customer. Then stop one consumer, restart it, and document what happened to offsets and duplicates.

**Done when.** You can explain consumer lag, what a rebalance does to your processing, and why "exactly once" usually means "at least once plus deduplication downstream".

---

## Stage 9: Warehouse, lakehouse and analytics engineering with dbt (4 weeks)

**Why it matters.** This is where data becomes usable. Warehouses hold the modelled tables analysts and dashboards read, and dbt turned "write SQL in a folder" into a tested, documented, versioned process. dbt is the single most requested tool in data engineering job ads after SQL and Python.

**What to learn**
- Warehouse vs data lake vs lakehouse; what each one is actually good at
- Columnar MPP basics: clustering, distribution, partitioning, why a full scan is expensive
- BigQuery, Snowflake, Redshift, ClickHouse: same ideas, different knobs
- Layering: staging, intermediate, marts; naming and ownership
- dbt: models, `ref`, sources, seeds, snapshots, macros, packages, incremental models
- dbt tests: `unique`, `not_null`, `accepted_values`, relationships, custom tests
- Docs generation, exposures, and reading `dbt build` output like an adult
- Cost control: bytes scanned, caching, partitioning, clustering

| Source | Type | What it gives you |
|---|---|---|
| [Data Engineering Zoomcamp: Warehouses and Lakehouses (2026 archive)](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/03-data-warehouse) | course | Free module on warehouse internals and BigQuery, with homework. |
| [Try BigQuery using the sandbox](https://cloud.google.com/bigquery/docs/sandbox) | reference | How to query BigQuery for free with no billing account and no card. |
| [Google Skills: Introduction to Data Engineering on Google Cloud](https://www.skills.google/course_templates/1157) | course | Free course content on how a data platform fits together on GCP. The hands-on labs are the only paid part; skip them and redo the work in the BigQuery sandbox. |
| [Microsoft Learn: Implement a Lakehouse with Microsoft Fabric](https://learn.microsoft.com/en-us/training/paths/implement-lakehouse-microsoft-fabric/) | course | Free path on the lakehouse model with OneLake, notebooks and pipelines. Useful vocabulary even if you never touch Fabric. |
| [dbt Learn](https://learn.getdbt.com/) | course | The official free course catalogue. Start with dbt Fundamentals. |
| [dbt Fundamentals](https://learn.getdbt.com/courses/dbt-fundamentals) | course | The core course: models, tests, docs, sources, deployment. Free with an account. |
| [dbt docs: Add data tests to your DAG](https://docs.getdbt.com/docs/build/tests) | reference | The tests you will actually write, with examples. |
| [dbt docs: What is dbt?](https://docs.getdbt.com/docs/introduction) | reference | The layering and project structure explained by the vendor, in 10 minutes. |
| [jaffle_shop (dbt-labs)](https://github.com/dbt-labs/jaffle_shop) | practice | The canonical example project. Clone it, run it, then rebuild it yourself from scratch. |
| [Data Engineering Zoomcamp: Analytics Engineering (2026 archive)](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/04-analytics-engineering) | course | Free module that builds a dbt project over a warehouse end to end. |

**Build.** A dbt project on BigQuery sandbox (or DuckDB locally if you want to stay offline) with: 3 staging models, 2 intermediate models, 3 mart models shaped as a star schema, 10 tests, generated docs, one incremental model, and a `README.md` with the lineage graph. Run `dbt build` from a clean state and screenshot the green result.

**Done when.** You can explain why staging models exist, what an incremental model does on the second run, and how you would catch a broken upstream column before an analyst does.

---

## Stage 10: Containers, cloud and infrastructure as code (3 to 4 weeks)

**Why it matters.** Nobody hands you a server with Python installed. You ship containers, you provision cloud resources, and you repeat it without clicking. This stage is what makes your work deployable by someone other than you.

**What to learn**
- Docker: images, layers, volumes, networks, `docker compose`, multi-stage builds, small images
- Running a local stack: Postgres, a pipeline container, an orchestrator
- Cloud fundamentals: object storage, compute, IAM, managed databases, managed warehouses
- The free tiers and how to not get billed: budgets, alerts, teardown
- Terraform: providers, resources, variables, state, `plan` before `apply`, destroying
- CI/CD: a GitHub Actions workflow that lints and tests on every push
- Environment separation: dev vs prod config, secrets in CI, not in code

| Source | Type | What it gives you |
|---|---|---|
| [Docker Curriculum](https://docker-curriculum.com/) | course | The fastest free path from "what is a container" to a compose stack. |
| [Docker: Get started](https://docs.docker.com/get-started/) | course | Official hands-on intro, kept short. |
| [Docker: Guides](https://docs.docker.com/guides/) | reference | Task-focused guides: compose, multi-stage builds, best practices. |
| [Docker Tutorial for Beginners (full course)](https://www.youtube.com/watch?v=fqMOX6JJhGo) | video | A long free video course if you prefer watching someone build it. |
| [HashiCorp: Terraform AWS tutorials](https://developer.hashicorp.com/terraform/tutorials/aws-get-started) | course | Official free track: install, build, change, destroy. No card needed to follow along. |
| [Data Engineering Zoomcamp: Docker and Terraform (2026 archive)](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/01-docker-terraform) | course | Free module wiring Postgres, a pipeline and Terraform together. |
| [Microsoft Learn: Training catalogue](https://learn.microsoft.com/en-us/training/) | course | Entirely free, no card, no paid tier. The most generous cloud learning platform. |
| [DP-900: Explore core data concepts](https://learn.microsoft.com/en-us/training/paths/azure-data-fundamentals-explore-core-concepts/) | course | Free path on relational, non-relational and analytics data in the cloud. Good vocabulary builder. |
| [Azure fundamentals learning path](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals/) | course | Free cloud concepts: compute, storage, networking, identity, cost. |
| [AWS Skill Builder](https://explore.skillbuilder.aws/learn) | course | Free digital courses. Ignore the paid subscription content; the free catalogue is large. |
| [AWS Cloud Practitioner Essentials](https://aws.amazon.com/training/digital/aws-cloud-practitioner-essentials/) | course | The free fundamentals course on AWS's own training site. |

**Build.** Dockerise your stage 6 pipeline with a `Dockerfile` and a `docker-compose.yml` that also starts Postgres. Then write Terraform that creates one object-storage bucket and one small VM (destroy it the same day), and a GitHub Actions workflow that runs `pytest` and a SQL linter on every push. Put the architecture diagram in the repo.

**Done when.** A teammate can run `docker compose up` and get your pipeline, and you can explain what `terraform plan` would change and why state matters.

---

## Stage 11: Data quality, security and cost (2 to 3 weeks)

**Why it matters.** Trust is the product. A pipeline that silently loads wrong data is worse than one that fails. This stage is also where interviews separate juniors from people who have run something in production.

**What to learn**
- Data contracts: what the producer promises, what the consumer checks
- Quality dimensions: completeness, uniqueness, validity, freshness, volume, distribution drift
- Where to check: at ingest, in transformation (dbt tests), and in monitoring
- Freshness SLAs and alerting that does not cry wolf
- Lineage and impact analysis: what breaks if this column changes
- PII: classification, masking, tokenisation, retention, right-to-delete
- Access control: least privilege, service accounts, secrets management
- Cost: partitioning, pruning, clustering, storage tiers, killing idle clusters
- Incident basics: detection, triage, communication, postmortem

| Source | Type | What it gives you |
|---|---|---|
| [Great Expectations documentation](https://docs.greatexpectations.io/docs/) | course | The free, widely used data-quality framework. Work through the quickstart, then add 3 expectations to your pipeline. |
| [dbt docs: Add data tests to your DAG](https://docs.getdbt.com/docs/build/tests) | reference | Tests as code, the pattern you will use most in practice. |
| [Start Data Engineering](https://www.startdataengineering.com/) | reference | Practical free articles on data quality checks, incremental pipelines and operating data systems. |
| [The System Design Primer](https://github.com/donnemartin/system-design-primer) | book | Free, and the best free vocabulary for reliability, scaling, caching and failure modes. Read the reliability and availability sections. |

**Build.** Add a `quality/` folder to your main project: 10 checks (row counts vs yesterday, null rates, uniqueness, referential integrity, freshness), a results table, and one alert that fires when a check fails. Write a one-page `SECURITY.md`: what PII the pipeline touches, where it lives, who can read it, how long it is kept, and what it costs per month to run.

**Done when.** You can answer "how would you know this pipeline broke before a stakeholder tells you?" without hesitating.

---

## Stage 12: Capstone projects (4 to 6 weeks)

Do these in order. Each one should live in its own repo with a README that shows the architecture, how to run it, what you tested, and what you would do differently at 100x the data. These are what you talk about in interviews.

### Project 1: Batch ELT with an orchestrator
Ingest a public dataset (NYC taxi trips, a public API, or your own domain), land it raw, clean it with Spark or DuckDB, model it in dbt, orchestrate with Airflow, and load a marts layer into Postgres or BigQuery.
**Must include:** partitioned storage, an idempotent DAG, dbt tests, backfill instructions.
**Stages used:** 2, 3, 5, 6, 7, 9.

### Project 2: Streaming pipeline with a speed and batch layer
A producer emitting events, Kafka as the log, a stream consumer writing micro-batches, and the same data available in a batch table for reconciliation.
**Must include:** consumer group demo, lag monitoring, duplicate handling, a note on what breaks at 10x throughput.
**Stages used:** 5, 8, 9.

### Project 3: Warehouse design for a real business
Model one domain properly: star schema, SCD type 2, 15+ tested dbt models, documented data dictionary, and 5 dashboards' worth of queries.
**Must include:** the grain statement per fact table, a decision log of what you normalised and what you denormalised, and cost estimates.
**Stages used:** 3, 4, 9.

### Project 4: Production hardening
Take Project 1 and make it operable: containers, CI, Terraform for storage and compute, data quality checks, alerting, cost budget, a runbook, and a postmortem of one incident you caused on purpose.
**Must include:** `docker compose up` works from a clean clone, CI green, a runbook someone else could follow at 2am.
**Stages used:** 10, 11.

---

## Interview preparation

Start this in the last month of stage 12, not before. Keep it to 30 to 45 minutes a day.

| What | How | Free source |
|---|---|---|
| SQL under time pressure | 3 questions a day, timed, no autocomplete. Target 150 questions total. | [DataLemur SQL interview questions](https://datalemur.com/questions) |
| Data engineering fundamentals | Write answers to the classics: batch vs streaming, star vs normalised, Parquet vs CSV, partitioning, idempotency, exactly-once, CDC, backfills, orchestration choices, data quality, warehouse vs lake. | [The Data Engineering Handbook](https://github.com/DataExpert-io/data-engineer-handbook) |
| System design | Practice out loud: "design a pipeline that ingests X and serves Y". Draw the layers, then defend the choices. | [The System Design Primer](https://github.com/donnemartin/system-design-primer) |
| Data science and analytics questions | For rounds that mix in analytics and statistics basics. | [Data science interviews (Grigorev)](https://github.com/alexeygrigorev/data-science-interviews) |
| Behavioural | 6 STAR stories: a broken pipeline, a disagreement about a model, a deadline, a mistake you caught, a thing you automated, a thing you learned fast. | Write them yourself |

**One rule:** every claim on your CV should have a project behind it that you can open on screen.

---

## Arabic sources (مصادر عربية)

These are the Arabic materials worth your time. All free. Coverage is strongest for the fundamentals (command line, Git, Python, SQL) and thinner for Spark, Airflow and dbt, so pair the Arabic basics with the English stages above.

| Source | What it covers | Type |
|---|---|---|
| [أكاديمية الزيرو: Command Line](https://elzero.org/courses/command-line/) | 27 درس في سطر الأوامر، مع واجبات. أفضل بداية عربية للشيل. | course |
| [أكاديمية الزيرو: Git & GitHub](https://elzero.org/courses/git-and-github/) | 20 درس، من أول commit لحد الفروع والـ Pull Requests. | course |
| [أكاديمية الزيرو: Python](https://elzero.org/courses/python/) | 152 درس بايثون من الصفر، مع 150 واجب. | course |
| [أكاديمية الزيرو: MySQL](https://elzero.org/courses/mysql/) | 51 درس في SQL على MySQL: استعلامات، joins، تصميم جداول. | course |
| [Muhammed Essa: Data Engineering للمبتدئين](https://www.m3aarf.com/certificate/27218/Data-engineering-video) | كورس مجاني كامل: دور مهندس البيانات، ETL/ELT، SQL، Pandas، Airflow، Spark، Data Lake و Warehouse. | course |
| [Muhammed Essa: Red Hat Linux 8 & 9](https://www.m3aarf.com/certificate/27287/Red-hat-enterprise-linux-video) | لينكس عملي بالعربي، من الأوامر لإدارة النظام. | course |
| [Muhammed Essa: قناة اليوتيوب](https://www.youtube.com/c/MuhammedEssa/playlists) | قوائم تشغيل مجانية في لينكس، الشبكات، قواعد البيانات وهندسة البيانات. | video |
| [Learn SQL In Arabic (Database 1)](https://www.youtube.com/playlist?list=PL85D9FC9DFD6B9484) | شرح SQL عملي بالعربي على مستوى مقرر جامعي. | video |
| [منصة المدرسة: Git و GitHub](https://almdrasa.com/tracks/programming-foundations/courses/git-github/) | كورس مجاني بالعربي للـ Git، بمسار مرتب للمبتدئين. | course |
| [Docker: سلسلة تعلم](https://www.youtube.com/playlist?list=PLX1bW_GeBRhDkTf_jbdvBbkHs2LCWVeXZ) | شرح Docker بالعربي من أول صورة لحد الحاويات المتعددة. | video |
| [Hesham Asem](https://www.youtube.com/c/HeshamAsem) | قناة عربية قوية في علم البيانات والبايثون والمكتبات التحليلية. | video |
| [Ahmed Sami: Spark tutorial](https://github.com/ahmedsami76/spark) | نوتبوكس وأكواد كورس Spark بالعربي على يوتيوب. | reference |
| [موسوعة حسوب](https://wiki.hsoub.com/) | مرجع عربي مجاني للبرمجة وقواعد البيانات ولينكس. | reference |
| [إدراك](https://www.edraak.org/) | منصة عربية مجانية بدورات في البيانات والبرمجة وإدارة المشاريع، بشهادات إتمام. | course |

---

## Master lists worth bookmarking

| Source | Why |
|---|---|
| [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) | The best free end-to-end data engineering course. 12 weeks, real project, active community. |
| [15 Free Data Engineering Courses (DataTalks.Club)](https://datatalks.club/blog/free-data-engineering-courses.html) | A maintained list of free courses, kept honest about what is actually free. |
| [The Data Engineering Handbook](https://github.com/DataExpert-io/data-engineer-handbook) | Free handbook: what to learn, projects, interview questions, communities. |
| [roadmap.sh: Data Engineer](https://roadmap.sh/data-engineer) | A visual map of the field. Use it to see what you have not touched yet. |
| [Data Engineering Cookbook](https://github.com/andkret/Cookbook) | Free, opinionated overview of the whole landscape. |
| [awesome-data-engineering](https://github.com/igorbarinov/awesome-data-engineering) | A large curated link list. Good for finding tools, not for learning order. |
| [IBM SkillsBuild university catalog](https://skillsbuild.org/learning-catalog/university-catalog) | Free IBM courses and digital credentials for students, no cost and no card. Good for the data and AI fundamentals around the job. |
| [Google Skills](https://www.skills.google/) | Google's free course catalogue. Courses are free to study; labs cost credits, so use one only when a course genuinely needs it. |
| [MIT OpenCourseWare](https://ocw.mit.edu/search/?q=data) | Free MIT course materials. Search here when you want depth on one topic. |
| [DataTalksClub on YouTube](https://www.youtube.com/@DataTalksClub) | Free workshops, including the Zoomcamp lectures. |

---

## How this list was checked

- Every link above was opened in **December 2026** and returned the expected course, book or playlist page.
- Every entry is free to study. Where a site requires an account (Kaggle, dbt Learn, Astronomer Academy, Microsoft Learn, AWS Skill Builder, Confluent, m3aarf), the account is free and no payment details are needed. Paid tiers exist on some of these sites; nothing here points at them.
- Playlists on YouTube can be reordered or made private by their owners. If one breaks, open an issue.
- Nothing here needs a paid certificate. Certificates are optional everywhere, and none of the paths above depend on one.
- Coursera and edX are not used here on purpose: free access there depends on audit availability, which differs per course and changes without notice. Everything above can be studied end to end without them.

## Contributing

Found a dead link, or a free course that deserves a place here? Open an issue with the link and what it covers. Keep the rules: free, verified, and in the right stage.
