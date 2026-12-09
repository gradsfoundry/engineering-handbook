# Week 5: CI/CD

> **From Sarah, team lead**
>
> So far, tests run only when someone remembers to run them, and images are built by hand. That does not scale. This week you build our **CI/CD pipeline**: every pull request is tested automatically, and every merge into `main` is built into images and pushed to our registry, ready to deploy.

## What you will have by the end

On every pull request:
```text
✓ CI / test (orders)     Successful in 15s
✓ CI / test (payments)   Successful in 12s
✓ CI / shop              Successful in 40s
```
On every merge into `main`: images for orders and payments, built, smoke-tested and pushed to GitHub Container Registry, tagged with the commit they came from.

## The plan

| Day | Part |
|---|---|
| 1 | [Part 1: Your first workflow](1-your-first-workflow.md) |
| 2 | [Part 2: Tests on every pull request](2-tests-on-every-pull-request.md) |
| 3–4 | [Part 3: Build and push images](3-build-and-push-images.md) |
| 5 | [Part 4: Green tests, broken service](4-green-tests-broken-service.md) |

## How your work is checked

The grader checks that:
- `.github/workflows/ci.yml` runs on pull requests, and runs the tests
- it builds images only after the tests pass, smoke-tests the orders image, and pushes the images
- your workflow's latest run on `main` succeeded (this turns green after you merge)
- `docs/incidents/image-would-not-start.md` has your incident note
- CI starts orders and its database, with the password read from a GitHub secret
- `README.md` shows the CI status badge

## Interview questions you can answer after this week

- What is CI/CD?
- Walk me through your pipeline.
- Where do you keep secrets for CI?
- What is a smoke test?

---

**Start: [Part 1: Your first workflow](1-your-first-workflow.md)**
