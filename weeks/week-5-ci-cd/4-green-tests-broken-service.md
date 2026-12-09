# Part 4: Green tests, broken service

[Week 5](README.md) › Part 4 of 4

An incident where every check is green, but the service is broken. Find it, fix it, and add a check so it cannot happen again. Then test the whole service in CI, with your first secret.

---

## 8. The incident

> **From Arun**
>
> I moved the price calculation into its own file, to keep `main.py` tidy. All tests passed in CI, and the image was pushed. But when I start the image, orders crashes immediately.

Make Arun's change, on a new branch:
```
git checkout main
git pull
git checkout -b image-would-not-start
```
Create `services/orders/pricing.py`:
<!-- test: write services/orders/pricing.py -->
```python
def order_total(price, quantity):
    """The total for an order, in cents."""
    return price * quantity
```
In `main.py`, add `from pricing import order_total` to the imports, and change the total line in `place_order` to:
<!-- test: edit services/orders/main.py "from pydantic import" => "from pricing import order_total\nfrom pydantic import" -->
<!-- test: replace services/orders/main.py "    total = product[" -->
```python
    total = order_total(product["price"], request.quantity)
```
Run the tests:
```
cd services/orders
uv run pytest
cd ../..
```
<!-- test: expect "passed" -->
**You'll see:** all passed. Now start the system:
```
docker compose build
docker compose up -d
docker compose ps
```
After changing code, build first, then start: `docker compose build` builds the new images, and `up -d` replaces every container whose image changed. (Doing both at once, with `up -d --build`, sometimes keeps the old container running when the shop is already up.)
<!-- test: expect-not "-orders-" -->
**You'll see** that orders is not running. Read its logs:
```
docker compose logs orders --tail 5
```
**You'll see:**
```text
ModuleNotFoundError: No module named 'pricing'
```

### Find the cause

The tests run your code from the repo, where `pricing.py` exists. The image only contains what the Dockerfile copies, and the Dockerfile copies `main.py` only. So the tests were right, the image build succeeded, and the service still could not start.

### Fix it

In `services/orders/Dockerfile`, copy every Python file:
<!-- test: replace services/orders/Dockerfile "COPY main.py ./" -->
```dockerfile
COPY *.py ./
```
(replacing `COPY main.py ./`). Then `docker compose build` and `docker compose up -d`, and `docker compose ps` shows orders running.
<!-- test: run "docker compose build" -->
<!-- test: run "docker compose up -d" -->
<!-- test: run "docker compose ps" -->
<!-- test: expect "-orders-" -->

### Make sure it cannot happen again

Tests check the code; nothing checked that the **image** actually starts. Add a **smoke test** to the images job: start the new image, and check its health check answers, before pushing it. In `ci.yml`, between **Build the image** and **Push the image**, add:
<!-- test: insert .github/workflows/ci.yml before "      - name: Push the image" -->
```yaml
      - name: Smoke test the image
        if: matrix.service == 'orders'
        run: |
          docker run -d --name smoke -p 8000:8000 -e PRODUCTS_FILE=/data/products.json -v "$PWD/data:/data" "$IMAGE:${{ github.sha }}"
          sleep 5
          curl --fail http://localhost:8000/health
```
- `run: |` lets a step run several commands, one per line.
- `curl --fail` fails the step, and the job, if the service does not answer with a success status. Then the push step never runs, and a broken image never reaches the registry.

(The orders image needs a database to place orders, but its health check does not, so this is enough to prove it starts.)

### Write it down

Create `docs/incidents/image-would-not-start.md`:
<!-- test: write docs/incidents/image-would-not-start.md -->
```text
# Incident: the orders image would not start

What happened: tests passed and the image was pushed, but the container crashed at start-up.
Cause: main.py imported pricing.py, but the Dockerfile only copied main.py into the image.
How we found it: docker compose ps showed orders not running; its logs showed ModuleNotFoundError.
Fix: the Dockerfile copies every .py file.
Prevention: CI now starts each orders image and checks /health before pushing it.
```
Ship it all in one pull request: *"Copy every Python file into the image, and smoke-test images in CI"*.
<!-- test: ship "Copy every Python file into the image, and smoke-test images in CI" -->
<!-- test: main-ci -->

