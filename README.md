# AI Data Intelligence Analyst

An AI business intelligence application: ask a business question in plain English and get a validated SQL query, an automatically chosen chart, a data table and a short business insight, all from a MySQL database.

The LLM never touches the database. It only writes SQL, and every query is validated and run on a read-only account.

![AI Analyst answering a question](github/02-ai-analyst-answer.png)

## How it works

![How a question becomes an answer](github/project-flow.png)

![System workflow](github/project-workflow.png)

## Screenshots

| Dashboard | Follow-up question with memory |
|---|---|
| ![Dashboard](github/01-dashboard.png) | ![Follow-up question](github/03-follow-up-question.png) |
| **Data Explorer** | **Shipments analytics** |
| ![Data Explorer](github/04-data-explorer.png) | ![Shipments analytics](github/05-shipments-analytics.png) |

## Features

- **Text-to-SQL with RAG:** ChromaDB retrieves the schema, KPI definitions and example SQL, and the LLM writes the query
- **SQL safety:** an AST validator allows one read-only SELECT on known tables. Rejected SQL goes back to the LLM to fix (up to 3 attempts).
- **Automatic charts:** bar, line, doughnut, scatter or KPI card, chosen from the shape of the result
- **Conversation memory:** follow-ups like "Now show their monthly revenue" keep the context
- **KPI dashboards:** revenue, profit, products, customers, regions and shipments
- **Data Explorer:** tables, keys and relationships discovered from MySQL metadata
- **Forecasting:** a scikit-learn revenue model tested on a 6-month holdout
- **PySpark pipeline:** builds aggregate analytics tables
- **Query history:** re-run past analyses and export to CSV, Excel or PDF

## Tech stack

Python · Django · Django REST Framework · MySQL · ChromaDB · Groq / Claude · sqlglot · pandas · PySpark · scikit-learn · Chart.js

## About the data

The demo uses a synthetic e-commerce dataset modelled on a Gulf marketplace: 11 tables and 50,000 order lines from 2024 to 2026. It is generated data, not any real company's records.

> This repository contains the project's screenshots and diagrams only. The source code is not included.
