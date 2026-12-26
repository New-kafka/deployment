# QMS Deployment

Docker Compose stack for the Queue Management System: one Zookeeper (public API) routing to three Brokers, each Broker with its own Postgres.

```
client --> zookeeper:8000 (edge network, published)
              |
         qms (internal network)
              |-- broker1:8080 --> postgres-broker1
              |-- broker2:8080 --> postgres-broker2
              |-- broker3:8080 --> postgres-broker3
              '-- postgres-zookeeper (coordinator metadata)
```

Only `zookeeper` publishes a host port (8000). Brokers and every Postgres instance are on the internal `qms` network and are not reachable from the host.

## Prerequisites
- Docker with Compose v2 (`docker compose version`)
- Read access to `ghcr.io/new-kafka/*` (log in with `docker login ghcr.io` if the packages are private)

## Quickstart
```bash
cd deployment
cp .env.example .env     # then edit POSTGRES_PASSWORD, and ideally set API keys
docker compose pull
docker compose up -d
docker compose ps        # wait until all services are (healthy)
curl http://localhost:8000/healthz
```

Stop with `docker compose down`. Postgres data survives in `zookeeper/data`, `broker/data1..3` (git-ignored). Remove those directories to start from empty.

## Configuration

Settings live in two places:

| Where | What |
|---|---|
| `zookeeper/config/config.yml` | Zookeeper runtime config (brokers list, replica, intervals, timeouts) |
| `broker/config-node-N/config.yml` | Per-broker runtime config (name, port, its Postgres host) |
| `.env` | Image tags, passwords and API keys. Read by compose and passed as env to containers |

Secrets are not stored in the YAML. The app reads them from environment variables (viper `AutomaticEnv`):

| Env var | Set on | Maps to |
|---|---|---|
| `POSTGRES_PASSWORD` | all app and Postgres containers | `postgres.password` |
| `API_KEY` | brokers | `api_key` (Broker) |
| `ZK_API_KEY` | zookeeper | `api_key` (Zookeeper public API) |
| `ZK_BROKER_API_KEY` | zookeeper | `broker_api_key` (key Zookeeper sends to brokers) |

Only the Go config loader must map `postgres.password` to `POSTGRES_PASSWORD` (viper key replacer `.` to `_`). If that mapping is missing, the apps fail to authenticate to Postgres at startup.

Full variable list: [`.env.example`](.env.example).

## Image tags and production pinning

Images are `ghcr.io/new-kafka/broker` and `ghcr.io/new-kafka/zookeeper`. The tag is chosen per image:

```
broker:     ${QMS_BROKER_TAG:-${QMS_IMAGE_TAG:-latest}}
zookeeper:  ${QMS_ZOOKEEPER_TAG:-${QMS_IMAGE_TAG:-latest}}
```

- Local/dev: leave unset, you get `latest`.
- **Production: pin the full commit sha** that CI pushed, for example `QMS_IMAGE_TAG=<sha>` in the server's `.env`. `latest` is not reproducible.
- The CI deploy jobs set `QMS_BROKER_TAG` (Broker repo) or `QMS_ZOOKEEPER_TAG` (Zookeeper repo) to the commit sha and deploy only their own service. The two repos have different commit shas, so one shared tag would fail to pull.

## Health checks

Both apps expose `GET /healthz`. Checks run `curl -fsS` every 15s with a 5s timeout and 5 retries. Postgres uses `pg_isready` every 5s. `zookeeper` waits for Postgres and all three brokers to be healthy before starting. Each broker waits for its own Postgres.

## CI/CD (GitHub Actions)

Pushes to `main` in the Broker and Zookeeper repos run tests, push a `ghcr.io` image tagged with the sha and `latest`, then deploy over SSH to the `production` environment.

Required GitHub configuration:

| Kind | Name | Scope | Purpose |
|---|---|---|---|
| Secret | `DEPLOY_SSH_KEY` | repo or env `production` | Private key for the deploy user |
| Secret | `DEPLOY_HOST` | repo or env `production` | Deploy server host |
| Secret | `DEPLOY_USER` | repo or env `production` | SSH user on the server |
| Variable | `DEPLOY_PATH` | repo or env `production` | Absolute path of this repo's `docker-compose.yml` on the server, e.g. `/opt/qms/deployment/docker-compose.yml` |

`GITHUB_TOKEN` is used for pushing to ghcr.io, so no extra token secret is needed. The server's `deployment/.env` must already exist and contain the passwords and API keys. CI never writes it.

## Known gaps
- No TLS and no resource limits in this compose file.
- The public API is open unless `ZK_API_KEY` and `BROKER_API_KEY` are set.
- The Zookeeper HA setup (Patroni) is not part of this stack. See the Zookeeper repo (`Zookeeper/docker-compose.yml`, `Zookeeper/README.md`).
