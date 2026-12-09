# Part 3: Orders checks who is asking

[Week 7](README.md) › Part 3 of 5

Make orders check the token on every request (authentication), and show each customer only their own orders (authorisation).

---

## 5. Authentication: check the token

```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b orders-checks-tokens
cd services/orders
uv add "pyjwt[crypto]"
cd ../..
```
**PyJWT** reads and checks JWTs. `[crypto]` adds what it needs to check signatures.

In `services/orders/main.py`, add `import jwt` to the imports, change the FastAPI import to `from fastapi import Depends, FastAPI, Header, HTTPException`, and add two settings:
<!-- test: edit services/orders/main.py "import httpx\n" => "import httpx\nimport jwt\n" -->
<!-- test: edit services/orders/main.py "from fastapi import FastAPI, HTTPException" => "from fastapi import Depends, FastAPI, Header, HTTPException" -->
<!-- test: insert services/orders/main.py after "PAYMENTS_API_KEY = os.environ.get(" -->
```python
AUTH_ISSUER = os.environ.get("AUTH_ISSUER", "http://localhost:8080/realms/shop")
AUTH_JWKS_URL = os.environ.get("AUTH_JWKS_URL", AUTH_ISSUER + "/protocol/openid-connect/certs")
```
- `AUTH_ISSUER`: the only issuer orders trusts. It must match the token's `iss` claim exactly.
- `AUTH_JWKS_URL`: where orders downloads Keycloak's public keys, to check signatures.

Add this before the APIs:
<!-- test: insert services/orders/main.py before "@app.get(\"/health\")" -->
```python
class User(BaseModel):
    username: str


keycloak_keys = jwt.PyJWKClient(AUTH_JWKS_URL)


def current_user(authorization: str = Header(default="")):
    """Read the token from the Authorization header, and check it."""
    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="sign in first: no token")
    token = authorization.removeprefix("Bearer ")
    try:
        key = keycloak_keys.get_signing_key_from_jwt(token)
        claims = jwt.decode(token, key.key, algorithms=["RS256"], issuer=AUTH_ISSUER,
                            options={"verify_aud": False})
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="token expired: sign in again")
    except jwt.PyJWTError as e:
        raise HTTPException(status_code=401, detail=f"invalid token: {e}")
    return User(username=claims["preferred_username"])
```
Step by step:
- No `Authorization: Bearer ...` header: answer `401 Unauthorized`.
- `get_signing_key_from_jwt` finds the Keycloak public key that signed this token.
- `jwt.decode` checks the signature, the expiry and the issuer. If any check fails, it raises an error, and orders answers `401`.
- If everything is valid, the result is the signed-in user.

Now require it. A function parameter with `Depends(current_user)` makes FastAPI run `current_user` first, and pass in the user:
<!-- test: replace-lines services/orders/main.py "@app.post(\"/orders\", status_code=201)" -->
```python
@app.post("/orders", status_code=201)
def place_order(request: OrderRequest, user: User = Depends(current_user)):
```
<!-- test: edit services/orders/main.py "def get_order(order_id: int):" => "def get_order(order_id: int, user: User = Depends(current_user)):" -->
Do the same for `get_order`. `/health`, `/version`, `/products` and `/metrics` stay public: anyone may see the products.

---

## 6. Authorisation: each customer's own orders

Orders must remember who placed each order. Add a column to `Order`:
<!-- test: insert services/orders/main.py after "    status: Mapped[str]" -->
```python
    customer: Mapped[str]
```
In `place_order`, create the order with `customer=user.username`. Add `"customer": order.customer` to `as_dict`, and the username to the "order placed" log fields.
<!-- test: edit services/orders/main.py "total=total, status=\"new\")" => "total=total, status=\"new\", customer=user.username)" -->
<!-- test: edit services/orders/main.py "\"status\": order.status}" => "\"status\": order.status, \"customer\": order.customer}" -->
<!-- test: edit services/orders/main.py "\"status\": order.status}})" => "\"status\": order.status, \"customer\": user.username}})" -->

