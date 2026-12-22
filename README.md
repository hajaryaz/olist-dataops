# Olist DataOps – End-to-End Data Pipeline

![Python](https://img.shields.io/badge/Python-3.11-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791)
![Airflow](https://img.shields.io/badge/Apache-Airflow-017CEE)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)
![CI](https://github.com/hajaryaz/olist-dataops/actions/workflows/ci.yml/badge.svg)

An end-to-end DataOps pipeline that automates data ingestion,
transformation, quality validation, publication and monitoring
using the Brazilian Olist e-commerce dataset.

The project ensures that only validated data reaches business
tables while providing continuous visibility into pipeline health
and data quality.

## Architecture

```mermaid
flowchart LR
    A[Olist CSV Files] --> B[Python Ingestion]
    B --> C[(PostgreSQL RAW)]
    C --> D[PySpark]
    D --> E[(PostgreSQL STAGING)]
    E --> F{Great Expectations}
    F -->|PASS| G[(PostgreSQL MARTS)]
    F -->|FAIL| H[Block Publication]

    I[Apache Airflow] -.-> B
    I -.-> D
    I -.-> F

    G --> J[Metrics Exporter]
    H --> J
    J --> K[Pushgateway]
    K --> L[Prometheus]
    L --> M[Grafana]
    M --> N[Discord Alerts]
```

## Technology Stack

| Component | Technology |
|-----------|------------|
| Ingestion | Python, Psycopg |
| Data processing | Apache PySpark |
| Storage | PostgreSQL |
| Data quality | Great Expectations |
| Orchestration | Apache Airflow |
| Testing | Pytest, Chispa, Ruff |
| CI & Image Registry | GitHub Actions, GHCR |
| Containerization | Docker Compose |
| Monitoring | Pushgateway, Prometheus, Grafana |
| Alerting | Discord Webhooks |

## Data Quality Gates

The project implements two complementary quality gates.

| | CI Quality Gate | Runtime Quality Gate |
|---|---|---|
| Execution | GitHub Actions | Apache Airflow |
| Trigger | Pull request | Pipeline execution |
| Data | Test fixtures | Ingested data |
| Failure | Block merge | Block publication |

Validation rules include uniqueness, missing values, non-negative
payments, referential integrity, row count and data freshness.

When validation fails, previously published data remains available.

## Getting Started

### Prerequisites

- Docker Desktop and Docker Compose
- Git
- [Olist Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- Discord webhook for notifications

### 1. Clone the repository

```bash
git clone https://github.com/hajaryaz/olist-dataops.git
cd olist-dataops
```

### 2. Configure the environment

```powershell
Copy-Item .env.example .env
```

Configure PostgreSQL credentials and the Discord webhook in `.env`.

Place the nine original Olist CSV files inside `data/raw/`.

### 3. Build and initialize the application

```bash
docker compose build app
docker compose up -d --wait postgres
```

Create the Airflow metadata database on first installation,
replacing `<POSTGRES_USER>` with your configured username.

```bash
docker compose exec postgres createdb -U <POSTGRES_USER> airflow
```

### 4. Start the services

```bash
docker compose up -d
```

Create an Airflow administrator on first installation.

```bash
docker compose exec airflow-webserver /opt/airflow-venv/bin/airflow users create --username admin --firstname Admin --lastname User --role Admin --email admin@example.com
```

Open Airflow, enable and trigger the `olist_pipeline` DAG.

## Service Access

| Service | URL |
|---------|-----|
| Airflow | http://localhost:8080 |
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Pushgateway | http://localhost:9091 |

## CI/CD

GitHub Actions automatically validates pull requests and publishes
versioned Docker images after merging into `main`.

```text
Pull Request → Ruff → Pytest → Quality Gate
                                  ↓
                              Merge to main
                                  ↓
                         Docker Build → GHCR
```

Docker image:

```text
ghcr.io/hajaryaz/olist-dataops:latest
```

Images are also tagged with their Git commit SHA for traceability.

## Monitoring & Alerting

Grafana dashboards and alert rules are automatically provisioned
using version-controlled YAML and JSON configuration files.

The dashboard monitors six indicators:

- Pipeline execution status
- Data quality success rate
- Failed quality checks
- Pipeline execution duration
- Data freshness
- Time since the last metrics push

Discord notifications are configured for pipeline failures
and recovery.

## Testing

Run the automated test suite:

```bash
docker compose run --rm app python -m pytest tests/ -v
```

Run code quality checks:

```bash
docker compose run --rm app ruff check .
```

## Failure Simulation

A controlled data quality failure was simulated by increasing
the minimum expected order count above the actual dataset size.

| Indicator | Normal | Incident | Recovery |
|-----------|--------|----------|----------|
| Pipeline Status | SUCCESS | FAILED | SUCCESS |
| Data Quality | 100% | 87.5% | 100% |
| Failed Checks | 0 | 1 | 0 |
| Publication | Allowed | Blocked | Allowed |

The incident triggered a Grafana alert and a Discord notification.

## Infrastructure & Deployment

Kubernetes deployment using Terraform, kind, Helm and GitHub Actions
is currently under integration.

## Contributors

**ENSAH – DevOps Project | Team 13**

| Contributor | Responsibilities |
|-------------|------------------|
| Hajar El Yazri | Data pipeline, quality gates, orchestration, CI, GHCR and local monitoring |
| Maroua | Infrastructure, Kubernetes deployment, CD, rollback and monitoring integration |
