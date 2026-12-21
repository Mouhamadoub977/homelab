# 07 · Airflow 3: standalone deployment and the DAG discovery problem

2026-11-18. The web UI works through an SSH tunnel and login succeeds. The demo DAG is **not picked up**: `airflow dags list` returns `No data found`. No task has run in Airflow yet.

## Deployment

- Ubuntu path: `~/homelab-services/airflow`
- Image: `apache/airflow:3.3.1`
- Docker Compose standalone, metadata managed by standalone mode (SQLite for this lab)
- Port: `127.0.0.1:8080:8080`
- `AIRFLOW__CORE__LOAD_EXAMPLES=false`
- `AIRFLOW__CORE__PARALLELISM=2`
- Bind mounts: `./data:/opt/airflow`, `./dags:/opt/airflow/dags`
- After a restart: about 894 MiB of RAM, 27 processes, 5 % CPU
- Auth manager: `SimpleAuthManager`

SSH tunnel from Mac:
```bash
ssh -N -L 8080:127.0.0.1:8080 homelab
```
`-N`: no remote command, only the tunnel; `-L 8080:127.0.0.1:8080`: the Mac's port 8080 is forwarded to port 8080 of the server's loopback. Then open `http://localhost:8080` on the Mac. The UI itself is never published.

## Demonstration DAG

`dags/geodata_pipeline_demo.py` uses the Airflow SDK (`@dag`, three `@task`: extract → transform → load on a list of cities). `python -m py_compile` passes on the host, yet:
```text
airflow dags list
No data found
```

Not solved yet. Next diagnostic, from `~/homelab-services/airflow`:
```bash
sudo docker compose exec -T airflow ls -l /opt/airflow/dags/
sudo docker compose exec -T airflow airflow config get-value core dags_folder
sudo docker compose exec -T airflow airflow dags list-import-errors
sudo docker compose logs --tail=80 airflow
```
In order: is the file visible inside the container, is it the folder Airflow scans, does Airflow report an import error. A syntax check on the host proves nothing about the imports inside the container. Candidates: the nested mounts (`./dags` inside `./data:/opt/airflow`), a different `dags_folder`, or an import error.

## Open items

- **Rotate the admin password.** The generated password was shown in clear text during setup and copied outside the server. It has not been changed yet. The file `simple_auth_manager_passwords.json.generated` stays out of Git.
- SimpleAuthManager and standalone mode are fine for a lab, not for production (no real identity management, SQLite metadata, a single process).
- Replace the two nested mounts with narrower ones (`dags`, `logs`, and the metadata elsewhere).
- Inside the Airflow container, `127.0.0.1` is the container, not the host. Reaching Silo and PostGIS needs a shared Docker network and dedicated credentials.
- The ETL has not run under Airflow yet.

DAG: [`examples/geodata_pipeline_demo.py`](../examples/geodata_pipeline_demo.py).