---

## 9. A test of the whole shop, and your first secret

> **From Arun**
>
> The smoke test proves the orders image starts. It doesn't prove the shop works: orders with its database, the way it runs for real. Let's start the whole thing in CI, on every pull request.

```
git checkout main
git pull
git checkout -b test-the-whole-shop
```
In `.github/workflows/ci.yml`, add a third job at the end of the file. Indent it like `test:` and `images:`, two spaces in:
<!-- test: append .github/workflows/ci.yml -->
```yaml
  shop:
    needs: test
    runs-on: ubuntu-latest
    env:
      POSTGRES_PASSWORD: ${{ secrets.POSTGRES_PASSWORD }}
    steps:
      - uses: actions/checkout@v7
      - name: Start orders and its database
        run: docker compose up -d --build db orders
      - name: Check orders answers
        run: curl --fail --retry 15 --retry-delay 2 --retry-all-errors http://localhost:8000/health
```
- `docker compose up ... db orders` starts the same database and orders service as on your laptop. Orders waits for the database's health check, as you set up in week 4, so if the database can't start, this step fails.
- `curl --retry 15 --retry-delay 2 --retry-all-errors` tries again every 2 seconds, up to 15 times, while orders starts.
- `${{ secrets.POSTGRES_PASSWORD }}` reads a **secret** called `POSTGRES_PASSWORD`. On your laptop, Compose reads the password from `.env`. But `.env` is never committed, so CI doesn't have it. Without a password, PostgreSQL refuses to start, and so does the job.

### Store the secret on GitHub

**Official docs:** [Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)

At work, this is how you give CI a password: on the repo's settings page. Open your repo on GitHub, then:
1. Click **Settings**.
2. In the sidebar, under **Security**, click **Secrets and variables**, then **Actions**.
3. On the **Secrets** tab, click **New repository secret**.
4. **Name:** `POSTGRES_PASSWORD`. **Secret:** a new long password, such as a random string from a password manager. It does not need to match your `.env`: CI creates a new, empty database for every run.
5. Click **Add secret**.
<!-- test: run "gh secret set POSTGRES_PASSWORD --body ci-database-password-for-tests" -->

The secret is now listed, with when it was last updated. Nobody can read its value again, not even you: you can only replace it, or remove it.

Ship it: *"Start orders and its database in CI"*.
<!-- test: ship "Start orders and its database in CI" -->

On the pull request, open the checks and click **CI / shop**, then open the step **Start orders and its database**. At the top, under `env:`, the password shows as `***`: GitHub hides a secret's value in every log.

<!-- test: main-ci -->
---

## Week 5 complete

Every pull request is now tested automatically, including the whole service with its database, using a password kept as a GitHub secret. Every merge builds the images, checks they start, and pushes them to the registry, tagged with their commit. That is a CI/CD pipeline, and you built it.

### Interview questions

**What is CI/CD?**
Continuous integration: every change is tested automatically when it is pushed. Continuous delivery or deployment: every change that passes is built and shipped automatically.

**Walk me through your pipeline.**
On a pull request, the tests for each service run in parallel. On a merge into `main`, each service is built into an image, the orders image is smoke-tested, and the images are pushed to GitHub Container Registry, tagged with the commit ID.

**Where do you keep secrets for CI?**
In the CI system's secrets store, never in Git or in workflow files. In GitHub, under the repo's **Settings** › **Secrets and variables** › **Actions**; the workflow reads them as `${{ secrets.NAME }}`, and GitHub hides their values in logs. GitHub also gives each run a short-lived `GITHUB_TOKEN`. Larger teams use a secrets manager.

**What is a smoke test?**
A quick check that the built software starts and answers at all, such as calling its health check, before anything more is done with it.

---

**Next week: [Week 6: Observability](../week-6-observability/README.md)**
