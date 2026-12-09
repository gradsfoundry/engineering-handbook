# Part 2: Your first commit

[Week 1](README.md) › Part 2 of 4

Take your first ticket: add a new product to the shop's catalogue, on a branch, and save the change in Git.

---

> **From Sarah**
>
> Your first ticket. We're launching sparkling water this week: please add it to the catalogue, `data/products.json`. It's a small change, which makes it a good one to learn the team's workflow on.

At work, your first tasks are small changes to code the team already has. That is exactly what this is. Every step is below: follow them in order.

## 5. Branches

**Official docs:** [*Pro Git*: Branches in a nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)

**What it is:** *"A branch is a parallel version of a repository. It is contained within the repository, but does not affect the primary or main branch allowing you to work freely without disrupting the "live" version."* ([GitHub glossary](https://docs.github.com/en/get-started/learning-about-github/github-glossary))

**In plain words:** `main` holds the team's accepted code. You never change it directly. Instead, you create a branch, make your change there, and ask for it to be added to `main`. In this team, as in most companies, GitHub does not allow anyone to push to `main`.

Create a branch for your ticket:
```
git checkout -b add-sparkling-water
```
<!-- test: expect "Switched to a new branch 'add-sparkling-water'" -->
**You'll see:** `Switched to a new branch 'add-sparkling-water'`. The bottom-left corner of VS Code now shows `add-sparkling-water`.

---

## 6. Commits

**Official docs:** [*Pro Git*: Recording changes](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)

**What it is:** *"A commit, or "revision", is an individual change to a file (or set of files)."* ([GitHub glossary](https://docs.github.com/en/get-started/learning-about-github/github-glossary))

**In plain words:** a saved snapshot of your work, with a short message that says what changed. Saving a file in VS Code is not enough; the change is only in Git's history once you commit it.

### Make the change

Open `data/products.json` in VS Code. It is a list of products, written in **JSON**: the list is inside `[ ]`, and each product is inside `{ }`. Products are separated by commas. You will learn more about JSON in week 3.

Scroll to the end of the file. The last two lines close product 12, then the list:
<!-- test: show -->
```text
  }
]
```
Select those two lines, and replace them with these. Copy them exactly:
<!-- test: edit data/products.json "  }\n]" => "  },\n  {\n    \"id\": 13,\n    \"sku\": \"WTR-1L\",\n    \"name\": \"Sparkling water 1 L\",\n    \"category\": \"Drinks\",\n    \"price\": 110,\n    \"currency\": \"USD\",\n    \"in_stock\": true\n  }\n]" -->
<!-- test: show -->
```text
  },
  {
    "id": 13,
    "sku": "WTR-1L",
    "name": "Sparkling water 1 L",
    "category": "Drinks",
    "price": 110,
    "currency": "USD",
    "in_stock": true
  }
]
```
The first line now ends with a comma, `},`: it separates product 12 from your new product 13. Save the file with **Ctrl+S**.

### See what changed

Ask Git what has changed:
```
git status
```
**You'll see:**
```text
Changes not staged for commit:
        modified:   data/products.json
```
Git has noticed that the file changed, but the change is not saved in its history yet.

See the exact lines you changed:
```
git diff
```
<!-- test: expect "Sparkling water 1 L" -->
**You'll see** your new lines, each marked with `+`, and the old `}` marked with `-`, because it became `},`. Check it before you commit. (If the output fills the screen, press **q** to leave.)

### Commit it

Choose the file for your next commit:
```
git add data/products.json
```
Commit it, with a message:
```
git commit -m "Add sparkling water to the catalogue"
```
<!-- test: expect "1 file changed" -->
**You'll see:** `1 file changed`, with the number of lines added and removed.

See your history:
```
git log --oneline
```
**You'll see** your commit at the top, and `Start the shop` below it.

### A good commit message

A commit message tells your team what the change does, in a few words: *"Add sparkling water to the catalogue"*, *"Fix the order total"*, *"Add a health check"*. Avoid messages such as *"update"*, *"changes"* or *"final"*. In a year, nobody will know what they meant.

---

**Next: [Part 3: Pull requests](3-pull-requests.md)**
