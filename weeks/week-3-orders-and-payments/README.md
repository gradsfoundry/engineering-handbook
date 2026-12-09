# Week 3: Orders and payments

> **From Sarah, team lead**
>
> Now the shop becomes a shop. Customers need to see our products and place orders, and every order must be **charged** and **saved**. Arun has built the **payments** service; your orders service will call it. Orders go into a database, so they are not lost when the service restarts.

## What you will have by the end

```text
> curl.exe -X POST http://localhost:8000/orders -H "Content-Type: application/json" -d "@order.json"
{"id":1,"product_id":1,"quantity":2,"total":500,"status":"paid"}
```
- `GET /products` and `GET /products/{id}`: the shop's products
- `POST /orders`: place an order; it is charged through payments and saved
- `GET /orders/{id}`: look an order up
- two services running side by side, talking over HTTP
- tests for all of it, and an incident you fixed

## The plan

| Day | Part |
|---|---|
| 1 | [Part 1: Products](1-products.md) |
| 2 | [Part 2: Orders in a database](2-orders-in-a-database.md) |
| 3–4 | [Part 3: Payments](3-payments.md) |
| 5 | [Part 4: A customer found a bug](4-a-customer-found-a-bug.md) |

## How your work is checked

The grader starts your orders service and checks that:
- `GET /products` lists the products, and `GET /products/1` answers with product 1
- `GET /products/99` answers `404`, saying there is no product 99
- an order for `quantity: -3` is rejected with `422`
- `services/payments` is in your repo, and the tests pass for both orders and payments
- `docs/incidents/negative-quantity.md` has your incident note
- (Next week, once everything runs in containers, the grader also places real orders against your services.)

## Interview questions you can answer after this week

- What is the difference between GET and POST?
- What do the status codes 200, 201, 404, 422 and 500 mean?
- Why read settings from environment variables?
- How do two services talk to each other?

---

**Start: [Part 1: Products](1-products.md)**
