# Part 4: The web shop, and a security incident

[Week 7](README.md) › Part 4 of 5

Add the web shop, where customers sign in through Keycloak. Then find and fix a security hole.

---

## 9. The web shop

**Official docs:** [nginx](https://nginx.org/en/)

**What it is:** *"nginx ("engine x") is an HTTP web server, reverse proxy, content cache, load balancer, TCP/UDP proxy server"* ([nginx.org](https://nginx.org/en/))

**In plain words:** the team's web shop is three static files: a page, a script and a settings file. nginx serves them to the browser. The script, running in the browser, sends customers to Keycloak to sign in, receives their token, and calls orders with it.

```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b add-web-shop
mkdir services/web
cp $HOME/gradsfoundry/engineering-handbook/weeks/week-7-security/code/web/* services/web/
```
Read `services/web/Dockerfile`: it starts from the official nginx image and copies the three files in. Read `config.js`: the addresses of Keycloak and orders, as the **browser** sees them, on your laptop.

Add the web shop to `compose.yaml`, just above the `volumes:` line at the bottom:
<!-- test: insert compose.yaml before "volumes:\n  db-data:" -->
```yaml
  web:
    build: services/web
    ports:
      - "3000:80"
```
nginx listens on port 80 in its container; you open it on port 3000. (Keycloak already allows `http://localhost:3000`: it is in `shop-app`'s redirect URIs.)

### Allow the browser to call orders

Browsers block a page from one address (`localhost:3000`) from calling another (`localhost:8000`), unless the second one allows it. This protection is called **CORS** (cross-origin resource sharing). Orders must say that the web shop is allowed. In `main.py`:
<!-- test: insert services/orders/main.py after "from fastapi import Depends, FastAPI, Header, HTTPException" -->
```python
from fastapi.middleware.cors import CORSMiddleware
```
and after `app = FastAPI(...)`:
<!-- test: insert services/orders/main.py after "app = FastAPI(" -->
```python
WEB_ORIGIN = os.environ.get("WEB_ORIGIN", "http://localhost:3000")
app.add_middleware(CORSMiddleware, allow_origins=[WEB_ORIGIN], allow_methods=["*"], allow_headers=["*"])
```
Only the web shop's address is allowed, nothing else.

```
docker compose build
docker compose up -d
```

### Use it

<!-- test: wait-url "http://localhost:3000" 60 -->
<!-- test: run "curl.exe -s http://localhost:3000/config.js" -->
<!-- test: expect "shop-app" -->
<!-- test: run "curl.exe -s -i -X OPTIONS http://localhost:8000/orders -H \"Origin: http://localhost:3000\" -H \"Access-control-request-method: GET\"" -->
<!-- test: expect "access-control-allow-origin: http://localhost:3000" -->
Open **http://localhost:3000**.
1. Click **Sign in**. You are sent to Keycloak's sign-in page. Sign in as `alice` / `alice-password`.
2. Back in the shop, you see the products, and Alice's orders. Place an order.
3. Sign out. Sign in as `bob` / `bob-password`. Bob sees none of Alice's orders.

The shop never saw a password: Keycloak handled the sign-in, and the shop only received a token.

<!-- test: ship "Add the web shop" -->
Ship it: *"Add the web shop"*.

---

## 10. The incident: found before launch

> **From Arun**
>
> I was testing the web shop before we launch. Signed in as Bob, I opened one of my orders and changed the number at the end of its address. I saw **Alice's** order: her name, what she bought and the total. Good thing we found it before any customer did.

Security bugs are cheapest to fix before launch. That is why teams test as an attacker would: change the IDs, leave out the token, ask for what is not yours.

### Reproduce it

As Alice, place an order, and note its `id` (say, `1`). Then, as Bob:
<!-- test: answer week-7/alice-orders -->
```
python tools/sign-in.py bob
curl.exe http://localhost:8000/orders/1 -H "@token-bob.txt"
```
<!-- test: expect "\"customer\":\"alice\"" -->
**You'll see** Alice's order. `GET /orders` filters by customer, but `GET /orders/{id}` only checks that **someone** is signed in, not that the order is **theirs**.

This is called **broken access control**: authentication works, authorisation is missing. It is the most common serious security problem in web applications, first in the [OWASP Top 10](https://owasp.org/Top10/).

### Prove it with a test

```
git checkout main
git pull
git checkout -b fix-order-access
```
In `test_main.py`, add a test where one user places an order and another user asks for it. Switch users by changing the override:
<!-- test: append services/orders/test_main.py -->
```python
def test_customers_cannot_see_each_others_orders():
    main.app.dependency_overrides[main.current_user] = lambda: main.User(username="alice")
    order = client.post("/orders", json={"product_id": 1, "quantity": 1, "card_number": "4111111111111111"}).json()

    main.app.dependency_overrides[main.current_user] = lambda: main.User(username="bob")
    response = client.get(f"/orders/{order['id']}")
    assert response.status_code == 404

    main.app.dependency_overrides[main.current_user] = lambda: main.User(username="alice")
```
Run the tests:
<!-- test: fails -->
```
cd services/orders
uv run pytest
```
<!-- test: expect "assert 200 == 404" -->
It fails, with `assert 200 == 404`.

### Fix it

In `get_order`, treat an order that belongs to someone else exactly like one that does not exist:
<!-- test: replace-lines services/orders/main.py "        if order is None:" -->
```python
        if order is None or order.customer != user.username:
            raise HTTPException(status_code=404, detail=f"no order with id {order_id}")
```
Why `404`, not `403 Forbidden`? A `403` would confirm that order 1 exists. `404` reveals nothing.

<!-- test: run "uv run pytest" -->
<!-- test: expect "passed" -->
`uv run pytest`: all passed. Go back to the top of your repo, rebuild orders, and repeat Bob's curl. Sign in again first: his token from before has probably expired.
```
cd ../..
docker compose build orders
docker compose up -d orders
python tools/sign-in.py bob
curl.exe http://localhost:8000/orders/1 -H "@token-bob.txt"
```
<!-- test: expect "no order with id 1" -->
**You'll see:** `{"detail":"no order with id 1"}`, the same answer as for an order that does not exist.

### Write it down

Create `docs/incidents/order-access.md`:
<!-- test: write docs/incidents/order-access.md -->
```text
# Incident: one customer could read another customer's order (found before launch)

What happened: by changing the order number in GET /orders/{id}, a signed-in customer could read another customer's order.
Cause: GET /orders/{id} checked that the caller was signed in (authentication), but not that the order was theirs (authorisation).
How we found it: in testing before launch, by changing the order number while signed in as another user; reproduced with two test users' tokens, and a failing test.
Fix: GET /orders/{id} answers 404 unless the order belongs to the caller. A test keeps it that way.
Prevention: every API that returns one record must check who owns it.
```
<!-- test: ship "Customers can only read their own orders" -->
Ship it: *"Customers can only read their own orders"*.

---

**Next: [Part 5: Credentials for services](5-credentials-for-services.md)**
