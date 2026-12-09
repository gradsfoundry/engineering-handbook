# Part 4: The service won't start

[Week 2](README.md) › Part 4 of 4

Your first incident: a service that refuses to start. Read the error, find the cause, fix it.

---

## 12. The incident

> **From Arun**
>
> I tried to run your orders service, and it just crashed with a long error. It was working for you, right?

Reproduce it. Start the service in one terminal:
<!-- test: background "Uvicorn running on" -->
```
cd services/orders
uv run uvicorn main:app --port 8000
```
Now, in a second terminal, start it **again**, the same way, as Arun did by mistake:
<!-- test: fails -->
```
cd services/orders
uv run uvicorn main:app --port 8000
```
<!-- test: mac-see "address already in use" -->
**You'll see** an error ending with something like:
```text
ERROR:    [Errno 10048] error while attempting to bind on address ('127.0.0.1', 8000): only one usage of each socket address (protocol/network address/port) is normally permitted
```

### Read the error

Long errors look frightening, but the useful part is usually the **last line**. This one says: port 8000 is already in use. Only one program can listen on a port at a time, and the first service already has it.

### Find what is using the port

<!-- test: mac-instead "lsof -i :8000" -->
```
netstat -ano | findstr :8000
```
<!-- test: expect "LISTEN" -->
**You'll see** a line ending with `LISTENING` and a number: the **process ID** (PID) of the program holding the port.

### Fix it

Two ways, and both are common:
- Stop the first service (**Ctrl+C** in its terminal), then start the second one.
- Or run the second on another port: `uv run uvicorn main:app --port 8001`.

Stop both services when you are done.
<!-- test: stop -->

### Write it down

Teams write a short note after each incident, so the same problem is solved faster next time. Go back to the top of your repo, and start a branch for it:
```
cd ../..
git checkout main
git pull
git checkout -b write-up-port-in-use
```
Create `docs/incidents/port-in-use.md`:
<!-- test: write docs/incidents/port-in-use.md -->
```text
# Incident: orders would not start

What happened: starting the orders service failed with "error while attempting to bind on address".
Cause: another copy of the service was already running on port 8000.
How we found it: the last line of the error; netstat showed which process held port 8000.
Fix: stopped the first copy (or used another port).
```
<!-- test: ship "Write up the port-in-use incident" -->
Ship it through a pull request: *"Write up the port-in-use incident"*.

---

## Week 2 complete

You have a real service skeleton, with a health check, a version API, and tests, checked automatically on every pull request. Next week it starts taking orders.

### Interview questions

**What is the difference between pip and uv?**
Both install Python packages. uv is much faster, keeps each project's packages separate automatically, and records exact versions in a lock file, so everyone gets the same ones.

**What does Uvicorn do?**
It is the web server: it listens on a port for HTTP requests and passes each one to the FastAPI application.

**What is a health check?**
An endpoint that reports whether the service is up. Monitoring tools and load balancers call it regularly to decide if the service is healthy.

**Why write tests?**
So that every change can be checked automatically in seconds, and mistakes are caught before they reach customers.

---

**Next week: [Week 3: Orders and payments](../week-3-orders-and-payments/README.md)**
