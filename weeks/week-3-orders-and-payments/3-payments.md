# Part 3: Payments

[Week 3](README.md) › Part 3 of 4

Bring in Arun's payments service, run both services side by side, and have orders charge each order.

---

## 9. Arun's payments service

> **From Arun**
>
> Payments is ready, in the handbook, in `weeks/week-3-orders-and-payments/code/payments`. There's no real bank behind it: every card is approved, except the test card `4000000000000002`, which is always declined. Only callers that send the right **API key** are allowed in. That key is a shared secret between our two services.

Go back to the top of your repo, and start a branch:
```
cd ../..
git checkout main
git pull
git checkout -b add-payments
mkdir services/payments
cp $HOME/gradsfoundry/engineering-handbook/weeks/week-3-orders-and-payments/code/payments/* services/payments/
```
`cp` copies files; `*` means every file in that folder.

Open `services/payments/main.py` and read it. It is short, and every part of it is something you have already written yourself. When you join a team, reading code you did not write is a large part of the job.

Run its tests:
```
cd services/payments
uv run pytest
```
<!-- test: expect "passed" -->
**You'll see:** `passed`.

### Run it

Payments needs its API key, from an environment variable. Secrets go in a file called `.env`, which `.gitignore` keeps out of Git. Create `services/payments/.env`:
<!-- test: write services/payments/.env -->
```text
PAYMENTS_API_KEY=dev-payments-key
```
Start payments on port 8001, with the settings from that file:
<!-- test: background "Uvicorn running on" -->
```
uv run --env-file .env uvicorn main:app --reload --port 8001
```
`--env-file .env` loads the settings in `.env` as environment variables for this command.

Leave it running. Payments is now on port 8001; orders will run on port 8000. Two services, side by side.

---

## 10. Orders calls payments

Orders needs a way to make HTTP requests to another service. That is **httpx**:
```
cd ../orders
uv add httpx
```
In `main.py`, add `import httpx` to the imports, and two settings next to the others:
<!-- test: edit services/orders/main.py "from fastapi import" => "import httpx\nfrom fastapi import" -->
<!-- test: insert services/orders/main.py after "DATABASE_URL = " -->
```python
PAYMENTS_URL = os.environ.get("PAYMENTS_URL", "http://localhost:8001")
PAYMENTS_API_KEY = os.environ.get("PAYMENTS_API_KEY", "")
```
Add this function, before `place_order`:
<!-- test: insert services/orders/main.py before "@app.post(\"/orders\"" -->
```python
def charge(order_id, amount, card_number):
    """Ask the payments service to charge the customer."""
    try:
        r = httpx.post(f"{PAYMENTS_URL}/payments", timeout=5,
                       headers={"X-API-Key": PAYMENTS_API_KEY},
                       json={"order_id": order_id, "amount": amount, "card_number": card_number})
    except httpx.HTTPError as e:
        print(f"orders: could not reach payments at {PAYMENTS_URL}: {e}")
        raise HTTPException(status_code=502, detail="payments service unreachable")
    if r.status_code != 200:
        print(f"orders: payments said {r.status_code}: {r.text}")
        raise HTTPException(status_code=502, detail=f"payments service said {r.status_code}")
    return r.json()
```
- `httpx.post(...)` sends a POST to payments, with the API key in a **header** called `X-API-Key`, and the payment details as JSON.
- `timeout=5`: never wait more than 5 seconds for another service.
- If payments cannot be reached, or does not answer `200`, orders answers `502 Bad Gateway`: "a service I depend on failed".

Now use it. Add `card_number: str` to `OrderRequest`, and in `place_order`, after `db.commit()` and before `return`:
<!-- test: edit services/orders/main.py "    quantity: int\n" => "    quantity: int\n    card_number: str\n" -->
<!-- test: insert services/orders/main.py before "        return as_dict(order)" -->
```python
        payment = charge(order.id, total, request.card_number)
        order.status = "paid" if payment["status"] == "approved" else "payment declined"
        db.commit()
```

Orders needs the same key as payments. Create `services/orders/.env`:
<!-- test: write services/orders/.env -->
```text
PAYMENTS_API_KEY=dev-payments-key
```
Start orders, in a new terminal:
<!-- test: background "Uvicorn running on" -->
```
uv run --env-file .env uvicorn main:app --reload --port 8000
```
Add a card to `order.json`:
<!-- test: write services/orders/order.json -->
```json
{"product_id": 1, "quantity": 2, "card_number": "4111111111111111"}
```
And place an order, from a fourth terminal, in `services/orders`:
```
curl.exe -X POST http://localhost:8000/orders -H "Content-Type: application/json" -d "@order.json"
```
<!-- test: expect "\"total\":500,\"status\":\"paid\"" -->
**You'll see:** `"total":500,"status":"paid"`. Look at the payments terminal: it logged the charge. One request to orders became a request from orders to payments.

Try the declined card, `4000000000000002`: the status is `payment declined`.
<!-- test: answer week-3/declined -->

---

## 11. Testing orders without payments

Your orders tests now fail, because they try to call payments. Unit tests should test **one** service; they should not depend on another one running. The usual fix is to replace `charge` with a stand-in during tests. In `test_main.py`, change `from main import app` to:
<!-- test: replace services/orders/test_main.py "from main import app" -->
```python
import main
from main import app


def fake_charge(order_id, amount, card_number):
    """Stands in for the payments service, so these tests only test orders."""
    return {"status": "declined" if card_number == "4000000000000002" else "approved"}


main.charge = fake_charge
```
Add `"card_number": "4111111111111111"` to the orders your tests place, and check for `"status": "paid"`. Add a test for the declined card.

<!-- test: answer week-3/payment-tests -->
When `uv run pytest` passes in both services, ship it: *"Charge each order through the payments service"*. Check `git status` before you commit: the two `.env` files must not be listed.
<!-- test: run "git status --untracked-files=all" -->
<!-- test: expect-not ".env" -->
<!-- test: ship "Charge each order through the payments service" -->

---

**Next: [Part 4: A customer found a bug](4-a-customer-found-a-bug.md)**
