# Week 1: Git and GitHub

> **From Sarah, team lead**
>
> Welcome to the team. Before you write any code, let's set you up the way every engineer here works. This week, every step is written out for you: just follow along. Every change we make goes through Git and a pull request: it keeps a history of everything, and it lets the team check a change before it goes in. By the end of the week, I'd like to see your first pull requests merged.

## What you will have by the end

- VS Code, Git and the GitHub CLI on your laptop
- Your repo on your laptop, with the shop the team has started: its README and product catalogue
- Your first three tickets, each made through a pull request, checked automatically and merged into `main`: a new product, a `.gitignore`, and your name on the shop

## The plan

| Day | Part |
|---|---|
| 1 | [Part 1: Your tools](1-your-tools.md) |
| 2 | [Part 2: Your first commit](2-your-first-commit.md) |
| 3 | [Part 3: Pull requests](3-pull-requests.md) |
| 4–5 | [Part 4: Working with the team](4-working-with-the-team.md) |

## How your work is checked

Each pull request is one step, named by its branch. The grader checks that step, and every earlier step, and you can merge when they all pass. This week, it checks that:
- `main` is protected, so changes go in through pull requests
- `data/products.json` is valid JSON, with the 13 products, including the new sparkling water
- `.gitignore` keeps `.env` out of Git
- `README.md` has your name under **Built by**

## Interview questions you can answer after this week

- What is the difference between Git and GitHub?
- What is a branch, and why not work on `main` directly?
- What is a pull request, and why do teams use them?
- What makes a good commit message?

---

**Start: [Part 1: Your tools](1-your-tools.md)**
