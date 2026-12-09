# Part 3: Tests

[Week 2](README.md) › Part 3 of 4

Write tests that check your service automatically, then ship it.

---

## 9. Why tests

You just checked your API by hand, with curl. That works once. But every time anyone changes the code, everything would need checking again, by hand. Nobody does that reliably, so things break.

A **test** is code that calls your code and checks the result. You run all the tests with one command, in seconds, as often as you like. Tests are how a team changes code with confidence.

**Official docs:** [pytest](https://docs.pytest.org/), [Testing in FastAPI](https://fastapi.tiangolo.com/tutorial/testing/)

**What it is:** *"The pytest framework makes it easy to write small, readable tests, and can scale to support complex functional testing for applications and libraries."* ([pytest](https://docs.pytest.org/))

**In plain words:** you write functions whose names start with `test_`. pytest finds them, runs them, and reports which passed and which failed.

Add pytest, and `httpx`, which FastAPI's test client uses:
```
uv add --dev pytest httpx
```
`--dev` marks them as needed for development and testing only, not for running the service.

---

## 10. Your first tests

Create `services/orders/test_main.py`:
<!-- test: write services/orders/test_main.py -->
```python
from fastapi.testclient import TestClient

from main import app

client = TestClient(app)


def test_health_answers_ok():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok", "service": "orders"}


def test_unknown_path_is_404():
    response = client.get("/does-not-exist")
    assert response.status_code == 404
```
- `TestClient(app)` calls your API directly, without starting a server.
- `assert` means "this must be true". If it is not, the test fails, and pytest shows what it got instead.

Run the tests:
```
uv run pytest
```
<!-- test: expect "2 passed" -->
**You'll see:** `2 passed`. pytest may also show a warning from one of the libraries, about `httpx`. It does not affect your tests; you can ignore it.

### See a test fail

In `main.py`, change `"ok"` to `"okay"`, save, and run `uv run pytest` again.
<!-- test: edit services/orders/main.py "\"ok\"" => "\"okay\"" -->
<!-- test: run-fails "uv run pytest" -->

**You'll see:**
```text
E         Differing items:
E         {'status': 'okay'} != {'status': 'ok'}
1 failed, 1 passed
```
The test caught the change and shows exactly what is different. Change it back to `"ok"`, and the tests pass again.
<!-- test: edit services/orders/main.py "\"okay\"" => "\"ok\"" -->
<!-- test: run "uv run pytest" -->
<!-- test: expect "2 passed" -->

### Your turn

Add a test for `GET /version`: it answers `200`, and the answer has a `version`. Run `uv run pytest` until you see `3 passed`.
<!-- test: answer week-2/version-test -->

---

## 11. Ship it

Go back to the top of your repo, and commit:
```
cd ../..
git status
```
<!-- test: expect "services/" -->
**You'll see** `services/` as new. `.venv` is not listed: `.gitignore` keeps it out.
```
git add services
git commit -m "Add the orders service with health and version APIs, and tests"
git push -u origin add-health-check
```
Open a pull request with a description, such as: *"Adds the orders service skeleton: GET /health and GET /version, with tests."*
<!-- test: pr "Add the orders service" "Adds the orders service skeleton: GET /health and GET /version, with tests." -->

This time, the check does more than look at files: it **starts your service on GitHub** and calls `/health` and `/version`, and runs your tests. When it says **Ready to merge**, merge the pull request, then:
<!-- test: merge -->
```
git checkout main
git pull
```

---

**Next: [Part 4: The service won't start](4-the-service-wont-start.md)**
