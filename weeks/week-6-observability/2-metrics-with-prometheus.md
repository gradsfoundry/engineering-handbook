# Part 2: Metrics with Prometheus

[Week 6](README.md) › Part 2 of 4

Make orders count its requests, and collect the numbers with Prometheus.

---

## 5. Logs and metrics

| | Logs | Metrics |
|---|---|---|
| What | one record per event | numbers, measured over time |
| Answer | "what happened to order 12?" | "how many orders per second? how many errors?" |
| Used to | find the cause | notice that something is wrong |

You need both: metrics tell you **that** something is wrong; logs tell you **why**.

---

## 6. Prometheus

**Official docs:** [Prometheus overview](https://prometheus.io/docs/introduction/overview/)

**What it is:** *"Prometheus is an open-source systems monitoring and alerting toolkit originally built at SoundCloud."* ([prometheus.io](https://prometheus.io/docs/introduction/overview/))

**In plain words:** every few seconds, Prometheus asks each service for its numbers, at the path `/metrics`, and stores them over time. This is called **scraping**. Prometheus is the most widely used metrics tool for services like yours.

---

## 7. /metrics in orders

A package does the counting for FastAPI:
```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b add-metrics
cd services/orders
uv add prometheus-fastapi-instrumentator
cd ../..
```
In `main.py`, add the import:
<!-- test: insert services/orders/main.py after "from pricing import order_total" -->
```python
from prometheus_fastapi_instrumentator import Instrumentator
```
and this line directly after `app = FastAPI(...)`:
<!-- test: insert services/orders/main.py after "app = FastAPI(" -->
```python
Instrumentator().instrument(app).expose(app)
```
It counts every request, by path, method and result, measures how long each one takes, and serves the numbers at `/metrics`.

Rebuild, place two orders, and look at the numbers. (A rebuilt container starts counting from zero.)
```
docker compose build
docker compose up -d
curl.exe -X POST http://localhost:8000/orders -H "Content-Type: application/json" -d "@services/orders/order.json"
curl.exe -X POST http://localhost:8000/orders -H "Content-Type: application/json" -d "@services/orders/order.json"
curl.exe http://localhost:8000/metrics
```
**You'll see** a long list. Look for the lines starting with `http_requests_total`:
```text
http_requests_total{handler="/orders",method="POST",status="2xx"} 2.0
```
*"2 POST requests to `/orders` answered with a 2xx (success) status."* Place another order and run the curl again: the count is 3.
<!-- test: run "curl.exe -X POST http://localhost:8000/orders -H \"Content-Type: application/json\" -d \"@services/orders/order.json\"" -->
<!-- test: run "curl.exe http://localhost:8000/metrics" -->
<!-- test: expect "status=\"2xx\"} 3.0" -->

---

## 8. Prometheus in Compose

Create `monitoring/prometheus.yml`:
<!-- test: write monitoring/prometheus.yml -->
```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: orders
    static_configs:
      - targets: ["orders:8000"]
```
*Every 5 seconds, ask `orders:8000` for its metrics.* Prometheus runs in the same Compose network, so it reaches orders by name.

In `compose.yaml`, add Prometheus under `services:`, just above the `volumes:` line at the bottom:
<!-- test: insert compose.yaml before "volumes:\n  db-data:" -->
```yaml
  prometheus:
    image: prom/prometheus:v3.16.0
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
```
```
docker compose up -d
```
<!-- test: run "Start-Sleep -Seconds 10" -->
<!-- test: run "curl.exe -s http://localhost:9090/api/v1/targets" -->
<!-- test: expect "\"health\":\"up\"" -->
<!-- test: run "curl.exe -s \"http://localhost:9090/api/v1/query?query=http_requests_total\"" -->
<!-- test: expect "http_requests_total" -->
Open **http://localhost:9090**, then **Status → Target health**: `orders` is **UP**. Go to the **Query** page, type `http_requests_total`, and click **Execute**: the same numbers, now collected and stored by Prometheus.

Ship it: *"Expose metrics, and collect them with Prometheus"*.
<!-- test: ship "Expose metrics, and collect them with Prometheus" -->

---

**Next: [Part 3: Grafana and Loki](3-grafana-and-loki.md)**
