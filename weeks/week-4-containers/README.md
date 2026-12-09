# Week 4: Containers

> **From Sarah, team lead**
>
> Your services work on your laptop. But "it works on my laptop" is not good enough: they have to run the same way on every teammate's laptop, in CI, and on our servers. This week you package them as **containers**, store the images in a **registry**, and start the whole shop, with a real PostgreSQL database, with **one command**.

## What you will have by the end

```text
> docker compose up -d --build
 ✔ Container shop-db-1        Healthy
 ✔ Container shop-payments-1  Started
 ✔ Container shop-orders-1    Started
```
- a `Dockerfile` for orders and for payments
- images built, run, tagged and pushed to a registry
- orders, payments and PostgreSQL started together with Docker Compose
- an incident across two services, found in the logs

## The plan

| Day | Part |
|---|---|
| 1 | [Part 1: Docker and your first image](1-docker-and-your-first-image.md) |
| 2 | [Part 2: Run, tag and push](2-run-tag-and-push.md) |
| 3–4 | [Part 3: Docker Compose and PostgreSQL](3-docker-compose-and-postgresql.md) |
| 5 | [Part 4: Nobody can pay](4-nobody-can-pay.md) |

## How your work is checked

The grader builds and starts **your** system on GitHub with `docker compose up`, then, from outside, checks that:
- `services/orders/Dockerfile`, `services/payments/Dockerfile` and `compose.yaml` exist
- `POST /orders` for 2 coffees answers `201`, with `total: 500` and `status: paid`
- the declined test card gives `status: payment declined`
- the order can be read back with `GET /orders/1`
- `docs/incidents/nobody-can-pay.md` has your incident note
- `README.md` says how to start the shop (`docker compose up`)

## Interview questions you can answer after this week

- What is the difference between an image and a container?
- What is a registry, and what is a tag?
- How do containers in Docker Compose find each other?
- Why use Docker at all?

---

**Start: [Part 1: Docker and your first image](1-docker-and-your-first-image.md)**
