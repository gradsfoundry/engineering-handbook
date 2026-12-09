# Part 1: Products

[Week 3](README.md) › Part 1 of 4

Read the product list from a file, and serve it from your API.

---

## 1. The product list

The shop's product catalogue is in `data/products.json`: 13 products, including the sparkling water you added in week 1. The first one is:
<!-- test: show -->
```json
{
  "id": 1,
  "sku": "COF-500",
  "name": "Ground coffee 500 g",
  "category": "Drinks",
  "price": 250,
  "currency": "USD",
  "in_stock": true
}
```
It is **JSON**: a list (`[ ... ]`) of products, each one a set of named values (`{ ... }`). Real shops keep their catalogue in a similar format.
- `sku` (stock keeping unit) is the product's code in the warehouse.
- `price` is in **cents**: 250 means $2.50. Shops store money as whole numbers of the smallest unit, never as decimals like `2.50`, because decimal numbers in computers can introduce rounding errors.

```
git checkout main
git pull
git checkout -b list-products
cd services/orders
```

---

## 2. Settings from the environment

Where is the product list? On your laptop it is at `../../data/products.json` (two folders up from `services/orders`). Next week, inside a container, it will be somewhere else. The code should not change between the two.

The usual answer is an **environment variable**: a named setting given to a program from outside. The code reads the setting, and falls back to a default when it is not set. You will use this for every setting from now on: file paths, other services' addresses, database addresses and secrets.

---

## 3. GET /products

Update `main.py`, so it reads:
<!-- test: write services/orders/main.py -->
```python
import json
import os

from fastapi import FastAPI, HTTPException

PRODUCTS_FILE = os.environ.get("PRODUCTS_FILE", "../../data/products.json")

app = FastAPI(title="Orders service")


def load_products():
    with open(PRODUCTS_FILE, encoding="utf-8") as f:
        return {product["id"]: product for product in json.load(f)}


PRODUCTS = load_products()


@app.get("/health")
def health():
    return {"status": "ok", "service": "orders"}


@app.get("/version")
def version():
    return {"version": "0.1.0"}


@app.get("/products")
def list_products():
    return list(PRODUCTS.values())
```
What is new:
- `os.environ.get("PRODUCTS_FILE", "...")` reads the environment variable `PRODUCTS_FILE`, or uses the default path when it is not set.
- `json.load(f)` reads the file into Python: a list of **dictionaries**, one per product, with the same named values.
- `{product["id"]: product for ...}` stores the products by id, so finding one later is instant.

(Keep your `version` function as you wrote it last week.)

Run it, and call it:
<!-- test: background "Uvicorn running on" -->
```
uv run uvicorn main:app --reload --port 8000
```
In a second terminal:
```
curl.exe http://localhost:8000/products
```
**You'll see** all 13 products, starting with:
```text
[{"id":1,"sku":"COF-500","name":"Ground coffee 500 g","category":"Drinks","price":250,"currency":"USD","in_stock":true},...
```

---

## 4. Your turn: GET /products/{id}

The shop's product page needs one product at a time. Add it yourself:
- `GET /products/1` answers with product 1.
- `GET /products/99` answers `404`, because there is no product 99.

Two hints:
- `@app.get("/products/{product_id}")` with `def get_product(product_id: int):` gives you the number from the path.
- `raise HTTPException(status_code=404, detail="no product with id 99")` answers `404` with a message.

<!-- test: answer week-3/get-product -->
Check it:
```
curl.exe -i http://localhost:8000/products/99
```
<!-- test: expect "404 Not Found" -->
`-i` also prints the status line. **You'll see:** `HTTP/1.1 404 Not Found`.

The FastAPI tutorial on [path parameters](https://fastapi.tiangolo.com/tutorial/path-params/) shows this pattern if you need it.

Add tests to `test_main.py`: one that `GET /products` returns 13 products, one for `GET /products/1`, and one for the `404`. When `uv run pytest` passes, stop the service with **Ctrl+C**, and ship it:
<!-- test: answer week-3/product-tests -->
<!-- test: stop -->
```
cd ../..
git add services
git commit -m "List products, and get one product by id"
git push -u origin list-products
```
Open the pull request, wait for the check, merge, then `git checkout main` and `git pull`.
<!-- test: pr "List products, and get one product by id" "Adds GET /products, read from data/products.json, and GET /products/{id}, with tests." -->
<!-- test: merge -->
<!-- test: run "git checkout main" -->
<!-- test: run "git pull" -->

From now on, **ship it** means exactly this: commit, push, pull request with a description, check, merge, pull.

---

**Next: [Part 2: Orders in a database](2-orders-in-a-database.md)**
