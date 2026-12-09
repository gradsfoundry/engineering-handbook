# Part 4: Alerts, and an outage

[Week 6](README.md) › Part 4 of 4

Create an alert for failing orders, then use it, the dashboard and the logs to handle an outage.

---

## 14. Alerts

**Official docs:** [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)

**What it is:** *"Grafana Alerting allows you to learn about problems in your systems moments after they occur."* ([Grafana](https://grafana.com/docs/grafana/latest/alerting/))

**In plain words:** nobody watches a dashboard all day. An **alert** is a rule that watches a number for you, and warns the team when it crosses a limit. At work, alerts send a message to chat, email or an on-call phone.

A good alert is about something customers notice, such as orders failing, not about every small blip. Too many alerts, and people stop reading them.

### Create the alert

In Grafana: **Alerting → Alert rules → New alert rule**.

1. **Name:** `Orders are failing`.
2. **Query:** choose **Prometheus**, switch to **Code**, and enter:
   <!-- test: alert-rule "Orders are failing" "Shop" "shop" "10s" "30s" -->
   ```text
   sum(rate(http_requests_total{handler="/orders",status="5xx"}[1m])) or vector(0)
   ```
3. **Expressions / Alert condition:** fire when the query **is above 0**.
4. **Folder:** create one called `Shop`. **Evaluation group:** create one called `shop`, evaluated **every 10s**.
5. **Pending period:** `30s`: the condition must hold for 30 seconds before the alert fires. This avoids alerts for a single failed request.
6. **Contact point:** keep the default.
7. **Save rule and exit.**

<!-- test: alert-state "Orders are failing" "Normal" 60 -->
The rule appears in the list with the state **Normal**.

---

## 15. The outage

> **From Arun**
>
> I'm updating payments' server tonight. It'll only take a minute.

With the traffic script still running, stop payments, as Arun's maintenance does:
```
docker compose stop payments
```

### Detect it

Watch the **Shop** dashboard: within a minute, **Server errors per second** rises above 0. In the traffic terminal, orders now answer `502`.
<!-- test: bg-log "502" 60 -->
<!-- test: alert-state "Orders are failing" "Firing" 180 -->
Then open **Alerting → Alert rules**: after the pending period, **Orders are failing** changes from **Pending** to **Firing**.

Nobody had to report it. The alert found it.

### Find the cause

The metrics say **what** is failing: `POST /orders`, with server errors. The logs say **why**. In the dashboard's **Warnings and errors** panel, or in **Explore** with Loki:
<!-- test: query loki "payments unreachable" -->
```text
{service="orders"} | json | level="ERROR"
```
**You'll see** entries with `"message": "payments unreachable"`, and the payments address in `url`. Confirm it:
```
docker compose ps
```
<!-- test: expect-not "-payments-" -->
payments is not running.

### Fix it

```
docker compose start payments
```
<!-- test: alert-state "Orders are failing" "Normal" 240 -->
Within a minute, the errors drop back to 0, and the alert returns to **Normal**. Stop the traffic script with **Ctrl+C**.
<!-- test: stop -->

### Write it down

Start a branch for the note:
```
git checkout main
git pull
git checkout -b write-up-payments-outage
```
Create `docs/incidents/payments-outage.md`:
<!-- test: write docs/incidents/payments-outage.md -->
```text
# Incident: orders failed while payments was down

Detected: the "Orders are failing" alert fired; server errors on POST /orders rose above 0.
Cause: the payments service was stopped for maintenance; orders could not reach it and answered 502.
How we found it: orders' ERROR logs in Loki said "payments unreachable"; docker compose ps showed payments stopped.
Fix: started payments again; errors returned to 0 and the alert resolved.
Prevention: announce maintenance in advance, and keep orders' customers informed with a clear error when payments is unavailable.
```
<!-- test: ship "Write up the payments outage" -->
Ship it: *"Write up the payments outage"*.

---

## Week 6 complete

Your shop is now observable. Structured logs say what happened, metrics show how the system is doing, Grafana shows both in one place, and an alert warns you when orders fail. You used all of them to detect, investigate and resolve an outage.

### Interview questions

**What is the difference between logs and metrics?**
Logs are records of individual events, used to find out why something happened. Metrics are numbers measured over time, used to notice that something is wrong.

**What are log levels?**
Severity labels on each log line: DEBUG for developer detail, INFO for normal events, WARNING for unusual but non-failing events, ERROR for failures. Production usually shows INFO and above.

**How would you know your service is failing?**
An alert on the error rate fires, for example when requests to `/orders` return server errors for more than 30 seconds. Then I check the dashboard and the logs to find the cause.

**What makes a good alert?**
It is about something customers notice, it fires only when action is needed, and it leads straight to the right dashboard and logs.

---

**Next week: [Week 7: Security](../week-7-security/README.md)**
