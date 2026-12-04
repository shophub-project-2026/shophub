# shophub

Control plane of the ShopHub platform, written in Go. Users register, sign in and manage their shops through a web UI or an HTTP API. Each shop is stored as a `Shop` custom resource in Kubernetes, which [shop-operator](https://github.com/shophub-project-2026/shop-operator) turns into a running [shop](https://github.com/shophub-project-2026/shop) service.

Team project (two students).

## Features

- Registration and login with JWT authentication
- Server-rendered web UI for creating, viewing, editing and deleting shops
- HTTP API: `POST /auth/register`, `POST /auth/login`, `GET`/`POST /shops`, `PUT`/`DELETE /shops/{name}`
- PostgreSQL for users and the shop registry
- Prometheus metrics at `/metrics`

## Run locally

Requires Go 1.25, Docker and access to a Kubernetes cluster with the `Shop` CRD installed.

```bash
docker compose -f docker-compose.dev.yml up -d
go run .
```

Configuration uses `SHOPHUB_*` environment variables; see [internal/config](internal/config) for the list. The default secrets are for local development only.

## Related repositories

- [shop-operator](https://github.com/shophub-project-2026/shop-operator): Kubernetes operator
- [helm-charts](https://github.com/shophub-project-2026/helm-charts): Helm charts
- [kube-state](https://github.com/shophub-project-2026/kube-state): cluster state
