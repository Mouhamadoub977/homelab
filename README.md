# Homelab: infrastructure and data platform

A self-hosted data and infrastructure platform, built on real hardware. Its first node is a GMKtec M8 mini-PC running Ubuntu Server 26.04.1 LTS; more nodes will join as the platform grows. The platform covers the full chain (ingestion, storage, processing, orchestration, serving) and is extended step by step towards a lakehouse, streaming and Kubernetes.

Each layer is documented as it is built: architecture choices, commands, incidents and their fixes.

Last update: 2026-12-21.

## What runs today

| Layer | Stack | Status |
|---|---|---|
| Host | GMKtec M8, Ubuntu Server 26.04.1, NVMe with LVM, kernel 7.0.0-48 | Running; audited, upgraded and rebooted on 2026-12-21 |
| Network and access | Netplan, SSH with keys only, Tailscale | Remote administration works from outside the home network |
| Firewall | UFW | Rules written, **not enabled yet** (needs physical access to the machine); IPv6 exposure test pending |
| Configuration management | Ansible Core 2.18.7 on the Mac, read-only audit playbook | `ok=7 changed=0 failed=0 skipped=1` |
| Containers | Docker Engine 29.10, Compose 5.8 | Running |
| Spatial database | PostgreSQL 17 / PostGIS 3.7 | Running, loopback only |
| Object storage | PGSTY Silo (S3-compatible) | Running, loopback only |
| Batch ETL | Python 3.14, Boto3, Psycopg 3 | S3 → PostGIS pipeline works, idempotent |
| Orchestration | Airflow 3.3.1 standalone | UI works; **the demo DAG is not picked up yet** |
| Local LLM agent | Qwen2.5 7B with Ollama, FastAPI, Tailscale Funnel | **Designed, not deployed**: [10](docs/10-local-llm-agent-deployment.md) |
| Next | Spark, Kafka, dbt, Trino, Iceberg, K3s, Helm, GitOps | Planned |

## First pipeline

```mermaid
flowchart LR
  A["GeoJSON: 3 cities"] --> B["Silo S3: geodata-raw"]
  B --> C["Python ETL: Boto3 + Psycopg"]
  C --> D["PostGIS: raw.villes"]
  E["Airflow"] -. "DAG not picked up yet" .-> C
```

- Bucket `geodata-raw`, object `villes/villes.geojson` (623 bytes): Paris, Lille and Dakar in EPSG:4326.
- The load uses `ON CONFLICT (nom, pays) DO UPDATE`, so running it twice still gives 3 rows.
- PostGIS (5433), the S3 API and console (9000/9001) and Airflow (8080) only listen on `127.0.0.1`. I reach the web UIs through an SSH tunnel.
- Docker named volumes keep data across restarts. They are not backups; backups are still to do.

## Documentation

| # | Topic |
|---|---|
| [Architecture](diagrams/architecture.md) | Deployed services and target platform |
| [01](docs/01-installation.md) | Installation and storage layout |
| [02](docs/02-networking.md) | Network, Netplan incident, Tailscale |
| [03](docs/03-ssh.md) | SSH hardening |
| [04](docs/04-ansible.md) | Ansible inventory, audit playbook, sudo-rs issue |
| [05](docs/05-docker-postgis.md) | Docker and PostGIS |
| [06](docs/06-s3-etl.md) | S3 storage and the first ETL |
| [07](docs/07-airflow.md) | Airflow and the DAG discovery problem |
| [08](docs/08-roadmap.md) | Roadmap and risk register |
| [09](docs/09-maintenance-audit-upgrade.md) | Security audit, OS upgrade and reboot (December 2026) |
| [10](docs/10-local-llm-agent-deployment.md) | Deploying a local LLM agent |
| [examples](examples/README.md) | Compose files and scripts |

## Open security items

- The Airflow admin password was shown in clear text during setup. **It has to be rotated** before Airflow is used further.
- UFW is not enabled yet; the host relies on SSH hardening, loopback-only services and the home router.
- On this Ubuntu release, Ansible privilege escalation with `sudo-rs` times out; the inventory points to `/usr/bin/sudo.ws` instead ([04](docs/04-ansible.md)).
- One node for now: no redundancy, no tested backup yet.

Secrets (`.env` files, keys, Airflow auth files, volumes, backups) stay on the server and are excluded by `.gitignore`.
