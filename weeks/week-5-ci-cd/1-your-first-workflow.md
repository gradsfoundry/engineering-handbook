# Part 1: Your first workflow

[Week 5](README.md) › Part 1 of 4

Understand CI/CD, and make GitHub run commands for you.

---

## 1. CI/CD and GitHub Actions

**Official docs:** [Continuous integration](https://docs.github.com/en/actions/get-started/continuous-integration), [Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)

**What it is:** *"Continuous integration (CI) is a software practice that requires frequently committing code to a shared repository."* *"Continuous deployment (CD) is the practice of using automation to publish and deploy software updates."* ([GitHub Docs](https://docs.github.com/en/actions/get-started/continuous-integration)) *"GitHub Actions is a continuous integration and continuous delivery (CI/CD) platform that allows you to automate your build, test, and deployment pipeline."* ([GitHub Docs](https://docs.github.com/en/actions/get-started/understand-github-actions))

**In plain words:** **CI** means every change is tested automatically as soon as it is pushed. **CD** means every change that passes is built and shipped automatically. GitHub Actions runs these steps for you, on GitHub's machines.

Three words you will use:
- A **workflow**: *"a configurable automated process that will run one or more jobs."* A YAML file in `.github/workflows/`.
- A **job**: *"a set of steps in a workflow that is executed on the same runner."* ([GitHub Docs](https://docs.github.com/en/actions/get-started/understand-github-actions))
- A **runner**: a fresh machine GitHub starts for each job, and deletes afterwards.

You have already seen a workflow at work: the grader that comments on your pull requests is one.

---

## 2. Hello, Actions

```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b first-workflow
```
Create `.github/workflows/hello.yml`:
<!-- test: write .github/workflows/hello.yml -->
```yaml
name: Hello

on: push

jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: echo "Hello from GitHub Actions"
      - run: ls services
```
- `on: push`: run this workflow on every push.
- `runs-on: ubuntu-latest`: run the job on a fresh Ubuntu Linux machine.
- `uses: actions/checkout@v7`: a ready-made step that copies your repo onto the machine. Without it, the machine is empty.
- `run:`: a command, exactly as you would type it in a terminal.

YAML uses **indentation**, with spaces, never tabs, to show what belongs to what. Most workflow errors are wrong indentation.

```
git add .github
git commit -m "Add a first workflow"
git push -u origin first-workflow
```
On GitHub, open the **Actions** tab. Your **Hello** workflow is running. Open it, open the **hello** job, and expand each step: `Hello from GitHub Actions`, then `orders` and `payments`.

<!-- test: actions "hello.yml" "Hello from GitHub Actions" -->
Those commands ran on a machine in GitHub's data centre, not on your laptop.

Open the pull request and merge it.
<!-- test: pr "Add a first workflow" "A first GitHub Actions workflow: says hello and lists the services." -->
<!-- test: merge -->

---

**Next: [Part 2: Tests on every pull request](2-tests-on-every-pull-request.md)**
