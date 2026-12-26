<div align="center">

# 🧭 Data Engineering Roadmap

**Free. Verified. In order.**

Every topic has more than one explanation. If one does not click, open the next.

![cost](https://img.shields.io/badge/cost-100%25_free-2ea44f?style=flat-square)
![links](https://img.shields.io/badge/links-111_checked-1f6feb?style=flat-square)
![parts](https://img.shields.io/badge/parts-12-8957e5?style=flat-square)
![language](https://img.shields.io/badge/language-English_%2B_Arabic-d29922?style=flat-square)

</div>

---

## 📑 Contents

| # | Part | Time |
|:--|:--|:--|
| 1 | [Terminal and Git](#-part-1-terminal-and-git) | 1 to 2 weeks |
| 2 | [Python](#-part-2-python) | 3 weeks |
| 3 | [SQL](#-part-3-sql) | 4 weeks |
| 4 | [Data modeling](#-part-4-data-modeling) | 2 to 3 weeks |
| 5 | [Files and storage](#-part-5-files-and-storage) | 1 to 2 weeks |
| 6 | [Spark](#-part-6-spark) | 4 weeks |
| 7 | [Airflow](#-part-7-airflow) | 3 weeks |
| 8 | [Kafka](#-part-8-kafka) | 3 weeks |
| 9 | [Warehouse and dbt](#-part-9-warehouse-and-dbt) | 4 weeks |
| 10 | [Docker, cloud, Terraform](#-part-10-docker-cloud-and-terraform) | 3 to 4 weeks |
| 11 | [Quality, security, cost](#-part-11-quality-security-and-cost) | 2 to 3 weeks |
| 12 | [Projects](#-part-12-projects) | 4 to 6 weeks |
| ➕ | [Interview practice](#-interview-practice) | last month |
| 🇪🇬 | [Arabic sources](#-arabic-sources) | any time |

## 🚦 How to use this

1. Start at Part 1. Do not jump to Spark.
2. Open one topic. Pick any explanation in its table. They all teach the same thing.
3. Do the **Build this** box at the end of the part. That is where it sticks.
4. Move to the next part.

## 🔑 What the icons mean

| Icon | Meaning |
|:--|:--|
| ▶️ | Video you can watch |
| ⌨️ | Practice, you do it in the browser |
| 📖 | Written tutorial or book |
| 🎓 | Course, structured lessons |
| 🇪🇬 | Explained in Arabic |

Every list goes from easiest to deepest. Two to four per topic.

---

# 🖥️ Part 1: Terminal and Git

You cannot run a pipeline by clicking. **1 to 2 weeks.**

`In this part:` [Move around](#11--move-around-the-terminal) · [Files and permissions](#12--files-permissions-and-processes) · [Pipes](#13--pipes-and-text-tools) · [Bash scripts](#14--bash-scripts-that-fail-loudly) · [Git basics](#15--git-commits-and-branches) · [Merge](#16--merge-rebase-and-conflicts) · [Pull requests](#17--pull-requests)

### 1.1 🧭 Move around the terminal

Where you are, what is there, how to go up and in.

| | Resource | How it teaches |
|:--|:--|:--|
| ▶️ | [The Missing Semester](https://missing.csail.mit.edu/) | Video lectures with notes. The first two cover this and nothing else. |
| ⌨️ | [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | 30 levels over SSH. You learn `cd` and `ls` by using them. |
| 🇪🇬 | [الزيرو: Command Line](https://elzero.org/courses/command-line/) | Arabic video. 27 short lessons with homework. |

### 1.2 🗂️ Files, permissions and processes

Who can read a file, what is running, how to stop it.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [Introduction to Linux (LFS101)](https://training.linuxfoundation.org/free-courses/introduction-to-linux/) | The Linux Foundation's own free course. Chapters and quizzes. |
| ▶️ | [The Missing Semester](https://missing.csail.mit.edu/) | The lecture on processes and job control. |
| 🇪🇬 | [Muhammed Essa: Red Hat Linux](https://www.m3aarf.com/certificate/27287/Red-hat-enterprise-linux-video) | Arabic video. Practical system administration. |

### 1.3 🔀 Pipes and text tools

`grep`, `sed`, `awk`, and why `|` is the whole trick.

| | Resource | How it teaches |
|:--|:--|:--|
| ▶️ | [The Missing Semester](https://missing.csail.mit.edu/) | The data wrangling lecture builds these one by one. |
| ⌨️ | [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | Half the levels are pipes and redirection. |
| 🎓 | [Introduction to Linux (LFS101)](https://training.linuxfoundation.org/free-courses/introduction-to-linux/) | Text processing chapter. |

### 1.4 📜 Bash scripts that fail loudly

Arguments, exit codes, `set -e`, logging.

| | Resource | How it teaches |
|:--|:--|:--|
| ▶️ | [The Missing Semester](https://missing.csail.mit.edu/) | Scripting lecture, short and practical. |
| 🎓 | [Introduction to Linux (LFS101)](https://training.linuxfoundation.org/free-courses/introduction-to-linux/) | Shell scripting chapter. |
| 🇪🇬 | [الزيرو: Command Line](https://elzero.org/courses/command-line/) | Arabic video. The scripting lessons at the end. |

### 1.5 🌱 Git: commits and branches

Saving work and keeping versions.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [GitHub: Hello World](https://docs.github.com/en/get-started/start-your-journey/hello-world) | 15 minutes. Your first repo and commit. |
| 📖 | [Pro Git, chapters 1 to 3](https://git-scm.com/book/en/v2) | The official book, free online. |
| ⌨️ | [Learn Git Branching](https://learngitbranching.js.org/) | You move branches on screen and watch what happens. |
| 🇪🇬 | [الزيرو: Git & GitHub](https://elzero.org/courses/git-and-github/) | Arabic video. 20 lessons from the first commit. |

### 1.6 ⚔️ Merge, rebase and conflicts

What to do when two changes touch the same line.

| | Resource | How it teaches |
|:--|:--|:--|
| ⌨️ | [Learn Git Branching](https://learngitbranching.js.org/) | The merge and rebase levels. Fastest way to get it. |
| 📖 | [Pro Git, chapter 3](https://git-scm.com/book/en/v2) | Branching and merging, with diagrams. |
| 🇪🇬 | [منصة المدرسة: Git و GitHub](https://almdrasa.com/tracks/programming-foundations/courses/git-github/) | Arabic course. Short and ordered. |

### 1.7 🤝 Pull requests

Working with other people without breaking main.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [GitHub Learn](https://learn.github.com/) | Short official modules on pull requests and review. |
| 📖 | [GitHub: Hello World](https://docs.github.com/en/get-started/start-your-journey/hello-world) | Includes the pull request flow. |
| 🇪🇬 | [الزيرو: Git & GitHub](https://elzero.org/courses/git-and-github/) | Arabic video. The pull request lessons. |

> **🔨 Build this:** a repo with a bash script that downloads a CSV, checks it is not empty, and appends to a log. Run it from `cron`. Make 10 commits on 2 branches and merge one pull request yourself.
>
> **✅ Done when:** you can grep a huge log without opening it in an editor, and fix a merge conflict without panicking.

---

# 🐍 Part 2: Python

Python for data work is reading messy files and failing loudly, not writing algorithms. **3 weeks.**

`In this part:` [First steps](#21--first-steps-in-python) · [Files and paths](#22--files-and-paths) · [APIs and JSON](#23--apis-and-json) · [Errors and logging](#24--errors-and-logging) · [Tests](#25--tests) · [pandas](#26--pandas) · [Parquet and Polars](#27--parquet-and-polars)

### 2.1 🐣 First steps in Python

Variables, loops, functions, lists and dicts.

| | Resource | How it teaches |
|:--|:--|:--|
| ▶️ | [Learn Python, full course](https://www.youtube.com/watch?v=rfscVS0vtbw) | freeCodeCamp, 4.5 hours, one sitting. |
| 📖 | [Python for Everybody](https://www.py4e.com/) | Free book, videos and exercises. The gentlest path. |
| 🎓 | [CS50P](https://cs50.harvard.edu/python/) | Harvard, with problem sets that make you think. |
| 🇪🇬 | [الزيرو: Python](https://elzero.org/courses/python/) | Arabic video. 152 lessons from zero. |

### 2.2 📁 Files and paths

Reading and writing files without breaking on Windows paths.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Automate the Boring Stuff](https://automatetheboringstuff.com/) | The files and paths chapters. Very practical. |
| 📖 | [The Python Tutorial](https://docs.python.org/3/tutorial/) | Input and output, files section. |
| ▶️ | [Corey Schafer](https://www.youtube.com/c/Coreyms) | The file objects and `pathlib` videos. |
| 🇪🇬 | [الزيرو: Python](https://elzero.org/courses/python/) | Arabic video. Files chapter. |

### 2.3 🌐 APIs and JSON

Pulling data from a website and turning it into rows.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Requests: quickstart](https://requests.readthedocs.io/en/latest/user/quickstart/) | One page. Enough to fetch anything. |
| 📖 | [Python `json` docs](https://docs.python.org/3/library/json.html) | Loading and dumping, with examples. |
| 📖 | [Automate the Boring Stuff](https://automatetheboringstuff.com/) | The web and JSON chapters. |
| 🎓 | [freeCodeCamp: Data Analysis with Python](https://www.freecodecamp.org/learn/data-analysis-with-python/) | Project-based. You build with real data. |

### 2.4 🧯 Errors and logging

Why your script died, and how to see it next time.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Automate the Boring Stuff](https://automatetheboringstuff.com/) | The exceptions chapter. |
| ▶️ | [Corey Schafer](https://www.youtube.com/c/Coreyms) | The logging video. The one people actually copy from. |
| 📖 | [The Python Tutorial](https://docs.python.org/3/tutorial/) | Errors and exceptions chapter. |

### 2.5 ✅ Tests

One test now saves a weekend later.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [pytest: Get Started](https://docs.pytest.org/en/stable/getting-started.html) | Install, write, run. 20 minutes. |
| 🎓 | [CS50P](https://cs50.harvard.edu/python/) | The testing week, with exercises. |
| ⌨️ | [Exercism Python](https://exercism.org/tracks/python) | 140 exercises with free mentor feedback. |

### 2.6 🐼 pandas

The table library you will use every day.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html) | The cheat sheet to keep open. |
| ⌨️ | [Kaggle: Pandas](https://www.kaggle.com/learn/pandas) | In-browser exercises. Free account. |
| 📖 | [Python for Data Analysis](https://wesmckinney.com/book/) | By the author of pandas. Free online. Chapters 5 to 10. |
| 🎓 | [Berkeley Data 100](https://ds100.org/) | Public notebooks on pandas, SQL and data quality. |

### 2.7 🧊 Parquet and Polars

Faster files, faster tables.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Apache Parquet docs](https://parquet.apache.org/docs/) | What the format stores, and why it is small. |
| 📖 | [Polars user guide](https://docs.pola.rs/) | The same table idea, much faster on big files. |
| 📖 | [DuckDB docs](https://duckdb.org/docs/) | Query Parquet files with SQL. No server. |

> **🔨 Build this:** a script that fetches JSON from a public API, keeps the columns you need, sends bad rows to a `rejects` file, writes Parquet, logs each step, and exits with an error when something fails. Add 5 tests.
>
> **✅ Done when:** someone else can clone it, run one command, and get the same output.

---

# 🗄️ Part 3: SQL

The skill you will use every day, and the one every interview tests. **4 weeks.**

`In this part:` [SELECT](#31--select-and-filtering) · [Sorting and NULLs](#32--sorting-and-nulls) · [Joins](#33--joins) · [Grouping](#34--grouping-and-totals) · [Subqueries and CTEs](#35--subqueries-and-ctes) · [Window functions](#36--window-functions) · [Duplicates](#37--removing-duplicates) · [Indexes](#38--indexes-and-slow-queries) · [Transactions](#39--transactions-and-upserts) · [Interview practice](#310--practice-for-interviews)

### 3.1 🔎 SELECT and filtering

Reading rows, choosing columns, filtering with `WHERE`.

| | Resource | How it teaches |
|:--|:--|:--|
| ⌨️ | [SQLBolt](https://sqlbolt.com/) | 18 interactive lessons. Start at lesson 1, type every query. |
| 📖 | [SQL Tutorial (ThoughtSpot)](https://mode.com/sql-tutorial) | Written, analyst level, with a real dataset. |
| ▶️ | [freeCodeCamp: SQL full course](https://www.youtube.com/watch?v=HXV3zeQKqGY) | 4 hours, from installation to joins. |
| 🇪🇬 | [الزيرو: MySQL](https://elzero.org/courses/mysql/) | Arabic video. 51 lessons, queries from the start. |

### 3.2 ↕️ Sorting and NULLs

`ORDER BY`, `LIMIT`, and why `NULL` is not zero.

| | Resource | How it teaches |
|:--|:--|:--|
| ⌨️ | [SQLBolt](https://sqlbolt.com/) | Lessons on sorting and filtering, with instant feedback. |
| ⌨️ | [SQLZoo](https://sqlzoo.net/) | Harder exercises than SQLBolt, same idea. |
| 📖 | [PostgreSQL Tutorial](https://www.postgresqltutorial.com/) | Clear written lessons on `ORDER BY` and `NULL` handling. |

### 3.3 🔗 Joins

Putting two tables together on a shared column.

| | Resource | How it teaches |
|:--|:--|:--|
| ⌨️ | [SQLBolt](https://sqlbolt.com/) | The join lessons. You write every join yourself. |
| 📖 | [SQL Tutorial (ThoughtSpot)](https://mode.com/sql-tutorial) | Joins chapter with pictures of each join type. |
| 📖 | [Select Star SQL](https://selectstarsql.com/) | Interactive book. One real dataset, joins taught by need. |
| 🇪🇬 | [Learn SQL in Arabic](https://www.youtube.com/playlist?list=PL85D9FC9DFD6B9484) | Arabic video. Joins explained on a university-style dataset. |

### 3.4 📊 Grouping and totals

`GROUP BY`, `COUNT`, `SUM`, `HAVING`.

| | Resource | How it teaches |
|:--|:--|:--|
| ⌨️ | [SQLBolt](https://sqlbolt.com/) | Aggregation lessons with exercises. |
| 📖 | [SQL Tutorial (ThoughtSpot)](https://mode.com/sql-tutorial) | The aggregation chapter, with business examples. |
| ⌨️ | [Kaggle: Intro to SQL](https://www.kaggle.com/learn/intro-to-sql) | BigQuery exercises in the browser. Free account. |
| 🇪🇬 | [الزيرو: MySQL](https://elzero.org/courses/mysql/) | Arabic video. Grouping lessons with examples. |

### 3.5 🪆 Subqueries and CTEs

Breaking a big query into named steps.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [SQL Tutorial (ThoughtSpot)](https://mode.com/sql-tutorial) | Subqueries and `WITH` explained with the same dataset. |
| ⌨️ | [SQLZoo](https://sqlzoo.net/) | Nested query exercises, harder than they look. |
| ⌨️ | [Kaggle: Advanced SQL](https://www.kaggle.com/learn/advanced-sql) | Nested queries and joins in BigQuery. |

### 3.6 🪟 Window functions

Running totals, ranks, and "top one per group".

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Select Star SQL](https://selectstarsql.com/) | The window function chapter is the clearest free one. |
| 📖 | [SQL Tutorial (ThoughtSpot)](https://mode.com/sql-tutorial) | Window chapter with visual explanations. |
| ⌨️ | [Kaggle: Advanced SQL](https://www.kaggle.com/learn/advanced-sql) | Window function exercises with solutions. |
| 🎓 | [CMU 15-445 lectures](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYMAgsGH-GtY5rJYZ6zjsd5) | The deep end. How the database actually runs a window. |

### 3.7 🧹 Removing duplicates

Finding the one row you meant to keep.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [SQL Tutorial (ThoughtSpot)](https://mode.com/sql-tutorial) | Deduplication patterns with `ROW_NUMBER`. |
| 🇪🇬 | [Learn SQL in Arabic](https://www.youtube.com/playlist?list=PL85D9FC9DFD6B9484) | Arabic video. Duplicate handling in practice. |
| 📖 | [موسوعة حسوب](https://wiki.hsoub.com/) | Arabic reference. Look up `DISTINCT`, `GROUP BY`, keys. |

### 3.8 ⚡ Indexes and slow queries

Why the same query takes 2 seconds or 20 minutes.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Use The Index, Luke](https://use-the-index-luke.com/) | The best free explanation of indexes and query plans. |
| 🎓 | [CMU 15-445/645](https://15445.courses.cs.cmu.edu/fall2026/) | The free database course. Indexes and query execution, with slides. |
| 📖 | [PostgreSQL: The Tutorial](https://www.postgresql.org/docs/current/tutorial.html) | Official walkthrough. Read the performance parts. |

### 3.9 🔐 Transactions and upserts

Saving several changes as one, and inserting without duplicating.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [PostgreSQL: Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html) | Official, short, with examples. |
| 📖 | [PostgreSQL Tutorial](https://www.postgresqltutorial.com/) | The `INSERT ... ON CONFLICT` and transaction lessons. |
| 🎓 | [CMU 15-445 lectures](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYMAgsGH-GtY5rJYZ6zjsd5) | The deep end on isolation and concurrency. |

### 3.10 🎯 Practice for interviews

Timed queries, no autocomplete.

| | Resource | How it teaches |
|:--|:--|:--|
| ⌨️ | [DataLemur questions](https://datalemur.com/questions) | Real interview questions, free tier is generous. |
| ⌨️ | [The SQL Murder Mystery](https://mystery.knightlab.com/) | A game you solve with SQL. Joins under pressure. |
| 📖 | [DataLemur SQL Tutorial](https://datalemur.com/sql-tutorial) | Interview-oriented lessons when a question stumps you. |

> **🔨 Build this:** load a public dataset into PostgreSQL (2 tables, 100k+ rows). Write 25 queries: 8 joins, 5 window functions, 3 CTEs, 3 dedup, 2 upserts. Then take one slow query, run `EXPLAIN ANALYZE`, add an index, and commit both plans.
>
> **✅ Done when:** you can read a query plan and point at the slow step, and write "top N per group" from memory.

---

# 🧱 Part 4: Data modeling

The line between moving files and engineering data. **2 to 3 weeks.**

`In this part:` [Keys and relationships](#41--tables-keys-and-relationships) · [Normalisation](#42--normalisation) · [OLTP vs OLAP](#43--oltp-vs-olap) · [Facts and dimensions](#44--facts-and-dimensions) · [Changing dimensions](#45--slowly-changing-dimensions) · [Naming and docs](#46--naming-and-documentation)

### 4.1 🧱 Tables, keys and relationships

Primary keys, foreign keys, one-to-many.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [PostgreSQL Tutorial](https://www.postgresqltutorial.com/) | Written lessons on keys and constraints. |
| 📖 | [The Analytics Setup Guidebook](https://www.holistics.io/books/setup-analytics/) | Free book. Starts from raw tables and builds up. |
| 🇪🇬 | [الزيرو: MySQL](https://elzero.org/courses/mysql/) | Arabic video. Designing tables and relations. |

### 4.2 🧮 Normalisation

1NF to 3NF, and when to break the rules.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [The Analytics Setup Guidebook](https://www.holistics.io/books/setup-analytics/) | Explains normal forms with a running example. |
| 📖 | [PostgreSQL Tutorial](https://www.postgresqltutorial.com/) | The normalisation lessons, step by step. |
| 📖 | [موسوعة حسوب](https://wiki.hsoub.com/) | Arabic reference for the normal forms. |

### 4.3 🏪 OLTP vs OLAP

Why analytics wants a different shape than an app.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [The Analytics Setup Guidebook](https://www.holistics.io/books/setup-analytics/) | The clearest free explanation of the two worlds. |
| 📖 | [Kimball: Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) | The original technique list, free. |
| 📖 | [Start Data Engineering](https://www.startdataengineering.com/) | Practical articles on pipeline and model design. |

### 4.4 ⭐ Facts and dimensions

Star schemas, grain, measures.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Kimball: Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) | Fact tables and dimensions from the source. Read twice. |
| 📖 | [The Analytics Setup Guidebook](https://www.holistics.io/books/setup-analytics/) | Builds a star schema end to end. |
| 📖 | [dbt: What is dbt?](https://docs.getdbt.com/docs/introduction) | How staging and marts are layered in practice. |

### 4.5 🕰️ Slowly changing dimensions

Keeping history when a customer changes address.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Kimball: Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) | Type 1 and type 2 explained properly. |
| 📖 | [The Analytics Setup Guidebook](https://www.holistics.io/books/setup-analytics/) | SCD with worked examples. |
| 📖 | [dbt docs](https://docs.getdbt.com/docs/introduction) | How snapshots implement SCD2 in a real project. |

### 4.6 🏷️ Naming and documentation

So the next person, or you in six months, understands the table.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [dbt docs](https://docs.getdbt.com/docs/introduction) | Naming and layering conventions. |
| 📖 | [Start Data Engineering](https://www.startdataengineering.com/) | Articles on documenting and operating pipelines. |
| 📖 | [The Analytics Setup Guidebook](https://www.holistics.io/books/setup-analytics/) | A data dictionary chapter you can copy. |

> **🔨 Build this:** model a domain you know (clinic visits, a shop). Draw the ER diagram. Write the normalised DDL in PostgreSQL. Build a star schema with 2 fact tables, 4 dimensions, and SCD type 2 on one dimension. Load data and answer 5 business questions with queries.
>
> **✅ Done when:** you can say the grain of every fact table in one sentence.

---

# 🗃️ Part 5: Files and storage

Half of production problems are file problems. **1 to 2 weeks.**

`In this part:` [CSV and JSON](#51--csv-and-json-files) · [Parquet](#52--parquet-and-columnar-storage) · [Partitions](#53--partitions-and-small-files) · [Bronze, silver, gold](#54--bronze-silver-gold) · [Table formats](#55--table-formats) · [DuckDB](#56--query-files-with-duckdb)

### 5.1 📄 CSV and JSON files

The formats you will meet on day one.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Python `json` docs](https://docs.python.org/3/library/json.html) | Reading and writing JSON without surprises. |
| 📖 | [Automate the Boring Stuff](https://automatetheboringstuff.com/) | The CSV and Excel chapters. |
| 📖 | [DuckDB docs](https://duckdb.org/docs/) | Query CSV files directly with SQL and see the parsing rules. |

### 5.2 🧊 Parquet and columnar storage

Why the same data is 10x smaller and 100x faster.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Apache Parquet docs](https://parquet.apache.org/docs/) | What the format stores and why column pruning works. |
| 📖 | [DuckDB docs](https://duckdb.org/docs/) | Run the same query on CSV and Parquet, compare the time. |
| 🎓 | [Zoomcamp: Batch module](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/06-batch) | Free module that reads CSV and writes Parquet for real. |

### 5.3 🗄️ Partitions and small files

Why 500 tiny files ruin a job.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Spark: Quick Start](https://spark.apache.org/docs/latest/quick-start.html) | Shows writing partitioned datasets. |
| 🎓 | [Zoomcamp: Batch module](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/06-batch) | Partitioning and file sizing, with homework. |
| 📖 | [DuckDB docs](https://duckdb.org/docs/) | Measure the difference yourself on local files. |

### 5.4 🥉 Bronze, silver, gold

Raw, clean, and ready to serve.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [Zoomcamp: Batch module](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/06-batch) | Builds the zones in a real pipeline. |
| 📖 | [The Analytics Setup Guidebook](https://www.holistics.io/books/setup-analytics/) | Explains the layering logic. |
| 📖 | [Start Data Engineering](https://www.startdataengineering.com/) | Articles on organising a lake. |

### 5.5 🧊 Table formats

Delta Lake, Iceberg, and why they exist.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Apache Iceberg docs](https://iceberg.apache.org/docs/latest/) | Read the concepts pages, not the whole spec. |
| 📖 | [Delta Lake docs](https://docs.delta.io/) | Compare its guarantees with Iceberg's. |
| 📖 | [Spark: Quick Start](https://spark.apache.org/docs/latest/quick-start.html) | How tables sit on top of Parquet files. |

### 5.6 🦆 Query files with DuckDB

SQL on your laptop, no server.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [DuckDB docs](https://duckdb.org/docs/) | Install and query in five minutes. |
| 📖 | [Apache Parquet docs](https://parquet.apache.org/docs/) | What you are actually reading under the hood. |
| 📖 | [Polars user guide](https://docs.pola.rs/) | The same job without SQL, if you prefer DataFrames. |

> **🔨 Build this:** take one 1M-row CSV. Write it as CSV, JSONL, Parquet, Parquet partitioned by month, and Parquet with a bad partition key. Time a filtered query on each with DuckDB. Then compact 500 tiny Parquet files into 5.
>
> **✅ Done when:** you can predict which layout is faster before running it.

---

# ⚡ Part 6: Spark

When pandas stops working. **4 weeks.**

`In this part:` [What Spark is](#61--what-spark-is) · [DataFrames](#62--dataframes) · [Shuffles](#63--partitions-and-shuffles) · [Joins](#64--joins-and-broadcast) · [The Spark UI](#65--the-spark-ui) · [Writing files](#66--writing-files) · [UDFs](#67--udfs-vs-built-in-functions)

### 6.1 ⚙️ What Spark is

Driver, executors, and why nothing happens until you ask for a result.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [PySpark: Getting Started](https://spark.apache.org/docs/latest/api/python/getting_started/index.html) | Official install and first steps. Use local mode. |
| 📖 | [Spark: Quick Start](https://spark.apache.org/docs/latest/quick-start.html) | DataFrames and SQL in one page. |
| ▶️ | [PySpark Tutorial](https://www.youtube.com/watch?v=_C8kWso4ne4) | A long hands-on walkthrough. Good for the first week. |

### 6.2 🧰 DataFrames

Select, filter, withColumn, groupBy.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [SparkByExamples](https://sparkbyexamples.com/) | Hundreds of worked snippets. Ugly site, excellent content. |
| 🎓 | [Zoomcamp: Batch module](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/06-batch) | Free module with code and homework. |
| 🇪🇬 | [Ahmed Sami: Spark](https://github.com/ahmedsami76/spark) | Arabic course notebooks and code, video by video. |

### 6.3 🔀 Partitions and shuffles

The one concept that explains slow jobs.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [SparkByExamples](https://sparkbyexamples.com/) | Articles on `repartition`, `coalesce` and shuffle tuning. |
| ▶️ | [PySpark Tutorial](https://www.youtube.com/watch?v=_C8kWso4ne4) | Shows a shuffle happening and what it costs. |
| 🎓 | [Zoomcamp: Batch module](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/06-batch) | Partitioning explained with real data. |

### 6.4 🤝 Joins and broadcast

Small table joined to a big one.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [SparkByExamples](https://sparkbyexamples.com/) | Join types and `broadcast()` with examples. |
| 📖 | [Spark: Quick Start](https://spark.apache.org/docs/latest/quick-start.html) | Joins in the official docs. |
| 🇪🇬 | [Ahmed Sami: Spark](https://github.com/ahmedsami76/spark) | Arabic notebooks for each lecture. |

### 6.5 📈 The Spark UI

Where the time actually went.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Spark: Web UI](https://spark.apache.org/docs/latest/web-ui.html) | Official guide to every tab. |
| 🎓 | [Zoomcamp: Batch module](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/06-batch) | Walks through reading a real job. |
| 📖 | [SparkByExamples](https://sparkbyexamples.com/) | Posts on debugging skew and spill. |

### 6.6 💾 Writing files

Partitioned Parquet, and how many files you just made.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Spark: Quick Start](https://spark.apache.org/docs/latest/quick-start.html) | Writing datasets and partitions. |
| 📖 | [Apache Parquet docs](https://parquet.apache.org/docs/) | What the output actually is. |
| 🎓 | [Zoomcamp: Batch module](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/06-batch) | Writing Parquet in a real pipeline. |

### 6.7 🧩 UDFs vs built-in functions

Why a Python function in Spark can be 100x slower.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [SparkByExamples](https://sparkbyexamples.com/) | UDF examples, plus the built-in alternative for each. |
| 📖 | [PySpark: Getting Started](https://spark.apache.org/docs/latest/api/python/getting_started/index.html) | The function reference to prefer. |
| ▶️ | [PySpark Tutorial](https://www.youtube.com/watch?v=_C8kWso4ne4) | Shows the performance gap. |

> **🔨 Build this:** a job that reads two datasets, cleans and joins them, aggregates to a gold table, writes partitioned Parquet, and prints row counts per partition. Then read the Spark UI and write `NOTES.md`: where the shuffle was, how many tasks, what you changed.
>
> **✅ Done when:** you can point at the line that causes a shuffle, and prove one job got faster.

---

# 🔁 Part 7: Airflow

Someone has to schedule it, retry it, and backfill it. **3 weeks.**

`In this part:` [What a DAG is](#71--what-a-dag-is) · [Your first DAG](#72--your-first-dag) · [Scheduling](#73--scheduling-and-backfills) · [Idempotency](#74--idempotency) · [Retries and alerts](#75--retries-and-alerts) · [Testing](#76--testing-dags)

### 7.1 🕸️ What a DAG is

Tasks, dependencies, and a schedule.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Airflow: Core Concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/) | The mental model. Read before you debug anything. |
| ▶️ | [Data with Marc](https://www.youtube.com/c/MarcLamberti) | Airflow's best-known instructor, free tutorials. |
| 🎓 | [Astronomer Academy](https://academy.astronomer.io/) | Free Airflow courses, including the fundamentals track. |

### 7.2 🚀 Your first DAG

Write it, run it, see it in the UI.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Airflow: Tutorial](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/) | The official hands-on tutorial. Do it once, fully. |
| 🎓 | [Zoomcamp: Orchestration](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/02-workflow-orchestration) | Free module that puts Airflow around a real pipeline. |
| ▶️ | [Data with Marc](https://www.youtube.com/c/MarcLamberti) | Builds a DAG from an empty file. |

### 7.3 📅 Scheduling and backfills

Running yesterday, and the last 30 days.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Airflow: Core Concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/) | Scheduling, catchup, data intervals. |
| 🎓 | [Zoomcamp: Orchestration](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/02-workflow-orchestration) | A backfill exercise you actually run. |
| 📖 | [Airflow: How-to Guides](https://airflow.apache.org/docs/apache-airflow/stable/howto/index.html) | Recipes for the exact thing you are stuck on. |

### 7.4 🔁 Idempotency

Running twice must not double the data.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Airflow: Core Concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/) | Why re-runs are the normal case. |
| 📖 | [Start Data Engineering](https://www.startdataengineering.com/) | Articles on idempotent and incremental loads. |
| 🎓 | [Zoomcamp: Orchestration](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/02-workflow-orchestration) | Re-running dates without duplicating. |

### 7.5 🚨 Retries and alerts

What happens when task 3 fails at 2am.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Airflow: How-to Guides](https://airflow.apache.org/docs/apache-airflow/stable/howto/index.html) | Retries, timeouts, SLA and callbacks. |
| 🎓 | [Astronomer Academy](https://academy.astronomer.io/) | Free course sections on operating DAGs. |
| ▶️ | [Data with Marc](https://www.youtube.com/c/MarcLamberti) | Alerting and failure handling in practice. |

### 7.6 🧪 Testing DAGs

Catching a broken DAG before the scheduler does.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Airflow: Tutorial](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/) | Includes a DAG test step. |
| 📖 | [Airflow: How-to Guides](https://airflow.apache.org/docs/apache-airflow/stable/howto/index.html) | Testing and local development recipes. |
| 🎓 | [Zoomcamp: Orchestration](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/02-workflow-orchestration) | Homework that forces you to run it. |

> **🔨 Build this:** a DAG with 4 tasks that runs your Spark job end to end, plus a quality check that fails the run if the row count drops 20%. Make it idempotent, set 2 retries, and backfill one week.
>
> **✅ Done when:** you have re-run a failed date without duplicating data.

---

# 📨 Part 8: Kafka

Batch answers yesterday. Streaming answers now. **3 weeks.**

`In this part:` [Topics and partitions](#81--topics-and-partitions) · [Producers and consumers](#82--producers-and-consumers) · [Consumer groups](#83--consumer-groups-and-lag) · [Delivery guarantees](#84--delivery-guarantees) · [Streams](#85--windows-and-stream-processing)

### 8.1 📨 Topics and partitions

Offsets, ordering, retention.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [Apache Kafka 101](https://developer.confluent.io/courses/apache-kafka/events/) | The entry course, from the company behind Kafka. |
| 📖 | [Apache Kafka docs](https://kafka.apache.org/documentation/) | Read the Design section once. |
| 🎓 | [Zoomcamp: Streaming](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/07-streaming) | Free module with producers and consumers. |

### 8.2 🔌 Producers and consumers

Sending events and reading them back.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [Confluent Developer courses](https://developer.confluent.io/courses/) | Free curriculum, code included. |
| 🎓 | [Zoomcamp: Streaming](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/07-streaming) | Homework with a real producer and consumer. |
| 📖 | [Apache Kafka docs](https://kafka.apache.org/documentation/) | The official API guide. |

### 8.3 👥 Consumer groups and lag

Why adding a consumer did not help.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [Confluent Developer courses](https://developer.confluent.io/courses/) | Dedicated lesson on groups and rebalancing. |
| 📖 | [Apache Kafka docs](https://kafka.apache.org/documentation/) | Consumer config, explained properly. |
| 🎓 | [Apache Kafka 101](https://developer.confluent.io/courses/apache-kafka/events/) | Short videos, good diagrams. |

### 8.4 🎯 Delivery guarantees

At most once, at least once, exactly once.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Apache Kafka docs](https://kafka.apache.org/documentation/) | The delivery semantics section. |
| 🎓 | [Confluent Developer courses](https://developer.confluent.io/courses/) | The course that explains what each costs. |
| 🎓 | [Zoomcamp: Streaming](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/07-streaming) | See duplicates happen, then handle them. |

### 8.5 🌊 Windows and stream processing

Counting events in a moving window.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [Confluent Developer courses](https://developer.confluent.io/courses/) | Kafka Streams and Flink courses, free. |
| 🎓 | [Zoomcamp: Streaming](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/07-streaming) | A stream processing job you build. |
| 📖 | [Apache Kafka docs](https://kafka.apache.org/documentation/) | Streams API reference. |

> **🔨 Build this:** a producer sending 1000 fake orders per minute, a consumer writing 1-minute Parquet batches, and a second consumer group keeping a running total per customer. Stop one consumer, restart it, document the offsets and duplicates.
>
> **✅ Done when:** you can explain consumer lag and why "exactly once" usually means deduplicate downstream.

---

# 🏢 Part 9: Warehouse and dbt

Where data becomes usable. **4 weeks.**

`In this part:` [Warehouse vs lake](#91--warehouse-vs-lake-vs-lakehouse) · [BigQuery](#92--bigquery-basics) · [dbt models](#93--dbt-models) · [dbt tests](#94--dbt-tests) · [Incremental models](#95--incremental-models) · [Staging and marts](#96--staging-and-marts) · [Cost](#97--cost-control)

### 9.1 🏢 Warehouse vs lake vs lakehouse

Three words people use loosely.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [Zoomcamp: Warehouses](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/03-data-warehouse) | Free module on warehouse internals. |
| 🎓 | [Microsoft Learn: Lakehouse with Fabric](https://learn.microsoft.com/en-us/training/paths/implement-lakehouse-microsoft-fabric/) | Free path on the lakehouse model. |
| 📖 | [The Analytics Setup Guidebook](https://www.holistics.io/books/setup-analytics/) | Where each one fits. |

### 9.2 🔍 BigQuery basics

Partitioning, clustering, bytes scanned.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [BigQuery sandbox](https://cloud.google.com/bigquery/docs/sandbox) | Free, no billing account, no card. |
| 🎓 | [Zoomcamp: Warehouses](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/03-data-warehouse) | Hands-on with homework. |
| 🎓 | [Google Skills: Intro to Data Engineering](https://www.skills.google/course_templates/1157) | Free course content. Skip the paid labs, redo the work in the sandbox. |

### 9.3 🧱 dbt models

One SQL file per table, with `ref`.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [dbt Fundamentals](https://learn.getdbt.com/courses/dbt-fundamentals) | The official course. Free with an account. |
| 📖 | [dbt: What is dbt?](https://docs.getdbt.com/docs/introduction) | Ten minutes, the whole idea. |
| ⌨️ | [jaffle_shop](https://github.com/dbt-labs/jaffle_shop) | Clone the example project, run it, then rebuild it yourself. |

### 9.4 ✅ dbt tests

Catching bad data before the dashboard does.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [dbt: Add data tests](https://docs.getdbt.com/docs/build/tests) | The four built-in tests, with examples. |
| 🎓 | [dbt Learn](https://learn.getdbt.com/) | Free catalogue, including the testing course. |
| 🎓 | [Zoomcamp: Analytics Engineering](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/04-analytics-engineering) | Tests in a real project. |

### 9.5 ➕ Incremental models

Only processing new rows.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [dbt: What is dbt?](https://docs.getdbt.com/docs/introduction) | Where incremental fits in a project. |
| 🎓 | [dbt Fundamentals](https://learn.getdbt.com/courses/dbt-fundamentals) | The incremental lesson, with the config. |
| 🎓 | [Zoomcamp: Analytics Engineering](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/04-analytics-engineering) | Builds one and runs it twice. |

### 9.6 🗂️ Staging and marts

The folder structure that keeps a project sane.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [dbt: What is dbt?](https://docs.getdbt.com/docs/introduction) | Staging, intermediate, marts. |
| ⌨️ | [jaffle_shop](https://github.com/dbt-labs/jaffle_shop) | A small project laid out correctly. |
| 🎓 | [Zoomcamp: Analytics Engineering](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/04-analytics-engineering) | Layering built step by step. |

### 9.7 💸 Cost control

Bytes scanned is money.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [BigQuery sandbox](https://cloud.google.com/bigquery/docs/sandbox) | Free limits and how they are counted. |
| 🎓 | [Zoomcamp: Warehouses](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/03-data-warehouse) | Partitioning to cut cost. |
| 📖 | [dbt: What is dbt?](https://docs.getdbt.com/docs/introduction) | Models and materialisations that avoid full scans. |

> **🔨 Build this:** a dbt project with 3 staging models, 2 intermediate, 3 mart models shaped as a star schema, 10 tests, generated docs, and one incremental model. Run `dbt build` from clean and screenshot the green result.
>
> **✅ Done when:** you can explain what an incremental model does on its second run, and how you would catch a broken upstream column.

---

# 📦 Part 10: Docker, cloud and Terraform

Nobody hands you a server with Python installed. **3 to 4 weeks.**

`In this part:` [Containers](#101--what-a-container-is) · [Compose](#102--compose-more-than-one-container) · [Cloud basics](#103--cloud-basics) · [Terraform](#104--terraform-basics) · [CI](#105--ci-with-github-actions) · [Free tiers](#106--free-tiers-without-a-bill)

### 10.1 📦 What a container is

An image, a container, and why it runs anywhere.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Docker: What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) | The official five-minute explanation. |
| 🎓 | [Docker Curriculum](https://docker-curriculum.com/) | Free course, from first pull to a compose stack. |
| ▶️ | [Docker Tutorial for Beginners](https://www.youtube.com/watch?v=fqMOX6JJhGo) | Long free video course, builds as it explains. |
| 🇪🇬 | [Docker: سلسلة تعلم](https://www.youtube.com/playlist?list=PLX1bW_GeBRhDkTf_jbdvBbkHs2LCWVeXZ) | Arabic video. From first image to multiple containers. |

### 10.2 🧱 Compose: more than one container

Your pipeline plus a database, started with one command.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Docker Compose](https://docs.docker.com/compose/) | Official docs. The quickstart is enough. |
| 🎓 | [Docker Curriculum](https://docker-curriculum.com/) | The compose chapter, end to end. |
| 🎓 | [Zoomcamp: Docker and Terraform](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/01-docker-terraform) | Postgres plus a pipeline in containers. |

### 10.3 ☁️ Cloud basics

Storage, compute, identity, and managed services.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [Microsoft Learn: DP-900 core data concepts](https://learn.microsoft.com/en-us/training/paths/azure-data-fundamentals-explore-core-data-concepts/) | Free path, no card, good vocabulary. |
| 🎓 | [Azure fundamentals](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals/) | Free path on compute, storage, networking, cost. |
| 🎓 | [AWS Cloud Practitioner Essentials](https://aws.amazon.com/training/digital/aws-cloud-practitioner-essentials/) | AWS's own free fundamentals course. |
| 🎓 | [AWS Skill Builder](https://explore.skillbuilder.aws/learn) | Free digital catalogue. Ignore the paid subscription content. |

### 10.4 🏗️ Terraform basics

Resources as code, and `plan` before `apply`.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [Terraform: AWS tutorials](https://developer.hashicorp.com/terraform/tutorials/aws-get-started) | Official free track: install, build, change, destroy. |
| 🎓 | [Zoomcamp: Docker and Terraform](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/01-docker-terraform) | Terraform wiring real resources. |
| 📖 | [Google Skills: Intro to Data Engineering](https://www.skills.google/course_templates/1157) | How cloud pieces fit together before you automate them. |

### 10.5 🔄 CI with GitHub Actions

Tests that run on every push.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [GitHub Actions docs](https://docs.github.com/en/actions) | Start with "Understanding GitHub Actions". |
| 🎓 | [GitHub Learn](https://learn.github.com/) | Short modules with a working workflow. |
| 📖 | [pytest: Get Started](https://docs.pytest.org/en/stable/getting-started.html) | What the workflow will run. |

### 10.6 🆓 Free tiers without a bill

Learning without a surprise charge.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [Microsoft Learn](https://learn.microsoft.com/en-us/training/) | Entirely free, no card, no paid tier. |
| 🎓 | [AWS Skill Builder](https://explore.skillbuilder.aws/learn) | Free courses, no card needed. |
| 📖 | [BigQuery sandbox](https://cloud.google.com/bigquery/docs/sandbox) | Free BigQuery with no billing account. |

> **🔨 Build this:** dockerise your pipeline with a `Dockerfile` and a `docker-compose.yml` that also starts Postgres. Write Terraform for one storage bucket and one small VM, then destroy it the same day. Add a GitHub Actions workflow that runs `pytest` on every push.
>
> **✅ Done when:** a teammate can run `docker compose up` and get your pipeline.

---

# 🛡️ Part 11: Quality, security and cost

Trust is the product. **2 to 3 weeks.**

`In this part:` [Quality checks](#111--quality-checks) · [Freshness and alerts](#112--freshness-and-alerts) · [PII and access](#113--pii-and-access) · [Cost](#114--cost) · [Incidents](#115--incidents)

### 11.1 ✅ Quality checks

Completeness, uniqueness, validity, volume.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Great Expectations docs](https://docs.greatexpectations.io/docs/) | The free framework. Do the quickstart, add 3 checks. |
| 📖 | [dbt: Add data tests](https://docs.getdbt.com/docs/build/tests) | Tests as code, the pattern you will use most. |
| 📖 | [Start Data Engineering](https://www.startdataengineering.com/) | Articles on checks that catch real failures. |

### 11.2 ⏰ Freshness and alerts

Knowing before a stakeholder does.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [Start Data Engineering](https://www.startdataengineering.com/) | Freshness checks and alert design. |
| 📖 | [Airflow: How-to Guides](https://airflow.apache.org/docs/apache-airflow/stable/howto/index.html) | Callbacks and failure alerts. |
| 📖 | [Great Expectations docs](https://docs.greatexpectations.io/docs/) | Turning a failed check into a notification. |

### 11.3 🕵️ PII and access

What you may store, and who may read it.

| | Resource | How it teaches |
|:--|:--|:--|
| 🎓 | [Microsoft Learn: DP-900](https://learn.microsoft.com/en-us/training/paths/azure-data-fundamentals-explore-core-data-concepts/) | Governance and roles, in plain language. |
| 📖 | [The System Design Primer](https://github.com/donnemartin/system-design-primer) | Security and least privilege vocabulary. |
| 📖 | [Start Data Engineering](https://www.startdataengineering.com/) | Handling sensitive columns in a pipeline. |

### 11.4 💸 Cost

Partitioning, pruning, storage tiers.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [BigQuery sandbox](https://cloud.google.com/bigquery/docs/sandbox) | How usage is counted and capped. |
| 🎓 | [Zoomcamp: Warehouses](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/03-data-warehouse) | Partitioning that cuts the bill. |
| 📖 | [The System Design Primer](https://github.com/donnemartin/system-design-primer) | Caching and storage trade-offs. |

### 11.5 🧯 Incidents

Detect, triage, tell people, write it down.

| | Resource | How it teaches |
|:--|:--|:--|
| 📖 | [The System Design Primer](https://github.com/donnemartin/system-design-primer) | Failure modes and reliability language. |
| 📖 | [Start Data Engineering](https://www.startdataengineering.com/) | Operating pipelines, on-call basics. |
| 📖 | [Airflow: How-to Guides](https://airflow.apache.org/docs/apache-airflow/stable/howto/index.html) | What to check when a DAG fails. |

> **🔨 Build this:** a `quality/` folder with 10 checks, a results table, and one alert. Write a one-page `SECURITY.md`: what PII you touch, where it lives, who can read it, how long you keep it, what it costs per month.
>
> **✅ Done when:** you can answer "how would you know this broke before a stakeholder tells you?" without hesitating.

---

# 🏆 Part 12: Projects

Four projects. Each in its own repo, with an architecture diagram and a README someone else can run.

| # | Project | What it must include | Parts used |
|:--|:--|:--|:--|
| 1 | **Batch ELT** | Ingest a public dataset, land raw, clean with Spark or DuckDB, model with dbt, orchestrate with Airflow. Partitioned storage, idempotent DAG, dbt tests, backfill instructions. | 2, 3, 5, 6, 7, 9 |
| 2 | **Streaming** | Producer to Kafka, stream consumer to micro-batches, same data in a batch table for reconciliation. Consumer group demo, lag monitoring, duplicate handling. | 5, 8, 9 |
| 3 | **Warehouse design** | One business domain modelled properly: star schema, SCD2, 15+ tested dbt models, data dictionary, 5 dashboards' worth of queries. | 3, 4, 9 |
| 4 | **Production hardening** | Take project 1 and make it operable: containers, CI, Terraform, quality checks, alerting, budget, runbook, one postmortem you caused on purpose. | 10, 11 |

**Rule for all four:** the README answers three questions. What does it do? How do I run it? What would you change at 100x the data?

---

# 🎤 Interview practice

Last month, 30 to 45 minutes a day.

| What | How | Source |
|:--|:--|:--|
| SQL under time | 3 questions a day, timed, no autocomplete. 150 total. | [DataLemur](https://datalemur.com/questions) |
| Fundamentals | Write answers: batch vs streaming, star vs normalised, Parquet vs CSV, partitioning, idempotency, exactly-once, CDC, backfills, data quality. | [The Data Engineering Handbook](https://github.com/DataExpert-io/data-engineer-handbook) |
| System design | Say it out loud: "design a pipeline that ingests X and serves Y". Draw the layers, defend the choices. | [The System Design Primer](https://github.com/donnemartin/system-design-primer) |
| Analytics rounds | Statistics and analytics basics for mixed interviews. | [Data science interviews](https://github.com/alexeygrigorev/data-science-interviews) |
| Behavioural | 6 STAR stories: a broken pipeline, a disagreement, a deadline, a mistake you caught, a thing you automated, a thing you learned fast. | Write them yourself |

**One rule:** every claim on your CV should have a project behind it that you can open on screen.

---

# 🇪🇬 Arabic sources

Arabic coverage is strong on the basics and thin on Spark, Airflow and dbt. Use these for the foundations, then the English doors above for the rest.

| Source | What it covers | Type |
|:--|:--|:--|
| [أكاديمية الزيرو: Command Line](https://elzero.org/courses/command-line/) | سطر الأوامر، 27 درس مع واجبات | 🎓 course |
| [أكاديمية الزيرو: Git & GitHub](https://elzero.org/courses/git-and-github/) | Git من أول commit للفروع والـ Pull Requests | 🎓 course |
| [أكاديمية الزيرو: Python](https://elzero.org/courses/python/) | بايثون من الصفر، 152 درس | 🎓 course |
| [أكاديمية الزيرو: MySQL](https://elzero.org/courses/mysql/) | SQL و MySQL، 51 درس | 🎓 course |
| [Muhammed Essa: Data Engineering](https://www.m3aarf.com/certificate/27218/Data-engineering-video) | هندسة البيانات: ETL، SQL، Pandas، Airflow، Spark | 🎓 course |
| [Muhammed Essa: Red Hat Linux](https://www.m3aarf.com/certificate/27287/Red-hat-enterprise-linux-video) | لينكس عملي من الأوامر لإدارة النظام | 🎓 course |
| [Muhammed Essa: قناة اليوتيوب](https://www.youtube.com/c/MuhammedEssa/playlists) | قوائم تشغيل في لينكس وقواعد البيانات وهندسة البيانات | ▶️ video |
| [Learn SQL in Arabic](https://www.youtube.com/playlist?list=PL85D9FC9DFD6B9484) | SQL عملي على مستوى مقرر جامعي | ▶️ video |
| [منصة المدرسة: Git و GitHub](https://almdrasa.com/tracks/programming-foundations/courses/git-github/) | كورس Git مجاني بمسار مرتب | 🎓 course |
| [Docker: سلسلة تعلم](https://www.youtube.com/playlist?list=PLX1bW_GeBRhDkTf_jbdvBbkHs2LCWVeXZ) | Docker من أول صورة للحاويات المتعددة | ▶️ video |
| [Hesham Asem](https://www.youtube.com/c/HeshamAsem) | علم البيانات والبايثون والمكتبات التحليلية | ▶️ video |
| [Ahmed Sami: Spark](https://github.com/ahmedsami76/spark) | نوتبوكس كورس Spark بالعربي | 📖 notebooks |
| [موسوعة حسوب](https://wiki.hsoub.com/) | مرجع عربي للبرمجة وقواعد البيانات ولينكس | 📖 reference |
| [إدراك](https://www.edraak.org/) | دورات عربية مجانية في البيانات والبرمجة | 🎓 course |

---

# 🧰 More free catalogues

| Source | Why it is useful |
|:--|:--|
| [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) | The best free end-to-end course. 12 weeks, real project, active community. |
| [15 Free Data Engineering Courses](https://datatalks.club/blog/free-data-engineering-courses.html) | A maintained list that is honest about what is actually free. |
| [The Data Engineering Handbook](https://github.com/DataExpert-io/data-engineer-handbook) | Free handbook: what to learn, projects, interview questions. |
| [roadmap.sh: Data Engineer](https://roadmap.sh/data-engineer) | Visual map of the field. Use it to spot what you have not touched. |
| [Data Engineering Cookbook](https://github.com/andkret/Cookbook) | Free, opinionated overview of the landscape. |
| [awesome-data-engineering](https://github.com/igorbarinov/awesome-data-engineering) | Big curated link list. Good for tools, not for order. |
| [IBM SkillsBuild](https://skillsbuild.org/learning-catalog/university-catalog) | Free IBM courses and digital credentials for students. |
| [Google Skills](https://www.skills.google/) | Google's free course catalogue. Labs cost credits, so skip them unless a course needs one. |
| [MIT OpenCourseWare](https://ocw.mit.edu/search/?q=data) | Free MIT course materials when you want depth on one topic. |
| [DataTalksClub on YouTube](https://www.youtube.com/@DataTalksClub) | Free workshops and the Zoomcamp lectures. |

---

# ✅ How this list was checked

- Every link was opened in **December 2026** and returned the expected course, book, playlist or docs page.
- Every entry is free to study. Where an account is needed (Kaggle, dbt Learn, Astronomer Academy, Microsoft Learn, AWS Skill Builder, Confluent, m3aarf), the account is free and asks for no payment details. Paid tiers exist on some of those sites, and nothing here points at them.
- Coursera and edX are not used on purpose: free access there depends on audit availability, which differs per course and changes without notice.
- YouTube playlists can be reordered or made private by their owners. If one breaks, open an issue.
- No certificate here costs anything. None of the paths depend on one.

# 🤝 Contributing

Found a dead link, or a free explanation that deserves a place? Open an issue with the link, the topic it belongs to, and how it teaches. Keep the rules: free, verified, one topic at a time.
