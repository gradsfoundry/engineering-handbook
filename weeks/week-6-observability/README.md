# Week 6: Observability

> **From Sarah, team lead**
>
> When something breaks in production, we need to know before customers tell us, and find the cause in minutes. That needs three things: **logs** that say what happened, **metrics** that show how the system is doing, and **alerts** that warn us when something is wrong. This week you add all three, with Grafana to see them in one place.

## What you will have by the end

- orders writing structured logs with Python's `logging` module
- orders exposing metrics at `/metrics`, collected by Prometheus
- every container's logs collected into Loki
- a Grafana dashboard showing requests, errors and logs
- an alert that fires when orders start failing, and an incident you found with it

## The plan

| Day | Part |
|---|---|
| 1 | [Part 1: Logging](1-logging.md) |
| 2 | [Part 2: Metrics with Prometheus](2-metrics-with-prometheus.md) |
| 3 | [Part 3: Grafana and Loki](3-grafana-and-loki.md) |
| 4–5 | [Part 4: Alerts, and an outage](4-alerts-and-an-outage.md) |

## How your work is checked

The grader starts your system, places orders, and checks that:
- `GET /metrics` answers, and counts the requests to `/orders`
- orders' logs are JSON lines with a `level`
- Prometheus is collecting orders' metrics
- Grafana is running, on port 3001
- `monitoring/config.alloy` and `monitoring/grafana-datasources.yml` exist
- `docs/incidents/payments-outage.md` has your incident note

## Interview questions you can answer after this week

- What is the difference between logs and metrics?
- What are log levels, and when do you use each?
- How would you know your service is failing?
- What makes a good alert?

---

**Start: [Part 1: Logging](1-logging.md)**
