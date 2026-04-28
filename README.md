# Personal Data Engineering Portfolio

A hands-on data engineering project built to learn and demonstrate core DE skills using a modern open-source + AWS stack.

## Stack
- **Transformation:** dbt (data build tool)
- **Orchestration:** Apache Airflow
- **Infrastructure:** AWS (S3, IAM) via Terraform
- **Language:** Python 3.12
- **Future:** Kafka (streaming)

## Project Phases

### Phase 1 — dbt (`/dbt`)
- Build staging and marts models
- Write schema tests and documentation
- Learn dimensional modeling

### Phase 2 — Terraform (`/terraform`)
- Provision S3 buckets for raw and processed data
- Set up IAM roles and policies

### Phase 3 — Airflow (`/airflow`)
- Orchestrate ingestion and dbt runs as DAGs
- Schedule and monitor pipelines

### Phase 4 — Kafka (`/kafka`)
- Producer/consumer scripts for event streaming (future)

## Docs (`/docs`)
Screenshots, lineage diagrams, and architecture notes.

## Getting Started
```bash
# Clone the repo
git clone https://github.com/NicoAbuchar90/personal_data_eng.git
cd personal_data_eng
```
