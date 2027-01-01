# WildTrack Conservation Alliance — SQL Insight Report

An end-to-end SQL portfolio project analyzing **75 operational prompts** across wildlife GPS collar telemetry in **MariaDB (MySQL-compatible)**, backed by an EER diagram, a full SQL script, and a 37-page insight report.

## Dataset & Scope
- **Reserves:** 15
- **Species:** 25
- **Tracked Animals:** 200
- **GPS Pings:** 9,760
- **Methodology:** Mutating statements (`UPDATE`, `DELETE`) were tested and rolled back during verification so reported insights reflect the original dataset. Result tables in the PDF show initial rows only.

## Entity-Relationship (EER) Diagram
![WildTrack EER Diagram](WildTrack_Conservation_Project_Species_Data_Schema.png)

- **Reserves** (`reserve_id` PK) `1 ──<` **Animals** (`animal_id` PK, `species_id` FK, `reserve_id` FK)
- **Species** (`species_id` PK) `1 ──<` **Animals**
- **Animals** `1 ──<` **GPSLogs** (`log_id` PK, `animal_id` FK)

## Repository Contents
- `sql/wildtrack_insights_75.sql` — Queries and DDL/DCL/view definitions for Insights 1–75.
- `docs/WildTrack_Insight_Report.pdf` — Formatted 37-page walkthrough with prompts, queries, sample outputs, and findings.
- `assets/eer-diagram.png` — Database schema diagram.

## Key SQL Techniques Covered
- **Aggregations & Filtering:** `COUNT`, `AVG`, `MIN`/`MAX`, `GROUP BY`, `HAVING`, `CASE`
- **CTEs & Window Functions:** `ROW_NUMBER()`, `RANK()`, `NTILE()`, `LAG()`, `LEAD()`, rolling `AVG() OVER (... ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)`
- **Schema, Views & Indexing:** `CREATE VIEW`, `CREATE INDEX`, `CHECK`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`
- **Access Control:** `CREATE USER`, `DROP USER`, `GRANT`, roles (`MySQL 8` syntax notes)

## Executive Findings & Caveats
- **Data feed check:** No recent pings were arriving at report time, so stale-collar alerts need to be separated from ingestion/feed outages.
- **Battery & collar age:** Latest-ping battery health averages **51.07%**, yet **31 animals are below 15%** and **173 of 200 collars (86.5%)** were fitted more than two years ago—making latest-ping snapshots and phased replacements more actionable than reserve averages.
- **Conservation priority:** **16 of 25 species** have fewer than 10 tracked individuals (**Clouded Leopard** has 3; **Striped Hyena** leads with 16), and **21 animals** are Critically Endangered (average estimated age **12.95 years**).
- **Coverage & thresholds:** All 15 reserves have collared animals, but **8 of 15** flag as under-monitored under the report's area-density assumptions, and speed/movement cut-offs (such as 15 km/h) warrant species-level calibration.
- **Schema & script notes:** Several DDL/DCL examples in the report note pre-existing constraints/indexes, placeholder credentials, or environment-specific assumptions to review before running in production.
