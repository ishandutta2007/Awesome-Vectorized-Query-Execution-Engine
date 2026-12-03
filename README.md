# Awesome-Vectorized-Query-Execution-Engine

# Top Vectorized Query Execution Engine Ecosystem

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

## SaaS/Hosted Platforms

- **[Databricks Photon](https://www.databricks.com/)**  
  Native C++ vectorized query engine built on top of Apache Spark, designed for high-throughput batch workloads. Photon kernels use custom GEMM implementations and SIMD acceleration for operations like vector search joins, trading per-request latency for throughput at every opportunity .

- **[Snowflake](https://www.snowflake.com/)**  
  Multi-cluster, shared-data warehouse with vectorized columnar execution using C++ templates. Each virtual warehouse worker processes columnar data with vectorized instructions, supports file pruning via min/max statistics, and uses adaptive joins with bloom filters for runtime optimization .

- **[ClickHouse Cloud](https://clickhouse.com/)**  
  Managed version of the open-source ClickHouse engine; true column-oriented DBMS that processes data in arrays (column chunks) during execution. Combines vectorized query execution with limited runtime code generation for specific operations .

- **[StarRocks (CelerData)](https://www.starrocks.io/)**  
  Fully vectorized execution engine with end-to-end columnar layout across disk, memory, and network. Uses SIMD instructions, low-cardinality global dictionaries, and column pools for memory reuse; reports 3–10× operator performance improvements over non-vectorized baselines .

- **[Apache Doris (VeloDB)](https://doris.apache.org/)**  
  Column-batch query engine where every operator's `get_block()` processes a Block of rows using simple loops with AVX2 (x86) or NEON (ARM) SIMD intrinsics for filters, decimal arithmetic, string comparison, and JSON parsing. The row-based engine was completely removed in v2.0 .

- **[DuckDB (MotherDuck)](https://duckdb.org/)**  
  In-process analytical database with push-based vectorized execution processing batches of 2,048 rows. Automatic parallelization, pipelined execution, and rule-based plus cost-based optimization including filter pushdown, join ordering, and column pruning .

- **[Firebolt](https://www.firebolt.io/)**  
  Cloud data warehouse with native vector search indexing using HNSW graphs. Each tablet maintains transactional index files; vector searches use USearch library with in-memory or disk-backed loading strategies .

- **[Starburst Galaxy](https://www.starburst.io/)**  
  Managed Trino-based MPP query engine with coordinator/worker architecture. Coordinator handles parsing, planning, and optimization; workers execute tasks in parallel. Supports predicate pushdown and partial aggregations across connected data sources .

- **[Dremio](https://www.dremio.com/)**  
  Lakehouse platform using Apache Arrow as internal in-memory format and Arrow Flight for transport, eliminating the serialization tax of row-based JDBC/ODBC. Vectorized Parquet reader and Iceberg-backed Reflections accelerate queries transparently through the cost-based optimizer .

- **[BigQuery](https://cloud.google.com/bigquery)**  
  Google's serverless warehouse with Dremel query engine. Separates compute, storage, and shuffle; uses Superluminal C++ library for high-performance vectorized execution of GoogleSQL expressions, transcoding results to Apache Arrow for external engines .

## Open-Source GitHub Projects

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)**  
  True column-oriented DBMS with vectorized query execution processing data in arrays rather than individual values. Uses SIMD where beneficial, with limited runtime code generation support. Production-grade and widely deployed for real-time analytics .

- **[StarRocks](https://github.com/StarRocks/starrocks)**  
  Fully vectorized execution engine with end-to-end columnar layout, SIMD-optimized operators, low-cardinality dictionaries, and a cascades-like cost-based optimizer. Reports 3–10× operator performance gains and 99 TPC-DS query support .

- **[Apache Doris](https://github.com/apache/doris)**  
  Column-batch execution engine using Block-based processing with AVX2/NEON SIMD intrinsics. Row-based engine removed in v2.0; Pipeline scheduler interleaves CPU-intensive and IO-intensive stages across cores .

- **[DuckDB](https://github.com/duckdb/duckdb)**  
  In-process analytical database with push-based vectorized execution (2,048-row batches), automatic parallelization, and comprehensive optimizer (filter pushdown, join ordering, column pruning, statistics propagation) .

- **[Velox (Meta)](https://github.com/facebookincubator/velox)**  
  High-performance C++ query execution engine and columnar processing library designed as a composable framework for building analytical engines. Features vectorized expression evaluation, arena-based memory allocation, broadcast join caching, and dictionary encoding .

- **[Apache Arrow](https://github.com/apache/arrow)**  
  Cross-language columnar memory format and development platform. Zero-copy architecture enables multiple systems to share data without serialization; foundational to Dremio, BigQuery external access, and many vectorized engines .

### Additional Strong Open-Source Options

- **Daft** — Distributed dataframe library with vectorized execution for structured and unstructured data (images, audio, video); zero-copy memory sharing for custom Python functions .
- **Kùzu** — Embedded property graph database with columnar storage and just-in-time query compilation for analytical graph traversals .
- **DataFusion (Apache Arrow)** — Extensible query engine built on Arrow, used as a foundation for multiple analytical systems.

**Frameworks for building custom systems**: For a **production analytical database**, **ClickHouse** (real-time analytics, wide deployment), **StarRocks** (multi-table joins, CBO maturity), or **Apache Doris** (batch processing, pipeline scheduling) are the primary choices. For **embedded analytics**, **DuckDB** runs in-process with zero configuration. For **building your own engine**, **Velox** provides reusable execution primitives, while **Apache Arrow** supplies the columnar memory format and transport layer. **Dremio** demonstrates the lakehouse pattern with Arrow Flight and Iceberg reflections.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Architecture varies significantly**: ClickHouse, StarRocks, and Doris are complete databases with their own storage layers; DuckDB is embedded; Velox and Arrow are libraries for building engines; Dremio and BigQuery emphasize lakehouse/external data access. These are not direct substitutes—evaluate whether you need a database, an embedded engine, or a framework.
- Vectorization is not a single feature: ClickHouse notes that runtime code generation can outperform pure vectorization when operations fuse well, and StarRocks documents that achieving 5×+ end-to-end gains requires eliminating bottlenecks across every operator, not just enabling SIMD .
- SaaS platforms add managed operations, auto-scaling, and ecosystem integrations that open-source engines require you to build or operate yourself.
- Benchmark claims from vendors (StarRocks 3–10×, etc.) are self-reported and workload-dependent; independent evaluation against your query patterns is essential .

---

**Made for data engineers, database developers, and architects evaluating vectorized execution engines for analytical workloads.**  
Let's make high-performance query execution more open, measurable, and user-controlled.
