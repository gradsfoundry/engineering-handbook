# Part 4: A customer found a bug

[Week 3](README.md) › Part 4 of 4

Reproduce a bug, prove it with a failing test, fix it.

---

## 12. The report

> **From Arun**
>
> Someone placed an order for **-3** bags of coffee. The order says the total is **-750**, and payments rejected it, so the customer got an error. Can you take a look?

### Reproduce it

Always see the bug yourself before changing anything. Create `services/orders/order-bad.json`:
<!-- test: write services/orders/order-bad.json -->
```json
{"product_id": 1, "quantity": -3, "card_number": "4111111111111111"}
```
Both services must be running. If you stopped them after Part 3, start them again, each in its own terminal, as in Part 3: `uv run --env-file .env uvicorn main:app --reload --port 8001` in `services/payments`, and the same with `--port 8000` in `services/orders`.
<!-- test: ensure "http://localhost:8001/health" "services/payments" "uv run --env-file .env uvicorn main:app --reload --port 8001" -->
<!-- test: ensure "http://localhost:8000/health" "services/orders" "uv run --env-file .env uvicorn main:app --reload --port 8000" -->

Then, in `services/orders`:
```
curl.exe -X POST http://localhost:8000/orders -H "Content-Type: application/json" -d "@order-bad.json"
```
<!-- test: expect "{\"detail\":\"payments service said 422\"}" -->
**You'll see:** `{"detail":"payments service said 422"}`. The orders service accepted a quantity of -3, worked out a negative total, saved it, and sent it to payments, which rejected it.

### Prove it with a test

Before fixing it, write a test that fails because of the bug. Then you know your fix works, and the bug can never come back unnoticed.
```
git checkout -b reject-bad-quantities
```
Add to `services/orders/test_main.py`:
<!-- test: append services/orders/test_main.py -->
```python
def test_quantity_must_be_positive():
    response = client.post("/orders", json={"product_id": 1, "quantity": -3, "card_number": "4111111111111111"})
    assert response.status_code == 422
```
<!-- test: run-fails "uv run pytest" -->
<!-- test: expect "1 failed" -->
`uv run pytest`: **1 failed**. The test sees the bug.

### Fix it

The rule belongs where the request is checked. In `main.py`, change the pydantic import to `from pydantic import BaseModel, Field`, and in `OrderRequest`:
<!-- test: edit services/orders/main.py "from pydantic import BaseModel\n" => "from pydantic import BaseModel, Field\n" -->
<!-- test: replace services/orders/main.py "    quantity: int" -->
```python
    quantity: int = Field(gt=0)
```
`Field(gt=0)`: the quantity must be **g**reater **t**han 0. Any other value is rejected with `422`, and a message saying why, before an order is saved or charged.

`uv run pytest`: **all passed**. Run the curl again: `422`, with *"Input should be greater than 0"*.
<!-- test: run "uv run pytest" -->
<!-- test: expect "passed" -->
<!-- test: run "curl.exe -X POST http://localhost:8000/orders -H \"Content-Type: application/json\" -d \"@order-bad.json\"" -->
<!-- test: expect "Input should be greater than 0" -->

### Write it down

Create `docs/incidents/negative-quantity.md`:
<!-- test: write docs/incidents/negative-quantity.md -->
```text
# Incident: orders with a negative quantity

What happened: an order for -3 items was saved with a total of -750, then failed at payments.
Cause: orders did not check that the quantity is positive.
How we found it: reproduced with curl; wrote a failing test.
Fix: quantity must be greater than 0 (Field(gt=0)); a test keeps it that way.
```
Ship it: *"Reject orders with a quantity of 0 or less"*. In the pull request description, explain the bug and the fix. That is what a good bug-fix pull request looks like.
<!-- test: ship "Reject orders with a quantity of 0 or less" -->

Finally, stop both services (**Ctrl+C** in each terminal). Next week, the shop runs in containers, on the same ports.
<!-- test: stop -->

---

## Week 3 complete

Customers can browse products and place orders. Each order is checked, charged through a second service and saved in a database, with tests that prove it.

### Interview questions

**What is the difference between GET and POST?**
GET reads data and changes nothing. POST sends new data, such as an order, to be created.

**What do 200, 201, 404, 422 and 500 mean?**
200: OK. 201: created. 404: not found. 422: the request was understood but its data is invalid. 500: an error inside the server. (And 502: a service it depends on failed.)

**Why read settings from environment variables?**
So the same code runs anywhere, on a laptop, in a container or on a server, with only the settings changing. Secrets stay out of the code.

**How do two services talk to each other?**
Over HTTP: orders sends a POST request to payments, with an API key in a header, and reads the JSON answer. Orders never waits more than a few seconds, and handles payments being down.

---

**Next week: [Week 4: Containers](../week-4-containers/README.md)**
