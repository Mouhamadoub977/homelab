# 05 · Docker Engine, Compose and PostGIS

Docker Engine 29.10 and the Compose plugin 5.8 come from Docker's signed APT repository for Ubuntu (`resolute`). The old `docker-compose` binary is not installed: the command is `docker compose`.

## First checks

```bash
sudo systemctl is-active docker
sudo docker run --rm hello-world
sudo docker ps
```

`active`, and `hello-world` runs. Without `sudo`, `docker ps` gets *permission denied* on the socket, and that is on purpose: adding my user to the `docker` group would give it root-equivalent rights (any container can mount `/`).

## PostGIS service

Directory on the server: `~/homelab-services/postgis`.

- Image: `postgis/postgis:17-3.7`
- Container: `postgis-postgis-1`
- Port: `127.0.0.1:5433:5432` (host loopback → container 5432)
- Database/user: `geodata`
- Named volume: `postgis_postgis_data`
- Password in a local `.env`, not in Git
- Result: `PostGIS_Version()` reported `3.7 USE_GEOS=1 USE_PROJ=1 USE_STATS=1`

**Incident: restart loop.** The first `.env` was empty (zero bytes), so `POSTGRES_PASSWORD` was missing and PostgreSQL refused to initialise. Fix: write the password again, check with `docker compose config --quiet`, then `docker compose up -d --force-recreate`, keeping the volume (no `-v`).

First table: `public.villes` (Paris, Lille, Dakar), points built with `ST_SetSRID(ST_MakePoint(lon, lat), 4326)` and read back with `ST_AsText(geom)`. The three rows survive `docker compose restart postgis`.

From the project directory:
```bash
sudo docker compose config --quiet
sudo docker compose ps
sudo docker compose logs --tail=50 postgis
sudo docker compose exec -T postgis psql -U geodata -d geodata -c "SELECT PostGIS_Version();"
sudo docker compose exec -T postgis psql -U geodata -d geodata -c "SELECT nom, ST_AsText(geom) FROM public.villes;"
```

`-T` disables the pseudo-terminal of `docker compose exec`, which is what scripts and pipes need. If the shell answers with `>`, a quote is still open; `Ctrl+C` cancels the line.

## Persistence and safety

A named volume survives restarts and re-creations. It is not a backup. `docker compose down -v` deletes the volumes, so the data: only on purpose.

Ports are published on `127.0.0.1`. Docker writes its own firewall rules for published ports, ahead of UFW: a port published on `0.0.0.0` would be reachable even with UFW enabled.

Compose file: [`examples/postgis.compose.yaml`](../examples/postgis.compose.yaml).
