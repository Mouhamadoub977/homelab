# 08 · Roadmap and risk register

## Phases

| Phase | Target | State |
|---|---|---|
| A | Ubuntu/SSH/Tailscale, repository baseline | Done |
| B | Ansible SSH inventory and read-only audit | Done; roles and Vault next |
| C | Docker Engine/Compose, PostGIS | Done |
| D | S3-compatible storage, manual ETL | Done |
| E | Airflow and a working ETL DAG | UI online; DAG **not picked up yet** |
| F | Spark/PySpark + Parquet + Iceberg + Trino + dbt | Planned |
| G | Kafka + CDC/Debezium + streaming | Planned |
| H | K3s/Kubernetes, Helm, GitOps/Argo CD, Ansible roles | Planned |
| I | Monitoring, recovery, infrastructure hardening | Incomplete |
| J | Optional Oracle / AWS RDS / Snowflake integrations | Planned; cloud costs to review |
| K | Local LLM agent API exposed through Tailscale Funnel | Design approved; phases 0–1 done; see [10](10-local-llm-agent-deployment.md) |

**Target architecture:** sources (APIs, files, databases, CDC) → Kafka or batch ingestion → S3-compatible raw/bronze → Spark silver → Iceberg/Trino/dbt gold → PostGIS/data marts/Snowflake/RDS → GIS/API/dashboards. Airflow orchestrates batch workflows across layers; it is not a streaming broker.

## Resource constraints

First node: about 11.9 GiB of usable RAM, a 100 GB root volume and ~374 GB of free LVM space. Before Airflow: ~10 GiB available, ~83 GB free on `/`. Kafka, Spark, Airflow and Kubernetes cannot all run at once without limits: each new service gets memory and CPU limits until more nodes are added.

## Risk register

1. **Rotate the Airflow admin password** (shown in clear text during setup).
2. UFW not enabled, IPv6 exposure not tested. Rules and rollback are ready ([09](09-maintenance-audit-upgrade.md)); to be done with physical access, testing both Tailscale and LAN.
3. Service accounts for S3 and PostgreSQL instead of the admin accounts.
4. Backups of PostgreSQL and S3, with a tested restore. Volumes are not backups.
5. ~~Check pending OS updates and schedule reboot with SSH/Tailscale recovery plan.~~ Done 2026-12-21, see [09](09-maintenance-audit-upgrade.md).
6. Web UIs on loopback only, reached through SSH tunnels. Any public exposure gets its own design (see [10](10-local-llm-agent-deployment.md)).
7. Versioned configuration with tests; secrets only in `.env` files on the server.
8. Fix DAG discovery, then run the ETL as an Airflow DAG.
9. Move Airflow metadata from SQLite to PostgreSQL when it grows.
