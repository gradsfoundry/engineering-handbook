# Part 2: Orders in a database

[Week 3](README.md) › Part 2 of 4

Accept orders from customers, work out the total, and save them in a database.

---

## 5. A database

If orders were kept in a Python variable, they would disappear every time the service restarts. A **database** keeps data safely on disk, and lets many programs read and write it.

This week you use **SQLite**: a small database that is just a file, with nothing to install. Next week you will switch to **PostgreSQL**, the database most teams use in production, without changing your code. That is possible because you will talk to the database through **SQLAlchemy**, a Python library that works with many databases, and the database's address will come from an environment variable, `DATABASE_URL`.

```
git checkout -b take-orders
cd services/orders
uv add sqlalchemy
```

---

## 6. The orders table

Add to the imports at the top of `main.py`:
<!-- test: insert services/orders/main.py after "from fastapi import" -->
```python
from pydantic import BaseModel
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column
```
Add this setting next to `PRODUCTS_FILE`:
<!-- test: insert services/orders/main.py after "PRODUCTS_FILE = " -->
```python
DATABASE_URL = os.environ.get("DATABASE_URL", "sqlite:///orders.db")
```
And this, after `PRODUCTS = load_products()`:
<!-- test: insert services/orders/main.py after "PRODUCTS = load_products()" -->
```python
class Base(DeclarativeBase):
    pass


class Order(Base):
    __tablename__ = "orders"
    id: Mapped[int] = mapped_column(primary_key=True)
    product_id: Mapped[int]
    quantity: Mapped[int]
    total: Mapped[int]
    status: Mapped[str]


engine = create_engine(DATABASE_URL)
Base.metadata.create_all(engine)
```
- `class Order` describes a **table** called `orders`: one row per order, with these columns. `id` is the **primary key**: a unique number, given automatically.
- `create_engine(DATABASE_URL)` connects to the database. `sqlite:///orders.db` means "a SQLite database in the file `orders.db`".
- `create_all` creates the table if it does not exist yet.

`orders.db` is in your `.gitignore` (`*.db`): data does not go into Git, only code.

---

## 7. POST /orders

A `GET` reads data. A `POST` sends new data: here, an order, as JSON:
<!-- test: show -->
```json
{"product_id": 1, "quantity": 2}
```
Add to the end of `main.py`:
<!-- test: append services/orders/main.py -->
```python
class OrderRequest(BaseModel):
    product_id: int
    quantity: int


def as_dict(order):
    return {"id": order.id, "product_id": order.product_id, "quantity": order.quantity,
            "total": order.total, "status": order.status}


@app.post("/orders", status_code=201)
def place_order(request: OrderRequest):
    product = PRODUCTS.get(request.product_id)
    if product is None:
        raise HTTPException(status_code=404, detail=f"no product with id {request.product_id}")
    total = product["price"] * request.quantity

    with Session(engine) as db:
        order = Order(product_id=request.product_id, quantity=request.quantity, total=total, status="new")
        db.add(order)
        db.commit()
        return as_dict(order)
```
- `class OrderRequest(BaseModel)` describes what an order must look like. FastAPI checks every request against it. If a request does not match, for example `"quantity": "lots"`, FastAPI answers `422 Unprocessable Content` before your code runs.
- `status_code=201` is `201 Created`: the usual answer when something new was made.
- `Session(engine)` opens a conversation with the database. `db.add` and `db.commit` save the new order. After the commit, the order has its `id`.

Run the service. Typing JSON directly in PowerShell is error-prone, so put the order in a file. Create `services/orders/order.json`:
<!-- test: start "uv run uvicorn main:app --reload --port 8000" "Uvicorn running on" -->
<!-- test: write services/orders/order.json -->
```json
{"product_id": 1, "quantity": 2}
```
Then:
```
curl.exe -X POST http://localhost:8000/orders -H "Content-Type: application/json" -d "@order.json"
```
- `-X POST` sends a POST instead of a GET.
- `-H "Content-Type: application/json"` says the body is JSON.
- `-d "@order.json"` sends the contents of the file.

**You'll see:**
```text
{"id":1,"product_id":1,"quantity":2,"total":500,"status":"new"}
```
Two bags of coffee at 250 cents each: 500. Restart the service, and place another order: its `id` is `2`. The first order survived the restart, in `orders.db`.
<!-- test: stop -->
<!-- test: start "uv run uvicorn main:app --reload --port 8000" "Uvicorn running on" -->
<!-- test: run "curl.exe -X POST http://localhost:8000/orders -H \"Content-Type: application/json\" -d \"@order.json\"" -->
<!-- test: expect "\"id\":2" -->

---

## 8. Your turn: GET /orders/{id}

Add `GET /orders/{order_id}`:
- it answers with the order, using `as_dict`;
- an order that does not exist answers `404`.

Hint: `db.get(Order, order_id)` finds a row by its primary key, or returns `None`.
<!-- test: answer week-3/get-order -->

### Tests with their own database

Tests must never touch real data. At the very top of `test_main.py`, before `from main import app`, add:
<!-- test: insert services/orders/test_main.py before "from fastapi.testclient import TestClient" -->
```python
import os
import tempfile

os.environ["DATABASE_URL"] = "sqlite:///" + os.path.join(tempfile.mkdtemp(), "test.db")
```
This points the service at a fresh, empty database in a temporary folder, just for the tests. Then add tests for: placing an order (status `201`, total `500`), finding it again with `GET /orders/{id}`, and a `404` for an unknown product.

When `uv run pytest` passes, stop the service with **Ctrl+C**, and ship it: *"Take orders, and save them in a database"*.
<!-- test: answer week-3/order-tests -->
<!-- test: stop -->
<!-- test: ship "Take orders, and save them in a database" -->

---

**Next: [Part 3: Payments](3-payments.md)**
