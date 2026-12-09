# Part 1: Logging

[Week 6](README.md) › Part 1 of 4

Replace `print` with a proper logger, and write logs that machines can search.

---

## 1. Logging

**Official docs:** [Logging HOWTO](https://docs.python.org/3/howto/logging.html), [The logging module](https://docs.python.org/3/library/logging.html)

**What it is:** *"Logging is a means of tracking events that happen when some software runs."* ([Python docs](https://docs.python.org/3/howto/logging.html)) The `logging` module *"defines functions and classes which implement a flexible event logging system for applications and libraries."* ([Python docs](https://docs.python.org/3/library/logging.html))

**In plain words:** a log is a record of something that happened: *"order 12 placed"*, *"could not reach payments"*. When something goes wrong, logs tell you what happened and when. You have used them in every incident so far.

Until now, orders has used `print`. A **logger** is better, for three reasons:

| | `print` | a logger |
|---|---|---|
| Severity | none | a **level** on every line: `DEBUG`, `INFO`, `WARNING`, `ERROR` |
| Format | whatever you type | the same format on every line, with the time and level |
| Control | always on | choose which levels to show, without changing the code |

Use the levels like this:
- `INFO`: normal events worth recording, such as an order placed.
- `WARNING`: something unusual that did not stop the work, such as a declined card.
- `ERROR`: something failed, such as payments being unreachable.
- `DEBUG`: detail for developers, usually switched off in production.

---

## 2. Structured logs

A sentence such as `order 12, 2 x coffee, 500 cents, paid` is easy for a person to read, and hard for a tool to search. To find every failed order, or every order over $10, a tool would have to understand English.

**Structured logs** write each line as JSON, with named fields:
<!-- test: show -->
```json
{"time": "2026-12-05 10:15:02", "level": "INFO", "logger": "orders", "message": "order placed", "order_id": 12, "total": 500, "status": "paid"}
```
Every log tool can filter and count these, by any field.

---

## 3. A logger for orders

```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b structured-logs
```
In `services/orders/main.py`, add `import logging` to the imports (`json` is already imported). Then add this after the settings:
<!-- test: edit services/orders/main.py "import os\n" => "import logging\nimport os\n" -->
<!-- test: insert services/orders/main.py after "PAYMENTS_API_KEY = os.environ.get(" -->
```python
class JsonFormatter(logging.Formatter):
    """Writes each log record as one line of JSON."""

    def format(self, record):
        entry = {"time": self.formatTime(record), "level": record.levelname,
                 "logger": record.name, "message": record.getMessage()}
        entry.update(getattr(record, "fields", {}))
        return json.dumps(entry)


handler = logging.StreamHandler()
handler.setFormatter(JsonFormatter())
logger = logging.getLogger("orders")
logger.addHandler(handler)
logger.setLevel(os.environ.get("LOG_LEVEL", "INFO"))
```
- `JsonFormatter` turns each log record into a line of JSON, with the time, level, logger name and message, plus any extra fields.
- `StreamHandler` writes the lines to the output, where Docker collects them.
- `getLogger("orders")` creates the service's logger.
- `LOG_LEVEL` comes from an environment variable, so you can show `DEBUG` lines while investigating, without changing the code.

Now replace each `print(...)` with a logger call. In `place_order`, after the order's status is set:
<!-- test: insert services/orders/main.py after "        order.status = \"paid\" if" -->
```python
        level = logging.INFO if order.status == "paid" else logging.WARNING
        logger.log(level, "order placed", extra={"fields": {
            "order_id": order.id, "product_id": request.product_id,
            "quantity": request.quantity, "total": total, "status": order.status}})
```
In `charge`, when payments cannot be reached:
<!-- test: replace services/orders/main.py "print(f\"orders: could not reach payments" -->
```python
        logger.error("payments unreachable", extra={"fields": {"url": PAYMENTS_URL, "error": str(e)}})
```
And when payments answers with an error:
<!-- test: replace services/orders/main.py "print(f\"orders: payments said" -->
```python
        logger.error("payments error", extra={"fields": {"status": r.status_code, "answer": r.text}})
```
`extra={"fields": {...}}` attaches the named fields to the record; `JsonFormatter` adds them to the JSON line.

---

## 4. Read the logs

```
docker compose build
docker compose up -d
```
Place two orders, one with the declined card `4000000000000002` (edit a copy of `order.json`). Then:
<!-- test: answer week-6/two-orders -->
```
docker compose logs orders --tail 5
```
<!-- test: expect "\"level\": \"INFO\"" -->
<!-- test: expect "\"level\": \"WARNING\"" -->
**You'll see** one JSON line per order: `"level": "INFO"` for the paid one, `"level": "WARNING"` for the declined one.

Three ways to read logs, used every day:
<!-- test: last-background "orders-1" -->
```
docker compose logs orders --tail 20
docker compose logs orders --since 10m
docker compose logs -f orders
```
- `--tail 20`: the last 20 lines.
- `--since 10m`: everything from the last 10 minutes.
- `-f`: follow new lines as they arrive. Press **Ctrl+C** to stop.

Run the tests (`uv run pytest` in `services/orders`), then ship it: *"Log with Python's logging module, as JSON"*.
<!-- test: run "cd services/orders" -->
<!-- test: run "uv run pytest" -->
<!-- test: expect "passed" -->
<!-- test: run "cd ../.." -->
<!-- test: ship "Log with Python's logging module, as JSON" -->

---

**Next: [Part 2: Metrics with Prometheus](2-metrics-with-prometheus.md)**
