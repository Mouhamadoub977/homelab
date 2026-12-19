# Homelab — DataOps workflow

This diagram shows what the lab does with data. It does not describe the network or include deployment settings.

## Validated: loading geospatial data

```mermaid
flowchart LR
  A["GeoJSON sample"] --> B["S3-compatible storage"]
  B --> C["Python ETL"]
  C --> D["PostGIS"]
```

The Python ETL ran twice on the same three-city sample. Both runs left three rows in PostGIS, with no duplicates.

## Validated separately: the Airflow demo

```mermaid
flowchart LR
  A["Extract"] --> B["Transform"]
  B --> C["Load"]
```

On 2026-11-20, all three tasks in the manual `geodata_pipeline_demo` run reached `success`. This was a demonstration of orchestration, not a run of the S3-to-PostGIS pipeline.

## Next step

Run the S3-to-PostGIS ETL under Airflow, then check repeat runs and how task failures are reported. Spark, Kafka and Kubernetes are planned; they are not part of the validated flows above.

[Homelab overview](../README.md) · [Roadmap](../docs/08-roadmap.md)
