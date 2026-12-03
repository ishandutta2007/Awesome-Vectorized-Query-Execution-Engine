![Awesome Vectorized Query Execution Engines](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Vectorized-Query-Execution-Engine

## Top Vectorized Query Execution Engine Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Columnar Execution, SIMD Acceleration & Analytical Query Processing*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Vectorized Query Execution Engines**. These engines process data in batches of thousands of values rather than row-by-row, unlocking CPU SIMD instructions and cache locality to accelerate analytical workloads by orders of magnitude over traditional tuple-at-a-time execution.



**Examples** include Databricks Photon, Snowflake, ClickHouse Cloud, StarRocks, Apache Doris (VeloDB), DuckDB (MotherDuck), Firebolt, Starburst Galaxy, Dremio, BigQuery, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This is one of the strongest categories for open-source alternatives in the entire series. **ClickHouse**, **StarRocks**, **Apache Doris**, and **DuckDB** are all production-grade, fully vectorized engines that compete directly with commercial warehouses on analytical performance. **Velox** (Meta) provides a reusable execution engine framework that powers multiple commercial and open-source systems. The gap versus SaaS is managed operations, auto-scaling, and ecosystem breadth—not core execution speed.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global cloud data warehouse and vectorized query engine market is valued at approximately **$15 billion to $19.5 billion in 2026** (up from ~$11.8B–$16B in 2025), growing at an 18%–27% CAGR. The market is **concentrated** at the top—with the top five platform giants (Snowflake, Google BigQuery, Databricks, AWS Redshift, and Microsoft Fabric) controlling roughly 70%–75% of market share—while the underlying query engine and lakehouse compute layer remains **moderately fragmented** with specialized engines competing on real-time analytics and open table formats.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[BigQuery](https://cloud.google.com/bigquery)** | Google's serverless warehouse with Dremel query engine. Separates compute, storage, and shuffle; uses Superluminal C++ library for high-performance vectorized execution of GoogleSQL expressions, transcoding results to Apache Arrow for external engines. | **$6.25 per TiB** scanned (on-demand), or **$0.04/slot-hour** (Standard Edition) | **Free forever:** 1 TiB of query data processed/month + 10 GiB active storage/month | **Google Cloud:** $70B+ annual run rate (2025); $30.7B Q3 2026 revenue |
| **[Databricks Photon](https://www.databricks.com/)** | Native C++ vectorized query engine built on top of Apache Spark, designed for high-throughput batch workloads. Photon kernels use custom GEMM implementations and SIMD acceleration for operations like vector search joins, trading per-request latency for throughput at every opportunity. | **$0.06–$0.07/DBU** (Operational/AI), **$0.22/DBU** (Classic SQL), **$0.35+/DBU** (Serverless) | **14-day free trial:** $400 in platform credits (user pays underlying cloud VM/storage costs) | **$190B valuation** (Aug 2026); **$7B+ revenue run rate** |
| **[Snowflake](https://www.snowflake.com/)** | Multi-cluster, shared-data warehouse with vectorized columnar execution using C++ templates. Each virtual warehouse worker processes columnar data with vectorized instructions, supports file pruning via min/max statistics, and uses adaptive joins with bloom filters for runtime optimization. | **~$2.00/credit** (Standard Edition on-demand, varies by cloud/region) + ~$23/TB-month storage | **30-day free trial:** $400 in free usage credits (no credit card required) | **$90B–$105B market cap**; **$4.68B FY2026 revenue** |
| **[ClickHouse Cloud](https://clickhouse.com/)** | Managed version of the open-source ClickHouse engine; true column-oriented DBMS that processes data in arrays (column chunks) during execution. Combines vectorized query execution with limited runtime code generation for specific operations. | **$0.2181/compute unit-hour** (Basic plan, 8 GiB RAM / 2 vCPU) + **$25.30/TB-month** storage | **30-day free trial:** $300 in free credits | **$15B valuation** (Jan 2026); **$250M–$350M+ ARR** |
| **[Starburst Galaxy](https://www.starburst.io/)** | Managed Trino-based MPP query engine with coordinator/worker architecture. Coordinator handles parsing, planning, and optimization; workers execute tasks in parallel. Supports predicate pushdown and partial aggregations across connected data sources. | **$0.50/credit** (Pro tier); $0.75/credit (Enterprise) | **Free forever:** Up to 3 clusters (standard execution); plus **30-day Enterprise trial** with $500 credits | **$3.4B peak valuation**; **$100M+ ARR** |
| **[Dremio](https://www.dremio.com/)** | Lakehouse platform using Apache Arrow as internal in-memory format and Arrow Flight for transport, eliminating the serialization tax of row-based JDBC/ODBC. Vectorized Parquet reader and Iceberg-backed Reflections accelerate queries transparently through the cost-based optimizer. | **$0.20/DCU** (Dremio Cloud pay-as-you-go) | **Free forever** Community Edition (10 users, 200 tables, 1,000 views, Small engine); **30-day Cloud trial** with $400 credits | **$2.0B valuation**; **~$41.5M–$66M est. revenue** |
| **[DuckDB (MotherDuck)](https://duckdb.org/)** | In-process analytical database with push-based vectorized execution processing batches of 2,048 rows. Automatic parallelization, pipelined execution, and rule-based plus cost-based optimization including filter pushdown, join ordering, and column pruning. | **$250/month** base fee (Business plan) + metered compute/storage | **Free forever:** 3 internal users, 10 GB storage, 10 hours/month Pulse compute | **$400M valuation**; **~$12M+ est. revenue** |
| **[Firebolt](https://www.firebolt.io/)** | Cloud data warehouse with native vector search indexing using HNSW graphs. Each tablet maintains transactional index files; vector searches use USearch library with in-memory or disk-backed loading strategies. | **~$1.00/hour** compute (billed per second) + **$0.0264/GB-month** storage | **Free trial:** $200 in free trial credits | **~$300M acquisition** by MongoDB (Nov 2026; peak $1.4B in 2022) |
| **[StarRocks (CelerData)](https://www.starrocks.io/)** | Fully vectorized execution engine with end-to-end columnar layout across disk, memory, and network. Uses SIMD instructions, low-cardinality global dictionaries, and column pools for memory reuse; reports 3–10× operator performance improvements over non-vectorized baselines. | **Custom enterprise quote** (consumption-based BYOC/SaaS; Apache 2.0 self-hosted is $0) | **Free trial / developer tier:** Free trial clusters via CelerData/PhoenixAI Cloud console | **$80M Series B**; **~$10M–$11M est. revenue** |
| **[Apache Doris (VeloDB)](https://doris.apache.org/)** | Column-batch query engine where every operator's `get_block()` processes a Block of rows using simple loops with AVX2 (x86) or NEON (ARM) SIMD intrinsics for filters, decimal arithmetic, string comparison, and JSON parsing. The row-based engine was completely removed in v2.0. | **$0.123/vCPU-hour** (SaaS Standard) or **$0.10/vCPU-hour** (BYOC) | **14–30 day free trial** ($300 in cloud credits for SaaS; 30 days free compute fees for BYOC) | **Privately held** (founded May 2023; undisclosed valuation/revenue) |



## 🛠️ Open-Source GitHub Projects

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  True column-oriented DBMS with vectorized query execution processing data in arrays rather than individual values. Uses SIMD where beneficial, with limited runtime code generation support. Production-grade and widely deployed for real-time analytics.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  In-process analytical database with push-based vectorized execution (2,048-row batches), automatic parallelization, and comprehensive optimizer (filter pushdown, join ordering, column pruning, statistics propagation).

- **[Polars](https://github.com/pola-rs/polars)** [![GitHub stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  Blazingly fast DataFrame library in Rust built on Apache Arrow's columnar memory format, featuring multithreaded, SIMD-accelerated vectorized query execution and lazy evaluation.

- **[QuestDB](https://github.com/questdb/questdb)** [![GitHub stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  High-performance open-source time-series database with column-oriented storage and SIMD-accelerated vectorized SQL execution for ultra-low-latency ingestion and analytical queries.

- **[Apache Arrow](https://github.com/apache/arrow)** [![GitHub stars](https://img.shields.io/github/stars/apache/arrow?style=social&color=white)](https://github.com/apache/arrow/stargazers)  
  Cross-language columnar memory format and development platform. Zero-copy architecture enables multiple systems to share data without serialization; foundational to Dremio, BigQuery external access, and many vectorized engines.

- **[Apache Doris](https://github.com/apache/doris)** [![GitHub stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Column-batch execution engine using Block-based processing with AVX2/NEON SIMD intrinsics. Row-based engine removed in v2.0; Pipeline scheduler interleaves CPU-intensive and IO-intensive stages across cores.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed SQL query engine designed for fast analytic queries against data of any size, using columnar in-memory pages and pipelined vectorized execution across federated data sources.

- **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Fully vectorized execution engine with end-to-end columnar layout, SIMD-optimized operators, low-cardinality dictionaries, and a cascades-like cost-based optimizer. Reports 3–10× operator performance gains and 99 TPC-DS query support.

- **[Apache DataFusion](https://github.com/apache/datafusion)** [![GitHub stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers)  
  Extensible query execution framework written in Rust that uses Apache Arrow as its in-memory format, serving as the foundation for multiple modern analytical databases and engines.

- **[Daft](https://github.com/Eventual-Inc/Daft)** [![GitHub stars](https://img.shields.io/github/stars/Eventual-Inc/Daft?style=social&color=white)](https://github.com/Eventual-Inc/Daft/stargazers)  
  Distributed dataframe library with vectorized execution for structured and unstructured data (images, audio, video); zero-copy memory sharing for custom Python functions.

- **[Velox (Meta)](https://github.com/facebookincubator/velox)** [![GitHub stars](https://img.shields.io/github/stars/facebookincubator/velox?style=social&color=white)](https://github.com/facebookincubator/velox/stargazers)  
  High-performance C++ query execution engine and columnar processing library designed as a composable framework for building analytical engines. Features vectorized expression evaluation, arena-based memory allocation, broadcast join caching, and dictionary encoding.

- **[Kùzu](https://github.com/kuzudb/kuzu)** [![GitHub stars](https://img.shields.io/github/stars/kuzudb/kuzu?style=social&color=white)](https://github.com/kuzudb/kuzu/stargazers)  
  Embedded property graph database with columnar storage and just-in-time query compilation for analytical graph traversals.



**Frameworks for building custom systems**: For a **production analytical database**, **ClickHouse** (real-time analytics, wide deployment), **StarRocks** (multi-table joins, CBO maturity), or **Apache Doris** (batch processing, pipeline scheduling) are the primary choices. For **embedded analytics**, **DuckDB** runs in-process with zero configuration. For **building your own engine**, **Velox** provides reusable execution primitives, while **Apache Arrow** supplies the columnar memory format and transport layer. **Dremio** demonstrates the lakehouse pattern with Arrow Flight and Iceberg reflections.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Architecture varies significantly**: ClickHouse, StarRocks, and Doris are complete databases with their own storage layers; DuckDB is embedded; Velox and Arrow are libraries for building engines; Dremio and BigQuery emphasize lakehouse/external data access. These are not direct substitutes—evaluate whether you need a database, an embedded engine, or a framework.

- Vectorization is not a single feature: ClickHouse notes that runtime code generation can outperform pure vectorization when operations fuse well, and StarRocks documents that achieving 5×+ end-to-end gains requires eliminating bottlenecks across every operator, not just enabling SIMD .

- SaaS platforms add managed operations, auto-scaling, and ecosystem integrations that open-source engines require you to build or operate yourself.

- Benchmark claims from vendors (StarRocks 3–10×, etc.) are self-reported and workload-dependent; independent evaluation against your query patterns is essential .



## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Vectorized-Query-Execution-Engine&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Vectorized-Query-Execution-Engine&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated list of Vectorized Query Execution Engines! If you found this resource helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new engines or updates
- 📢 **Sharing** it with your data engineering & database community

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

**Made for data engineers, database developers, and architects evaluating vectorized execution engines for analytical workloads.**  

Let's make high-performance query execution more open, measurable, and user-controlled.
