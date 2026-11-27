<div align="center">

# Sihle Dube
### **Data & AI Engineer | Solutions Architect**
📍 Johannesburg, South Africa (Open to On-Site, Hybrid & Remote) &nbsp;|&nbsp; 📧 [Sihledube589@gmail.com](mailto:Sihledube589@gmail.com)

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/sihledube17)
[![Polars](https://img.shields.io/badge/Polars-DataFrames-CD792C?style=for-the-badge&logo=polars&logoColor=white)](https://github.com/sihledube17)
[![DuckDB](https://img.shields.io/badge/DuckDB-OLAP-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)](https://github.com/sihledube17)
[![Pandas](https://img.shields.io/badge/Pandas-ETL-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://github.com/sihledube17)
[![Pydantic](https://img.shields.io/badge/Pydantic-Data_Contracts-E92063?style=for-the-badge&logo=pydantic&logoColor=white)](https://github.com/sihledube17)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://github.com/sihledube17)
[![Streamlit](https://img.shields.io/badge/Streamlit-Data_Apps-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://github.com/sihledube17)
[![Next.js](https://img.shields.io/badge/Next.js_14-TypeScript-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://github.com/sihledube17)
[![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://github.com/sihledube17)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/sihledube17)

</div>

---

## 👨‍💻 Executive Overview

Production-focused **Data & AI Engineer** and **Solutions Architect**—trained in software development, data engineering, and systems architecture since the age of 14—specializing in transforming high-volume, unstructured operational telemetry into automated ETL pipelines, full-stack analytics applications, and executive decision intelligence systems.

- 🚀 **Enterprise Production Impact:** Architected and deployed an end-to-end telemetry & financial reconciliation platform processing **273,000+ event log rows** across **168+ active users**, cutting monthly operational variance by **76%** and driving billable capacity delivery from **98.77% to 99.68%**.
- ⚡ **Modern Data Stack:** Deep expertise across **Python (`Polars`, `DuckDB`, `Pandas`, `Pydantic`, `PyArrow`, `OpenPyXL`)**, **SQL (`PostgreSQL`, `SQLite`, `DuckDB`)**, **Cloud Sync (`Supabase`, `Prisma ORM`, `Google Drive API`)**, and **Full-Stack TypeScript (`Next.js 14`, `React 18`, `Zustand`, `Tailwind CSS`)**.
- 🧠 **AI & Automation Engineering:** Designing deterministic data contracts, Dead-Letter Queue (DLQ) ingestion routers, time-series shift stitching engines, and automated multi-sheet BI report compilers.

---

## 🏗️ Flagship Production Repositories

### 1. 📊 [`enterprise-telemetry-reconciler`](https://github.com/sihledube17/enterprise-telemetry-reconciler)
> **Production Contact Center Telemetry, Shift Chronology & Financial Reconciliation Platform**  
> *Tech Stack:* `Python` • `Pandas` • `Streamlit` • `Plotly` • `OpenPyXL` • `SQLite` • `Supabase` • `Docker` • `Pytest`
- **Multi-Mode Ingestion & Midnight Shift Stitching:** Ingests raw telemetry `.csv` / `.zip` exports and 273k+ row Master Schedule files, contiguously stitching afternoon, twilight, and night shifts across midnight calendar boundaries while excluding prior-day tails.
- **3-Mode Mathematical & Financial Valuation Engine:** Reconciles *Mode 1 (Productive Time & Adherence)*, *Mode 2 (Net-Billable Department Hours)*, and *Perspective 2 (Scheduled Absence Capacity & USD/ZAR Revenue Impact)*.
- **Automated Executive PIVOT Scorecard Compiler:** Programmatically generates multi-sheet Excel workbooks with Red/Amber/Green KPI conditional styling, embedded charts, and Pareto leakage curves.

### 2. ⚡ [`modern-data-engineering-pipelines`](https://github.com/sihledube17/modern-data-engineering-pipelines)
> **High-Throughput Data Contracts, Dead-Letter Queue (DLQ) Routing & Zero-Copy DuckDB/Polars OLAP**  
> *Tech Stack:* `Python 3.12+` • `Polars` • `DuckDB` • `Pydantic v2` • `HTTPX` • `Pytest` • `Ruff` • `uv`
- **Strict Ingestion Data Contracts:** Enforces `Pydantic v2` schema validation at the ingestion boundary for messy JSON Lines (`.jsonl`) event streams, normalizing currencies/amounts and routing malformed records to an auditable Dead-Letter Queue (DLQ) without halting pipeline execution.
- **Zero-Copy Vectorized OLAP:** Converts validated events into `Polars` DataFrames and executes analytical SQL window functions (`RANK() OVER`, multi-currency FX aggregations) directly in-memory via `DuckDB`.

### 3. 🌐 [`nextjs-workforce-reconciliation-suite`](https://github.com/sihledube17/nextjs-workforce-reconciliation-suite)
> **Full-Stack TypeScript Telemetry Analytics & Interactive Shift Timeline Suite**  
> *Tech Stack:* `Next.js 14` • `React 18` • `TypeScript` • `Prisma ORM` • `Zustand` • `Tailwind CSS` • `SheetJS (XLSX)`
- **Type-Safe Reconciliation Engine:** Full-stack web architecture featuring deterministic agent identity resolution, semicolon/comma telemetry parsing, midnight-crossover shift reconstruction, and interactive Gantt timeline drawers.
- **Role-Based Executive Dashboard:** Real-time KPI summary cards, 6-bucket leakage matrix tables, and instant synthetic sample dataset generation for zero-config live demos.

---

## 🛠️ Architecture & Engineering Matrix

| Domain | Core Technologies & Capabilities |
| :--- | :--- |
| **Data Engineering & ETL** | `Python 3.12+`, `Polars`, `DuckDB`, `Pandas`, `NumPy`, `PyArrow`, `Pydantic v2`, Dead-Letter Queue (DLQ) Routing, Time-Series Event Stitching |
| **Databases & Cloud Sync** | `PostgreSQL`, `Supabase`, `SQLite`, `DuckDB OLAP`, `Prisma ORM`, `Google Drive API Sync` |
| **Full-Stack & BI Web Apps** | `Streamlit`, `Next.js 14 (App Router)`, `React 18`, `TypeScript`, `Zustand`, `Tailwind CSS`, `Plotly`, `OpenPyXL` Automated Excel Compilers |
| **DevOps, Testing & Tooling** | `Docker`, `Git`, `Pytest`, `Ruff`, `uv`, Role-Based Access Control (`RBAC` / `Bcrypt`) |
