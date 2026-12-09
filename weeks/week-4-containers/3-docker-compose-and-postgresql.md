# Part 3: Docker Compose and PostgreSQL

[Week 4](README.md) › Part 3 of 4

Describe the whole shop in one file, with a real database, and start it with one command.

---

## 6. PostgreSQL

**Official docs:** [About PostgreSQL](https://www.postgresql.org/about/)

**What it is:** *"PostgreSQL is a powerful, open source object-relational database system that uses and extends the SQL language combined with many features that safely store and scale the most complicated data workloads."* ([postgresql.org](https://www.postgresql.org/about/))

**In plain words:** the database most teams use in production. SQLite is a single file, for one program; PostgreSQL is a database server that many services can use at once, safely. You do not install it: it runs in a container, from the official image.

Your code already reads the database's address from `DATABASE_URL`. Only one thing is needed: the PostgreSQL driver for SQLAlchemy.
```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b one-command
cd services/orders
uv add "psycopg[binary]"
cd ../..
```

---

## 7. Docker Compose

**Official docs:** [Docker Compose](https://docs.docker.com/compose/), [Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)

**What it is:** *"Docker Compose is a tool for defining and running multi-container applications."* ([Docker Docs](https://docs.docker.com/compose/))

**In plain words:** instead of a long `docker run` command for each container, you describe every container in one file, and start them all together. Compose also connects them on one private network, where they reach each other **by name**.

You will also see `docker-compose` (with a hyphen) and files called `docker-compose.yml` in older projects and tutorials. That is Compose version 1, which Docker stopped updating in 2023. The file format is the same. Today, the command is `docker compose` (with a space, part of Docker itself), and the preferred file name is `compose.yaml`.

Create `compose.yaml` at the top of your repo:
<!-- test: write compose.yaml -->
```yaml
services:
  orders:
    build: services/orders
    ports:
      - "8000:8000"
    environment:
      PRODUCTS_FILE: /data/products.json
      DATABASE_URL: postgresql+psycopg://shop:${POSTGRES_PASSWORD}@db:5432/shop
      PAYMENTS_URL: http://payments:8001
      PAYMENTS_API_KEY: ${PAYMENTS_API_KEY}
    volumes:
      - ./data:/data
    depends_on:
      db:
        condition: service_healthy

  payments:
    build: services/payments
    environment:
      PAYMENTS_API_KEY: ${PAYMENTS_API_KEY}

  db:
    image: postgres:19
    environment:
      POSTGRES_USER: shop
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: shop
    volumes:
      - db-data:/var/lib/postgresql
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "shop"]
      interval: 2s
      retries: 15

volumes:
  db-data:
```
What to notice:
- **Names are addresses.** Orders reaches payments at `http://payments:8001`, and the database at `db:5432`. Inside a container, `localhost` means that container itself, never another one.
- **Only orders publishes a port.** Customers talk to orders. Payments and the database are reachable only inside the network, by orders. That is a deliberate security choice.
- **`depends_on` with `condition: service_healthy`**: orders starts only once PostgreSQL's health check (`pg_isready`) passes.
- **`volumes: db-data`**: the database's files are kept in a named volume, mounted at `/var/lib/postgresql` (the place PostgreSQL 18 and later expect it), so orders survive restarts.
- **`${POSTGRES_PASSWORD}` and `${PAYMENTS_API_KEY}`**: secrets are not written in the file. Compose reads them from a `.env` file next to it.

Create `.env` at the top of your repo, with values of your own:
<!-- test: write .env -->
```text
POSTGRES_PASSWORD=choose-a-long-random-password
PAYMENTS_API_KEY=choose-another-long-random-key
```
`.env` is in `.gitignore`. Check with `git status`: it must not be listed.
<!-- test: run "git status" -->
<!-- test: expect-not ".env" -->

---

## 8. Start the shop

```
docker compose up -d --build
```
- `up` creates and starts every service.
- `-d` runs them in the background.
- `--build` builds the images first.

**You'll see** the database become **Healthy**, then payments and orders **Started**.
```
docker compose ps
```
<!-- test: expect "Up" -->
**You'll see** three services, each with a status starting with `Up`.

Place an order:
```
curl.exe -X POST http://localhost:8000/orders -H "Content-Type: application/json" -d "@services/orders/order.json"
```
<!-- test: expect "\"total\":500,\"status\":\"paid\"" -->
**You'll see:** `"total":500,"status":"paid"`. Orders charged the card through payments, and saved the order in PostgreSQL.

### Logs

```
docker compose logs orders
docker compose logs payments
```
Each service's output: the request in orders, the charge in payments. Logs are the first place to look when something goes wrong.

### Data survives restarts

```
docker compose down
docker compose up -d
curl.exe http://localhost:8000/orders/1
```
<!-- test: expect "\"id\":1" -->
The order is still there. `down` removes the containers but keeps the `db-data` volume. (`docker compose down -v` would delete the volume, and the data with it.)

### Tell people how to run it

Anyone who opens your repo should be able to start the shop. Add a section to `README.md`, after **What it does**:
<!-- test: insert README.md before "## Built by" -->
````text
## Run it

You need Docker Desktop. Then:

```
docker compose up -d --build
```

Orders answers on http://localhost:8000, for example http://localhost:8000/products.
````
And add Python, FastAPI, Docker and PostgreSQL to **Built with**.
<!-- test: answer week-4/built-with -->

<!-- test: ship "Run the shop with Docker Compose and PostgreSQL" -->
Ship it: *"Run the shop with Docker Compose and PostgreSQL"*. The grader now starts your system on GitHub the same way, and places real orders against it.

---

**Next: [Part 4: Nobody can pay](4-nobody-can-pay.md)**
