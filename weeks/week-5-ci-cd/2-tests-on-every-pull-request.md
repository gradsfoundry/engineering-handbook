# Part 2: Tests on every pull request

[Week 5](README.md) › Part 2 of 4

Run every service's tests on every pull request, and see CI stop a bug.

---

## 3. The CI workflow

Replace the hello workflow with the real one:
```
git checkout main
git pull
git checkout -b run-tests-in-ci
git rm .github/workflows/hello.yml
```
Create `.github/workflows/ci.yml`:
<!-- test: write .github/workflows/ci.yml -->
```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        service: [orders, payments]
    defaults:
      run:
        working-directory: services/${{ matrix.service }}
    steps:
      - uses: actions/checkout@v7
      - uses: astral-sh/setup-uv@v10.4.2
      - run: uv run pytest
```
- `on:` runs the workflow on every pull request, and on every push to `main`, which happens each time a pull request is merged.
- `fail-fast: false`: if one service's tests fail, the other's still run to the end, so you see every failure, not just the first.
- `matrix:` runs the same job once for each service, in parallel. `${{ matrix.service }}` becomes `orders` in one copy and `payments` in the other.
- `working-directory:` runs the commands inside that service's folder.
- `astral-sh/setup-uv` installs uv on the runner. Then `uv run pytest` runs the same command you run on your laptop.

```
git add .github
git commit -m "Run every service's tests in CI"
git push -u origin run-tests-in-ci
```
Open the pull request and scroll to the checks at the bottom.
<!-- test: pr "Run every service's tests in CI" "Runs the tests of orders and payments on every pull request, and on every merge into main." -->
<!-- test: checks "test (orders)=pass" "test (payments)=pass" -->
**You'll see:**
<!-- test: show -->
```text
✓ CI / test (orders) (pull_request)     Successful in 15s
✓ CI / test (payments) (pull_request)   Successful in 12s
```
Merge it.
<!-- test: merge -->

---

## 4. CI catches a bug

See what CI is for. Make a mistake on purpose:
```
git checkout main
git pull
git checkout -b change-total
```
In `services/orders/main.py`, change `product["price"] * request.quantity` to `product["price"] + request.quantity`. Commit and push:
<!-- test: edit services/orders/main.py "product[\"price\"] * request.quantity" => "product[\"price\"] + request.quantity" -->
```
git commit -am "Change how the order total is calculated"
git push -u origin change-total
```
`-am` stages every changed file that Git already tracks, and commits, in one step.

Open a pull request.
<!-- test: pr-blocked "Change how the order total is calculated" "Changes the order total calculation." -->
<!-- test: checks "test (orders)=fail" "test (payments)=pass" -->
**You'll see:**
<!-- test: show -->
```text
✗ CI / test (orders) (pull_request)     Failing after 13s
✓ CI / test (payments) (pull_request)   Successful in 12s
```
Click **Details** next to the failing check, and find the failed assertion: `assert 252 == 500`. CI caught the bug before it reached `main`, and shows exactly what is wrong. The grader blocks it too: its comment says **Not ready to merge**, because an earlier step, *The orders tests pass*, now fails.
<!-- test: ci-log "assert 252 == 500" -->

Fix it on the same branch: change `+` back to `*`, then:
<!-- test: edit services/orders/main.py "product[\"price\"] + request.quantity" => "product[\"price\"] * request.quantity" -->
```
git commit -am "Fix the order total: price times quantity"
git push
```
<!-- test: checks "test (orders)=pass" "test (payments)=pass" -->
The pull request runs again and turns green. Since nothing needs to change in `main`, close the pull request without merging (**Close pull request**), and delete the branch:
<!-- test: close-pr -->
```
git checkout main
git branch -D change-total
```

---

**Next: [Part 3: Build and push images](3-build-and-push-images.md)**
