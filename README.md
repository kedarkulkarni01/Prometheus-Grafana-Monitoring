# Prometheus & Grafana Monitoring Lab

A local observability environment for learning metrics scraping, Prometheus queries, alert rules and Grafana dashboards.

## Architecture

```text
Demo application (/metrics) -> Prometheus -> Grafana dashboards
                                     |
                                     +-> Alert rules
```

## Start

Requirements: Docker Engine and Docker Compose plugin.

```bash
docker compose up -d
docker compose ps
```

- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000
- Demo application: http://localhost:8080

Inside Grafana, add Prometheus as a data source with URL `http://prometheus:9090`. Try PromQL queries such as `up`.

Stop with `docker compose down`.

## Safety

This is a local learning lab. Change demo credentials before sharing, and do not expose monitoring ports publicly. Production requires TLS, strong authentication, network restrictions, persistent storage, backups, resource limits and alert routing.

## Portfolio evidence

Capture target health, a useful dashboard and a test alert after running the lab. Only describe results you have personally verified.
