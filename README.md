# Grafana in Docker

Minimal Docker Compose setup for running [Grafana OSS](https://grafana.com/oss/grafana/).

## Requirements

- Docker Engine 24+ (or Docker Desktop)

## Quick start

```bash
docker compose up -d
```

Open http://localhost:3000 and log in with `admin` / `admin`
(Grafana will ask you to change the password on first login).

```bash
# stop
docker compose down

# stop and delete the Grafana database (dashboards, users, settings)
docker compose down -v
```

## Configuration

Copy `.env.example` to `.env` and adjust as needed:

| Variable | Default | Description |
| --- | --- | --- |
| `GRAFANA_VERSION` | `13.0.2` | Grafana image tag |
| `GRAFANA_PORT` | `3000` | Host port to expose the UI on |
| `GRAFANA_ADMIN_USER` | `admin` | Admin login |
| `GRAFANA_ADMIN_PASSWORD` | `admin` | Admin password (change it!) |

Grafana data is persisted in the named Docker volume `grafana-data`.

## Adding datasources and dashboards

Uncomment the provisioning volume in `docker-compose.yml` and put files into
`provisioning/`, for example `provisioning/datasources/prometheus.yml`:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
```

More: <https://grafana.com/docs/grafana/latest/administration/provisioning/>

## Notes

- The default `admin`/`admin` credentials are for local use only. Always set a
  strong `GRAFANA_ADMIN_PASSWORD` before exposing the instance to the network.
- To use the image with proprietary plugins, replace `grafana/grafana-oss` with
  `grafana/grafana`.
