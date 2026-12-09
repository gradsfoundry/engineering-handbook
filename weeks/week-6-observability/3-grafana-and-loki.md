# Part 3: Grafana and Loki

[Week 6](README.md) › Part 3 of 4

Collect every container's logs, and see metrics and logs together in Grafana.

---

## 9. The tools

**Official docs:** [Grafana](https://grafana.com/docs/grafana/latest/introduction/), [Loki](https://grafana.com/docs/loki/latest/), [Alloy](https://grafana.com/docs/alloy/latest/)

**What it is:**
- *"Grafana open source software enables you to query, visualize, alert on, and explore your metrics, logs, and traces wherever they are stored."* ([Grafana](https://grafana.com/docs/grafana/latest/introduction/))
- *"Grafana Loki is a set of open source components that can be composed into a fully featured logging stack."* ([Loki](https://grafana.com/docs/loki/latest/))
- *"Grafana Alloy is a vendor-neutral distribution of the OTel Collector"* ([Alloy](https://grafana.com/docs/alloy/latest/))

**In plain words:**
- **Loki** stores logs, and lets you search them. It does for logs what Prometheus does for metrics.
- **Alloy** is a collector: it reads every container's logs from Docker and sends them to Loki.
- **Grafana** is the screen: dashboards, searches and alerts, over Prometheus and Loki together.

<!-- test: show -->
```text
orders, payments, db ──logs──> Alloy ──> Loki ──┐
orders /metrics ────────────> Prometheus ───────┴──> Grafana
```

---

## 10. Add them to Compose

```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b add-grafana-and-loki
```
Create `monitoring/config.alloy`:
<!-- test: write monitoring/config.alloy -->
```text
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

discovery.relabel "containers" {
  targets = []
  rule {
    source_labels = ["__meta_docker_container_label_com_docker_compose_service"]
    target_label  = "service"
  }
}

loki.source.docker "containers" {
  host          = "unix:///var/run/docker.sock"
  targets       = discovery.docker.containers.targets
  relabel_rules = discovery.relabel.containers.rules
  forward_to    = [loki.write.local.receiver]
}

loki.write "local" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
```
Read it top to bottom:
- `discovery.docker` finds the running containers, through Docker's socket.
- `discovery.relabel` labels each container's logs with its Compose service name, such as `service="orders"`.
- `loki.source.docker` reads the containers' logs.
- `loki.write` sends them to Loki.

Create `monitoring/grafana-datasources.yml`, so Grafana knows where Prometheus and Loki are:
<!-- test: write monitoring/grafana-datasources.yml -->
```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    uid: prometheus
    url: http://prometheus:9090
    isDefault: true
  - name: Loki
    type: loki
    uid: loki
    url: http://loki:3100
```
In `compose.yaml`, add three services after `prometheus`:
<!-- test: insert compose.yaml before "volumes:\n  db-data:" -->
```yaml
  loki:
    image: grafana/loki:3.7.11

  alloy:
    image: grafana/alloy:v1.22.0
    command: run /etc/alloy/config.alloy
    volumes:
      - ./monitoring/config.alloy:/etc/alloy/config.alloy
      - /var/run/docker.sock:/var/run/docker.sock

  grafana:
    image: grafana/grafana:13.3.2
    ports:
      - "3001:3000"
    environment:
      GF_AUTH_ANONYMOUS_ENABLED: "true"
      GF_AUTH_ANONYMOUS_ORG_ROLE: Admin
    volumes:
      - ./monitoring/grafana-datasources.yml:/etc/grafana/provisioning/datasources/datasources.yml
```
- `/var/run/docker.sock` gives Alloy read access to Docker, so it can find containers and read their logs.
- Grafana listens on port 3000 inside its container; you open it on port **3001** on your laptop.
- `GF_AUTH_ANONYMOUS_...` skips Grafana's sign-in page. That is acceptable on your laptop only, never on a shared server.

```
docker compose up -d
docker compose ps
```
<!-- test: expect "-loki-" -->
<!-- test: expect "-alloy-" -->
<!-- test: expect "-grafana-" -->
**You'll see** seven services running.

---

## 11. Traffic

A dashboard needs something to show. Start pretend customers in a second terminal:
<!-- test: background "Placing orders on" -->
```
uv run --with httpx python $HOME/gradsfoundry/engineering-handbook/weeks/week-6-observability/code/traffic.py
```
It places an order every half second. Now and then it orders a product that does not exist, which answers `404`, and now and then a card is declined. Leave it running.

---

## 12. Logs in Grafana

Open **http://localhost:3001**, then **Explore** (the compass in the left menu). Choose **Loki** at the top, switch the query editor to **Code**, and enter:
<!-- test: query loki "order placed" -->
```text
{service="orders"}
```
Click **Run query**: orders' logs, arriving live. Now search them by field:
<!-- test: query loki "WARNING" -->
```text
{service="orders"} | json | level="WARNING"
```
`| json` reads each line's JSON fields, so you can filter on any of them: here, only warnings.

---

## 13. A dashboard

**Dashboards → New → New dashboard → Add visualization**, then choose **Prometheus**. Switch to **Code**, and enter:
<!-- test: panel "Requests per second" prometheus "/orders" -->
```text
sum by (handler, status) (rate(http_requests_total[1m]))
```
Click **Run queries**. In plain words: *for each path and result, the number of requests per second, averaged over the last minute*. The query language is **PromQL**. Set the title to **Requests per second**, and go back to the dashboard.

Add a second visualization, again with **Prometheus**:
<!-- test: panel "Server errors per second" prometheus "result" -->
```text
sum(rate(http_requests_total{status="5xx"}[1m])) or vector(0)
```
Title it **Server errors per second**. It should stay at 0. (`or vector(0)` shows 0 instead of an empty panel when there are no errors.)

Add a third, with **Loki**, and choose the **Logs** visualization:
<!-- test: panel "Warnings and errors" loki "WARNING" -->
```text
{service="orders"} | json | level=~"WARNING|ERROR"
```
Title it **Warnings and errors**.

Save the dashboard as **Shop**. Then export it, so it can be kept in Git like everything else: **Export → Export as JSON → Download file**, and save it as `monitoring/shop-dashboard.json`.
<!-- test: dashboard "Shop" "monitoring/shop-dashboard.json" -->

<!-- test: ship "Add Grafana, Loki and Alloy, with the shop dashboard" -->
Ship it: *"Add Grafana, Loki and Alloy, with the shop dashboard"*. Keep the traffic running for the next part.

---

**Next: [Part 4: Alerts, and an outage](4-alerts-and-an-outage.md)**