Then add a list of the signed-in customer's own orders. Add `select` to the SQLAlchemy import (`from sqlalchemy import create_engine, select`), and:
<!-- test: edit services/orders/main.py "from sqlalchemy import create_engine\n" => "from sqlalchemy import create_engine, select\n" -->
<!-- test: append services/orders/main.py -->
```python
@app.get("/orders")
def list_orders(user: User = Depends(current_user)):
    """The signed-in customer's own orders."""
    with Session(engine) as db:
        query = select(Order).where(Order.customer == user.username).order_by(Order.id)
        return [as_dict(order) for order in db.scalars(query)]
```
The `where` clause is the authorisation rule: only orders whose `customer` is the person asking.

---

## 7. Two addresses for Keycloak

Inside its container, orders cannot reach Keycloak at `localhost:8080`: there, `localhost` means the orders container itself. It reaches Keycloak by name, at `keycloak:8080`. But the tokens say `iss: http://localhost:8080/realms/shop`, because that is the address your browser uses. So orders needs both:
- `AUTH_ISSUER`: the issuer written in tokens, `http://localhost:8080/realms/shop`.
- `AUTH_JWKS_URL`: where to fetch the keys, by container name.

In `compose.yaml`, add to orders' `environment`:
<!-- test: insert compose.yaml after "      PAYMENTS_API_KEY: ${PAYMENTS_API_KEY}" -->
```yaml
      AUTH_ISSUER: http://localhost:8080/realms/shop
      AUTH_JWKS_URL: http://keycloak:8080/realms/shop/protocol/openid-connect/certs
```
and to its `depends_on`:
<!-- test: insert compose.yaml after "        condition: service_healthy" -->
```yaml
      keycloak:
        condition: service_started
```

The orders table has a new column, and the existing table in PostgreSQL does not. In development, the simplest fix is to start with a fresh database. `-v` deletes the volumes, and so all existing orders:
```
docker compose down -v
docker compose up -d --build
```
(In production, you would never delete data. Teams change tables with **migrations**, using tools such as Alembic.)

---

## 8. Try it

<!-- test: wait-url "http://localhost:8000/health" 120 -->
<!-- test: wait-url "http://localhost:8080/realms/shop" 240 -->
Without a token:
```
curl.exe -i -X POST http://localhost:8000/orders -H "Content-Type: application/json" -d "@services/orders/order.json"
```
<!-- test: expect "401 Unauthorized" -->
<!-- test: expect "sign in first: no token" -->
**You'll see:** `HTTP/1.1 401 Unauthorized` and `"sign in first: no token"`.

With Alice's token (sign in again first: tokens expire after 5 minutes):
```
python tools/sign-in.py alice
curl.exe -X POST http://localhost:8000/orders -H "@token-alice.txt" -H "Content-Type: application/json" -d "@services/orders/order.json"
```
`-H "@token-alice.txt"` sends the header saved in the file.
<!-- test: expect "\"customer\":\"alice\"" -->
**You'll see** the order, with `"customer":"alice"`.

Now as Bob:
```
python tools/sign-in.py bob
curl.exe http://localhost:8000/orders -H "@token-bob.txt"
```
<!-- test: expect "[]" -->
**You'll see:** `[]`. Bob has no orders, and cannot see Alice's.

### Tests

Your tests now get `401`. As with payments in week 3, replace the dependency during tests. In `test_main.py`, after `main.charge = fake_charge`:
<!-- test: insert services/orders/test_main.py after "main.charge = fake_charge" -->
```python
main.app.dependency_overrides[main.current_user] = lambda: main.User(username="alice")
```
FastAPI then uses this stand-in user instead of checking a real token. Add a test that `GET /orders` returns only the orders the test placed. Also set `os.environ["AUTH_JWKS_URL"] = "http://localhost:9/keys"` at the top, next to `DATABASE_URL`, so the tests never try to reach Keycloak.
<!-- test: edit services/orders/test_main.py "os.environ[\"DATABASE_URL\"]" => "os.environ[\"AUTH_JWKS_URL\"] = \"http://localhost:9/keys\"\nos.environ[\"DATABASE_URL\"]" -->
<!-- test: answer week-7/list-test -->

When the tests pass, ship it: *"Orders checks tokens, and shows customers their own orders"*.
<!-- test: ship "Orders checks tokens, and shows customers their own orders" -->

---

**Next: [Part 4: The web shop, and a security incident](4-the-web-shop-and-a-security-incident.md)**
