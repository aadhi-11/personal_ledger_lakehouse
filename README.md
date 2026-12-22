<div align="center">

# Personal Ledger
### A Lakehouse for Personal Finance Analytics

**From raw bank statements to meaningful financial insights.**

![Architecture](docs/architecture-reference.webp)

*Reference architecture — AWS S3 · Databricks · Delta Lake · SQL Warehouse · Genie*

</div>

---

## Overview

**Personal Ledger** is a personal-finance data platform designed to bring transaction records from multiple sources into one analytics-ready environment.

The architecture uses **Amazon S3** as the landing area and **Databricks Medallion Architecture** to progressively organize transaction data into Bronze, Silver, and Gold layers. The curated Gold data is made available through a **Databricks SQL Warehouse**, with a **Genie dashboard** serving as the analysis and insight experience.

The goal is simple: turn separate CSV exports into a consistent foundation for understanding personal spending and transaction activity.

## Architecture at a Glance

```mermaid
flowchart LR
    subgraph Sources["Data sources"]
        H["HDFC Bank<br/>Transactions (.csv)"]
        J["Jupiter<br/>Transactions (.csv)"]
    end

    S3["AWS S3<br/>Landing folders"]
    AL["Databricks Auto Loader<br/>CSV ingestion"]

    subgraph Lakehouse["Databricks · Medallion architecture"]
        B["Bronze<br/>Raw transactions"]
        S["Silver<br/>Cleaned & transformed"]
        G["Gold<br/>Business-ready data"]
        B --> S --> G
    end

    WH["Databricks SQL Warehouse<br/>Query serving"]
    GENIE["Genie dashboard<br/>Transaction insights"]

    H --> S3
    J -->|"Manual CSV upload"| S3
    S3 --> AL --> B
    G --> WH --> GENIE
```

### End-to-end data flow

1. **Collect** — Export transaction CSV files from HDFC Bank and Jupiter.
2. **Land** — Place the files in the appropriate Amazon S3 landing folders. The illustrated Jupiter flow uses a manual CSV upload to S3.
3. **Ingest** — Use Databricks Auto Loader to ingest CSV files from the landing area.
4. **Preserve raw data** — Store ingested transactions in the Bronze layer.
5. **Prepare trusted data** — Clean and transform transaction records in Silver.
6. **Publish analytics data** — Organize business-ready transaction data in Gold.
7. **Serve and explore** — Query curated data through a Databricks SQL Warehouse and surface transaction insights in a Genie dashboard.

## Lakehouse Layers

| Layer | Purpose | What it represents |
|---|---|---|
| **Bronze** | Raw ingestion | Transaction records as ingested from source files. |
| **Silver** | Data quality and transformation | Cleaned and transformed transaction records. |
| **Gold** | Analytics-ready data | Business-ready data prepared for querying and insights. |

The layers separate ingestion, refinement, and consumption so that downstream analytics can use curated data without losing the raw-ingestion stage.

## Technology Stack

| Component | Responsibility in this architecture |
|---|---|
| **HDFC Bank CSV** | Transaction source |
| **Jupiter CSV** | Transaction source |
| **Amazon S3** | Cloud landing storage for source files |
| **Databricks Auto Loader** | Incremental file ingestion into the lakehouse |
| **Databricks / Delta Lake** | Lakehouse processing and Medallion-layer organization |
| **Databricks SQL Warehouse** | SQL query-serving layer |
| **Genie dashboard** | Conversational / assisted exploration of transaction insights |

## Analytics Experience

The Gold layer is the consumption-ready output of the pipeline. It feeds the SQL Warehouse, which in turn supports the Genie dashboard.

This creates a clear separation between:

- **Data engineering:** landing, ingestion, cleaning, transformation, and curation.
- **Data consumption:** querying curated data and exploring transaction insights.

## Suggested Repository Layout

The following is a suggested organization for implementing the architecture; adapt it to the actual notebooks, jobs, and scripts in the project.

```text
personal-ledger/
├── README.md
├── docs/
│   └── architecture-reference.webp
├── data/
│   └── sample/                 # Optional, sanitized sample CSVs
├── notebooks/
│   ├── 01_bronze_ingestion
│   ├── 02_silver_transformation
│   └── 03_gold_modeling
└── sql/
    └── analytics_queries
```

## Project Outcomes

The architecture is intended to provide:

- A consolidated view of transactions from multiple financial sources.
- A repeatable path from CSV landing to curated analytics data.
- Clear separation of raw, refined, and business-ready data.
- A SQL-based serving layer for downstream analysis.
- A dashboard experience focused on personal transaction insights.

## Implementation Notes

- The diagram identifies the source files as CSV transaction exports.
- HDFC Bank and Jupiter are shown as the two source systems.
- The Jupiter source is explicitly shown using a manual CSV upload to S3.
- Auto Loader is shown as the ingestion mechanism between S3 and Bronze.
- The diagram does not specify the exact schema, cleansing rules, business metrics, table names, orchestration schedule, or access-control configuration. Those details should be documented as they are implemented.
- Use sanitized or synthetic transaction data in public repositories. Do not commit account numbers, card details, personal identifiers, or unredacted bank statements.

## Current Architecture Scope

This README documents the architecture represented in the supplied reference diagram. It describes the components and data flow shown there; it does not claim that every suggested folder, notebook, transformation, or dashboard feature has already been implemented.

---

<div align="center">

**Personal Ledger**  
*Turning transaction data into financial clarity.*

</div>
