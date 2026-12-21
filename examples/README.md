# Examples

Simplified versions of the Compose files and scripts running on `homelab-01`. The server copies live in `~/homelab-services/` and may differ slightly (paths, comments). Check any change with `docker compose config --quiet` before applying it on the host.

| File | Content |
|---|---|
| `postgis.compose.yaml` | PostgreSQL 17 + PostGIS 3.7, loopback port, named volume |
| `silo.compose.yaml` | PGSTY Silo, S3 API and console on loopback |
| `airflow.compose.yaml` | Airflow 3.3.1 standalone for development, parallelism limited to 2 |
| `geodata_pipeline_demo.py` | Demo DAG; syntax checked, **not yet picked up by Airflow** |
| `s3_to_postgis.py` | The S3 → PostGIS ETL that ran twice on the host |

Passwords go in a `.env` file next to each Compose file, never in Git. The ETL still uses the admin accounts of Silo and PostgreSQL; dedicated accounts with limited rights are needed before Airflow runs it.
