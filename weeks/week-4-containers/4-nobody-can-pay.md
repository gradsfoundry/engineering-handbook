# Part 4: Nobody can pay

[Week 4](README.md) › Part 4 of 4

An incident across two services: find the cause in the logs, fix it, and write it up.

---

## 9. The incident

> **From Arun**
>
> Nobody can place an order any more. Every order fails. All I did was change the key in payments' settings.

Make Arun's change, to see it for yourself. In `compose.yaml`, change payments' environment to:
<!-- test: replace-lines compose.yaml "  payments:" -->
```yaml
  payments:
    build: services/payments
    environment:
      PAYMENTS_API_KEY: a-new-key
```
Apply it:
```
docker compose up -d
```
Compose recreates only the service that changed. Place an order:
```
curl.exe -X POST http://localhost:8000/orders -H "Content-Type: application/json" -d "@services/orders/order.json"
```
<!-- test: expect "{\"detail\":\"payments service said 401\"}" -->
**You'll see:** `{"detail":"payments service said 401"}`.

### Find the cause

Do not guess. Read each service's logs:
```
docker compose logs orders --tail 10
docker compose logs payments --tail 10
```
- orders: `payments said 401: {"detail":"wrong or missing API key"}`
- payments: `rejected a request with a wrong or missing API key`
<!-- test: expect "wrong or missing API key" -->

The two services no longer share the same key: payments expects `a-new-key`, while orders still sends the key from `.env`.

### Fix it

Change payments back to `PAYMENTS_API_KEY: ${PAYMENTS_API_KEY}`, run `docker compose up -d`, and place an order: `paid` again.
<!-- test: edit compose.yaml "PAYMENTS_API_KEY: a-new-key" => "PAYMENTS_API_KEY: ${PAYMENTS_API_KEY}" -->
<!-- test: run "docker compose up -d" -->
<!-- test: run "curl.exe -X POST http://localhost:8000/orders -H \"Content-Type: application/json\" -d \"@services/orders/order.json\"" -->
<!-- test: expect "\"status\":\"paid\"" -->

### What this shows

A **shared secret** must change in every service at the same moment, or the system breaks. This is a real weakness of shared keys. Teams reduce it with secrets managers, which change a secret everywhere at once, and with service identities that replace shared keys altogether.

### Write it down

Start a branch for the note:
```
git checkout -b write-up-nobody-can-pay
```
Create `docs/incidents/nobody-can-pay.md`:
<!-- test: write docs/incidents/nobody-can-pay.md -->
```text
# Incident: nobody could pay

What happened: every order failed with "payments service said 401".
Cause: the payments API key was changed in payments only; orders still sent the old key.
How we found it: orders' logs showed the 401 from payments; payments' logs said "wrong or missing API key".
Fix: restored the shared key, so both services use the same value from .env.
Prevention: change a shared secret in every service at the same time.
```
<!-- test: ship "Write up the nobody-can-pay incident" -->
Ship it: *"Write up the nobody-can-pay incident"*.

---

## Week 4 complete

The whole shop runs in containers: two services and a database, started with one command, talking by name, with secrets kept out of Git. You have built, run, tagged and pushed images, and solved an incident across two services using their logs.

### Interview questions

**What is the difference between an image and a container?**
An image is the package: the system files, runtime, dependencies and code. A container is a running instance of an image.

**What is a registry, and what is a tag?**
A registry stores images so other machines can pull them, such as Docker Hub or GitHub Container Registry. A tag names a version of an image, such as `orders:0.1.0`.

**How do containers in Docker Compose find each other?**
By service name, on the network Compose creates. Orders calls `http://payments:8001`.

**Why use Docker?**
The image contains everything the service needs, so it runs the same way on every laptop, in CI and on servers.

---

**Next week: [Week 5: CI/CD](../week-5-ci-cd/README.md)**
