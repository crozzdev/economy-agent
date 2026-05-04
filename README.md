# 📊 Ask the US Economy

A conversational AI agent that answers plain-English questions about the US economy, powered entirely by Snowflake.

It combines three key economic indicators — **CPI (inflation)**, **unemployment rate**, and **30-year mortgage rate** — into a single auto-refreshing pipeline, then exposes them through Cortex Analyst and a Streamlit chat interface.

## Architecture

```
Snowflake Marketplace (free public data)
    ├── FINANCIAL_ECONOMIC_INDICATORS_TIMESERIES  →  CPI, Unemployment
    └── FREDDIE_MAC_HOUSING_TIMESERIES            →  30Y Mortgage Rate
                        │
                Snowpark (prototype)
                        │
                Dynamic Table (auto-refresh, 1h lag)
                  ECONOMIC_DASHBOARD_LIVE
                        │
                Semantic View (data dictionary for AI)
                  ECONOMIC_DASHBOARD_SEMANTIC
                        │
            ┌───────────┼───────────┐
      Cortex Analyst  Streamlit App  REST API
       (Snowsight)    (in Snowflake)  (external)
```

## Data Sources

All data comes from [Snowflake Public Data (Free)](https://app.snowflake.com/marketplace/listing/GZTSZ290BV255/snowflake-public-data-products-snowflake-public-data-free) — 90+ public domain sources, zero ETL.

| Metric | Source Table | Description |
|---|---|---|
| CPI | `FINANCIAL_ECONOMIC_INDICATORS_TIMESERIES` | Consumer Price Index, base 1982-84=100. A value of 324 ≈ 3.24× the base period. |
| Unemployment Rate | `FINANCIAL_ECONOMIC_INDICATORS_TIMESERIES` | Stored as a decimal (0.041 = 4.1%). Ages 20+, seasonally adjusted. |
| 30Y Mortgage Rate | `FREDDIE_MAC_HOUSING_TIMESERIES` | Weekly national average. Stored as a decimal (0.0626 = 6.26%). |

## Prerequisites

- A [free Snowflake account](https://signup.snowflake.com/)
- The **Snowflake Public Data (Free)** dataset installed from the Marketplace
- Python 3.12+
- [uv](https://docs.astral.sh/uv/getting-started/installation/) (recommended) or pip

## Setup

### 1. Clone and install dependencies

```bash
git clone <repo-url>
cd economy-agent
uv sync
```

Or with pip:

```bash
pip install "snowflake-snowpark-python[pandas]" snowflake-connector-python python-dotenv ipykernel
```

### 2. Configure environment variables

Copy the example file and fill in your Snowflake credentials:

```bash
cp .env.example .env
```

`.env` fields:

| Variable | Description |
|---|---|
| `ACCOUNT` | Your Snowflake account identifier (e.g. `myorg-myaccount`) |
| `USER` | Snowflake username |
| `PASSWORD` | Snowflake password |
| `ROLE` | Snowflake role (default: `ACCOUNTADMIN`) |
| `WAREHOUSE` | Compute warehouse (default: `COMPUTE_WH`) |
| `DATABASE` | Project database (default: `ECON_AGENT_DB`) |
| `SCHEMA` | Project schema (default: `ANALYTICS`) |

### 3. Create Snowflake objects

Run the following SQL in a **Snowsight worksheet**:

```sql
CREATE DATABASE IF NOT EXISTS ECON_AGENT_DB;
CREATE SCHEMA IF NOT EXISTS ECON_AGENT_DB.ANALYTICS;

CREATE WAREHOUSE IF NOT EXISTS COMPUTE_WH
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE;
```

### 4. Create the Dynamic Table

This materializes the combined economic data and auto-refreshes every hour:

```sql
USE DATABASE ECON_AGENT_DB;
USE SCHEMA ANALYTICS;

CREATE OR REPLACE DYNAMIC TABLE ECONOMIC_DASHBOARD_LIVE
  TARGET_LAG = '1 hour'
  WAREHOUSE = COMPUTE_WH
AS
SELECT
    DATE,
    MAX(CASE WHEN METRIC = 'CPI' THEN VALUE END)               AS CPI,
    MAX(CASE WHEN METRIC = 'UNEMPLOYMENT_RATE' THEN VALUE END)  AS UNEMPLOYMENT_RATE,
    MAX(CASE WHEN METRIC = 'MORTGAGE_RATE_30Y' THEN VALUE END)  AS MORTGAGE_RATE_30Y
FROM (
    SELECT DATE, VALUE::DOUBLE AS VALUE, 'CPI' AS METRIC
    FROM SNOWFLAKE_PUBLIC_DATA_FREE.PUBLIC_DATA_FREE.FINANCIAL_ECONOMIC_INDICATORS_TIMESERIES
    WHERE GEO_ID = 'country/USA'
      AND VARIABLE_NAME = 'CPI: All items, Monthly, 1982-84 Index Date (Seasonally adjusted)'
    UNION ALL
    SELECT DATE, VALUE::DOUBLE, 'UNEMPLOYMENT_RATE'
    FROM SNOWFLAKE_PUBLIC_DATA_FREE.PUBLIC_DATA_FREE.FINANCIAL_ECONOMIC_INDICATORS_TIMESERIES
    WHERE GEO_ID = 'country/USA'
      AND VARIABLE_NAME = 'Current Labor Force: Unemployment Rate - 20 yrs. & over, Monthly (Seasonally adjusted)'
    UNION ALL
    SELECT DATE, VALUE::DOUBLE, 'MORTGAGE_RATE_30Y'
    FROM SNOWFLAKE_PUBLIC_DATA_FREE.PUBLIC_DATA_FREE.FREDDIE_MAC_HOUSING_TIMESERIES
    WHERE VARIABLE_NAME = '30-Year Fixed Rate Mortgage Rate, National Average'
)
GROUP BY DATE;
```

### 5. Create the Semantic View

In Snowsight: **AI & ML → Cortex Analyst → Create new → Create new Semantic View**

- **Location:** `ECON_AGENT_DB.ANALYTICS`
- **Name:** `ECONOMIC_DASHBOARD_SEMANTIC`
- **Table:** `ECONOMIC_DASHBOARD_LIVE`
- **Columns:** DATE, CPI, UNEMPLOYMENT_RATE, MORTGAGE_RATE_30Y
- Add descriptions for each metric so Cortex Analyst understands the data (see the notebook for details)

## Usage

### Option A: Cortex Analyst (Snowsight)

Navigate to **AI & ML → Cortex Analyst**, select `ECONOMIC_DASHBOARD_SEMANTIC`, and ask questions like:

- *What is the current unemployment rate?*
- *How has CPI changed over the last 2 years?*
- *What is the 30-year mortgage rate now vs a year ago?*

### Option B: Streamlit App (in Snowflake)

In Snowsight: **Projects → Streamlit → + Streamlit App**

- **App name:** Ask the US Economy
- **Database/Schema/Warehouse:** `ECON_AGENT_DB` / `ANALYTICS` / `COMPUTE_WH`
- **Package:** `snowflake-ml-python`
- Paste the Streamlit code from the notebook (Part 5B)

The app shows live metric cards and a chat interface powered by Cortex `mistral-large`.

### Option C: REST API (external apps)

Call Cortex Analyst from any backend, Slack bot, or mobile app using the Snowflake REST API. See the notebook (Part 5C) for a working example that:

1. Authenticates and obtains a session token
2. Sends a natural-language question to the `/api/v2/cortex/analyst/message` endpoint
3. Receives generated SQL and executes it

## Notebook Walkthrough

The `economy-agent.ipynb` notebook covers the full build in five parts:

| Part | Topic | What You Do |
|---|---|---|
| 1 | Explore the Data | Query the raw Marketplace tables in Snowsight |
| 2 | Snowpark Prototype | Connect from Python, filter/union/pivot interactively |
| 3 | Dynamic Table | Promote the prototype to an auto-refreshing table |
| 4 | Semantic View | Create a data dictionary so Cortex Analyst understands the schema |
| 5 | Agent Interfaces | Demo Cortex Analyst, build a Streamlit app, call the REST API |

## Project Structure

```
economy-agent/
├── economy-agent.ipynb   # Full walkthrough notebook
├── pyproject.toml        # Project metadata and dependencies
├── .env.example          # Template for Snowflake credentials
├── .env                  # Your credentials (git-ignored)
├── .python-version       # Python 3.12
└── README.md
```

## Tech Stack

- **Snowflake Marketplace** — free public economic data
- **Snowpark Python** — PySpark-like API for prototyping transforms
- **Dynamic Tables** — auto-refreshing materialized pipeline
- **Semantic Views** — AI-readable data dictionary
- **Cortex Analyst** — natural-language SQL generation
- **Cortex LLM (mistral-large)** — chat completions for the Streamlit app
- **Streamlit in Snowflake** — interactive dashboard and chat UI

### Credits

Project idea by [Tech with Tim](https://www.techwithtim.net/snowflake-economy-agent)