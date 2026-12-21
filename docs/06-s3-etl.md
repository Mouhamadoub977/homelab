# 06 · S3-compatible storage and the first ETL

2026-11-18. Object storage is **PGSTY Silo**, an S3-compatible fork of MinIO, chosen because the MinIO Community image is archived.

## Silo deployment

- Ubuntu project: `~/homelab-services/silo`
- Image: `docker.io/pgsty/silo:RELEASE.2026-11-09T00-00-00Z`
- Loopback-only S3 API and console ports: `9000` and `9001`
- Volume: `silo_silo_data`
- Health endpoint `http://127.0.0.1:9000/minio/health/live`: **HTTP 200**
- `mcli` client available in image (same release).

The bucket `geodata-raw` was created. A 623-byte GeoJSON with Paris, Lille, Dakar (Point EPSG:4326) was uploaded at `villes/villes.geojson` and read back:
```bash
cd ~/homelab-services/silo
sudo docker compose exec -T silo mcli ls local/geodata-raw/villes/
sudo docker compose exec -T silo mcli cat local/geodata-raw/villes/villes.geojson
```

The `local` alias was created inside this container with its own credentials; a new container would need it again. The admin credentials stay in the `.env`.

## Python ETL

Directory: `~/homelab-services/pipelines`, separate from the Compose projects.

Python 3.14.4 virtual environment (the `python3.14-venv` package was needed), with `boto3`, `psycopg[binary]` and `python-dotenv`.

`s3_to_postgis.py` ran twice by hand; both runs printed:
```text
EXTRACT : 3 entités lues
TRANSFORM : 3 points validés
LOAD : terminé, 3 villes dans PostGIS
```

`raw.villes` then holds three rows (`nom`, `pays`, `geom`). Thanks to `ON CONFLICT (nom, pays) DO UPDATE`, a second run updates instead of duplicating: the load is idempotent. (Unchanged rows are still rewritten; a `WHERE` on the update would avoid that.)

The script reads the `.env` files of both services and uses their admin accounts. Before Airflow runs it: dedicated accounts with minimal rights, and service names on a Docker network instead of `127.0.0.1` (which, inside a container, is the container itself).

Script: [`examples/s3_to_postgis.py`](../examples/s3_to_postgis.py).
