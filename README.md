# llmops-platform

A learning project for running small language models locally with Ollama and comparing their response times with MLflow. It is in progress and is **not production-ready**.

## What it does

`tests/ab-test.py` sends the same three prompts to `tinyllama` and `llama3.2:1b`, one after the other. For each call it logs the response time and response length to MLflow.

This is a side-by-side comparison, not a live A/B test: no user traffic is split, and answer quality is not scored.

## What is in the repo

| Path | Contents |
|---|---|
| `docker-compose.yml` | Ollama, MLflow, Prometheus and Grafana |
| `tests/ab-test.py` | The model comparison |
| `mlflow/mlflow-tracking.py` | Logs one call to each model |
| `gateway/` | Spring Cloud Gateway with routes to Ollama (not yet deployed, see below) |
| `k8s/` | Deployments and Services for Ollama, MLflow, Prometheus and Grafana |
| `observability/` | Prometheus scrape config and a Grafana dashboard |
| `.github/workflows/ci.yml` | Lints the Python, parses the Kubernetes YAML, checks files exist |

## Run the comparison

You need Docker with Compose and Python 3.

```bash
docker compose up -d
docker compose exec ollama ollama pull tinyllama
docker compose exec ollama ollama pull llama3.2:1b
pip install mlflow requests
python tests/ab-test.py
```

Then open MLflow at http://localhost:5000 and look at the `llmops-ab-testing` experiment.

The Grafana password in the Compose and Kubernetes files is a hardcoded demo value. Do not expose these services.

## Known limits

- The gateway is not part of Compose or `k8s/`, and its Dockerfile calls `./mvnw`, which is not in the repo, so the image does not build.
- `gateway/gateway-config.yml` is not loaded by the application.
- The Prometheus `gateway` and `ollama` targets do not provide metrics yet, so there is no model or request monitoring.
- The Grafana dashboard covers scrape status, CPU and memory only, and is not loaded automatically.
- MLflow's SQLite file is not stored in the mounted volume, so runs may be lost when the container is recreated.
- There is no model versioning.
- The Kubernetes manifests are only checked as YAML in CI, and do not mount the Prometheus config.

## Next steps

1. Add the Maven wrapper (or build with a Maven image) and add the gateway to Compose.
2. Add the Prometheus registry and expose `/actuator/prometheus` on the gateway.
3. Add dashboard panels for request count and latency.
4. Score answer quality, not only speed.
5. Have CI build the gateway and run a smoke test.
