# Week 2: Your first service

> **From Sarah, team lead**
>
> This week you write your first service. It will become the **orders** service, which takes customers' orders. Every service we run starts the same way: a small skeleton with a **health check**, an address that answers "I'm up", plus tests. We build everything else on top of that.

## What you will have by the end

```text
> curl.exe http://localhost:8000/health
{"status":"ok","service":"orders"}

> uv run pytest
3 passed
```

## The plan

| Day | Part |
|---|---|
| 1 | [Part 1: Python, pip3 and uv](1-python-pip3-and-uv.md) |
| 2 | [Part 2: The health check](2-the-health-check.md) |
| 3 | [Part 3: Tests](3-tests.md) |
| 4–5 | [Part 4: The service won't start](4-the-service-wont-start.md) |

## How your work is checked

The grader starts your service on GitHub with `uv run uvicorn main:app --port 8000`, and checks that:
- `services/orders/pyproject.toml` and `uv.lock` exist
- `GET /health` answers `200` with `{"status": "ok", "service": "orders"}`
- `GET /version` answers `200` with a version
- the orders tests pass
- `docs/incidents/port-in-use.md` has your incident note

## Interview questions you can answer after this week

- What is the difference between pip and uv?
- What does a web server like Uvicorn do?
- What is a health check, and who uses it?
- Why do we write tests?

---

**Start: [Part 1: Python, pip3 and uv](1-python-pip3-and-uv.md)**
