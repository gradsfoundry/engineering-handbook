# Part 2: The health check

[Week 2](README.md) › Part 2 of 4

Write the smallest useful service, run it, and call it.

---

## 4. APIs and HTTP

**Official docs:** [API](https://developer.mozilla.org/en-US/docs/Glossary/API), [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) (MDN)

**What it is:** *"An API (Application Programming Interface) is a set of features and rules that exist inside a software program (the application) enabling interaction with it through software - as opposed to a human user interface."* ([MDN](https://developer.mozilla.org/en-US/docs/Glossary/API)) *"HTTP is an application-layer protocol for transmitting hypermedia documents, such as HTML."* ([MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP))

**In plain words:** a website is made for people; an API is made for programs. The shop's app asks the orders service for data through its API. Requests and answers travel over HTTP, the same protocol websites use.

An HTTP request has a **method** and a **path**: `GET /health` means "give me /health". The answer has a **status code** (`200` OK, `404` not found, `500` server error) and usually a body in **JSON**: *"JavaScript Object Notation (JSON) is a data-interchange format."* ([MDN](https://developer.mozilla.org/en-US/docs/Glossary/JSON)), such as `{"status": "ok"}`.

A **health check** is an API that simply answers "I'm up". Monitoring tools and load balancers call it every few seconds, to know whether a service is working. That is why every service has one.

---

## 5. The project

Start a branch:
```
git checkout main
git pull
git checkout -b add-health-check
```
Create the service's folder, and move into it:
```
mkdir services
mkdir services/orders
cd services/orders
```
Create the project:
```
uv init --bare
```
This creates `pyproject.toml`: the project's name, the Python version it needs, and, soon, its packages.

Add the two packages the service needs:
```
uv add fastapi uvicorn
```
- **FastAPI:** *"FastAPI is a modern, fast (high-performance), web framework for building APIs with Python based on standard Python type hints."* ([FastAPI](https://fastapi.tiangolo.com/)) In plain words: you write a Python function for each API, and FastAPI handles the HTTP and JSON.
- **Uvicorn:** *"Uvicorn is an ASGI web server implementation for Python."* ([Uvicorn](https://uvicorn.dev/)) In plain words: the program that listens for HTTP requests and passes each one to your FastAPI code.

**You'll see** uv install the packages, and two new things appear: `uv.lock`, with the exact versions, and the `.venv` folder, where they are installed. `.venv` is in your `.gitignore`, so it will not be committed.

---

## 6. The code

Create `services/orders/main.py`:
<!-- test: write services/orders/main.py -->
```python
from fastapi import FastAPI

app = FastAPI(title="Orders service")


@app.get("/health")
def health():
    return {"status": "ok", "service": "orders"}
```
Line by line:
- `app = FastAPI(...)` creates the service.
- `@app.get("/health")` says: when a `GET` request for `/health` arrives, run the function below.
- `return {...}` is the answer. FastAPI turns it into JSON, with status `200`.

---

## 7. Run it

<!-- test: background "Uvicorn running on" -->
```
uv run uvicorn main:app --reload --port 8000
```
- `uv run` runs a command with the project's packages.
- `main:app` means the `app` object in `main.py`.
- `--reload` restarts the service automatically when you save a change.
- `--port 8000` listens on port 8000. A **port** is a numbered entry point on a computer; each service listens on its own.

**You'll see:** `Uvicorn running on http://127.0.0.1:8000`. Leave it running.

Open a second terminal (the **+** button in the terminal panel) and call your API:
```
curl.exe http://localhost:8000/health
```
**curl** is a *"command line tool and library for transferring data with URLs"* ([curl.se](https://curl.se/)). It sends the same request a browser would, and prints the answer. On Windows, type `curl.exe`: in PowerShell, plain `curl` runs a different command.

**You'll see:**
```text
{"status":"ok","service":"orders"}
```
Go back to the first terminal: Uvicorn logged the request, `"GET /health HTTP/1.1" 200 OK`.

Now open **http://localhost:8000/docs** in your browser. FastAPI generates this page from your code: every API, with a **Try it out** button.

---

## 8. Your turn: a version API

Teams need to know which version of a service is running. Add a second API yourself:

- `GET /version` answers `{"version": "0.1.0"}`.

<!-- test: answer week-2/version -->
It is the same shape as `health`. When it works, `curl.exe http://localhost:8000/version` shows the version.

<!-- test: stop -->
Stop the service with **Ctrl+C**.

---

**Next: [Part 3: Tests](3-tests.md)**
