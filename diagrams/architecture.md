# Architecture: deployed and target

State on 2026-12-21. Everything runs on **one node** for now, a GMKtec M8. The platform is designed to grow to several nodes; high availability comes with them.

## Deployed topology

```mermaid
flowchart TB
    MAC["MacBook Air\nAnsible controller + SSH client"]
    TS["Tailscale private network"]
    HOST["homelab-01\nUbuntu 26.04.1 LTS\nDocker Engine"]
    MAC -->|"SSH key"| TS --> HOST

    subgraph COMPOSE["Separate Docker Compose projects on Ubuntu"]
        PG["PostGIS 17 / 3.7\nlocalhost:5433\nvolume: postgis_postgis_data"]
        S3["Silo S3-compatible storage\nlocalhost:9000/9001\nvolume: silo_silo_data"]
        AF["Airflow 3.3.1 standalone\nlocalhost:8080\nUI works; DAG discovery pending"]
    end
    HOST --> COMPOSE
    ETL["Python 3.14 venv on Ubuntu\nBoto3 + Psycopg"] -->|"read GeoJSON"| S3
    ETL -->|"upsert raw.villes"| PG
    AF -. "not yet orchestrating ETL" .-> ETL
```

Each Compose project has its own default network. The ETL runs directly on Ubuntu and uses the loopback ports. Inside the Airflow container, `127.0.0.1` is the container itself, so Airflow cannot reach Silo or PostGIS that way: a shared Docker network and dedicated accounts come first.

## Data layers

- **Source:** a 623-byte GeoJSON with three points, written by hand.
- **Object store:** `geodata-raw/villes/villes.geojson` on Silo.
- **ETL:** Python, run by hand: extract, validate, upsert.
- **Serving:** PostgreSQL/PostGIS table `raw.villes` with Paris, Lille and Dakar.
- **Orchestration:** Airflow UI through an SSH tunnel; the DAG is not picked up yet.

## Infrastructure and access

- `enp2s0`, DHCP `192.168.1.12/24`, gateway `192.168.1.254`.
- SSH through Tailscale, `100.80.166.89`.
- SSH public-key auth only; direct root SSH and SSH password authentication disabled.
- UFW enabled: inbound denied by default, SSH only through `tailscale0` or from the LAN over IPv4.
- PostGIS, S3 and Airflow published on the host's `127.0.0.1`; web UIs reached through SSH tunnels.
- Named volumes survive restarts; no backup or high availability yet.

## Target architecture (not deployed)

```mermaid
flowchart LR
    SRC["API · GIS files · PostgreSQL/Oracle · CDC"] --> ING["Python · Kafka · Debezium"]
    ING --> LAKE["S3-compatible store · Parquet · Iceberg"]
    LAKE --> PROC["Spark/PySpark · Trino · dbt"]
    PROC --> SERVE["PostGIS · SQL marts · optional RDS/Snowflake"]
    SERVE --> CLIENTS["GIS · API · Dashboards"]
    ORCH["Airflow orchestration"] -.-> ING
    ORCH -.-> PROC
    PLATFORM["Docker · K3s/Kubernetes · Helm · Ansible · Terraform · Argo CD"] -.-> PROC
    OBS["Prometheus · Grafana · logs · alerting"] -.-> PLATFORM
```

Built in phases to fit ~11.9 GiB of RAM on one node. Kafka, Spark, Iceberg, dbt, Trino, Kubernetes, Oracle, RDS and Snowflake are **planned, not installed**.

## Documentation

- [Host installation](../docs/01-installation.md)
- [Networking](../docs/02-networking.md)
- [SSH](../docs/03-ssh.md)
- [Ansible](../docs/04-ansible.md)
- [Docker and PostGIS](../docs/05-docker-postgis.md)
- [S3 ETL](../docs/06-s3-etl.md)
- [Airflow](../docs/07-airflow.md)
- [Roadmap](../docs/08-roadmap.md)
- [Audit and upgrade, December 2026](../docs/09-maintenance-audit-upgrade.md)
- [Local LLM agent deployment](../docs/10-local-llm-agent-deployment.md)
