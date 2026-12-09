# Part 4: Working with the team

[Week 1](README.md) › Part 4 of 4

Keep files out of Git that don't belong there, then add the shop's products, on your own.

---

## 10. Files that never go into Git

Some files should never be committed:
- **secrets**, such as passwords and API keys. Anything committed to Git stays in its history, even if you delete the file later.
- **generated files**, such as installed packages, which anyone can recreate.

A file called `.gitignore` lists what Git should ignore.

```
git checkout -b add-gitignore
```
Create `.gitignore` at the top of your repo, next to `README.md`:
<!-- test: write .gitignore -->
```text
# Secrets: never commit them
.env

# Python: installed packages and generated files
.venv/
__pycache__/
*.db
```
Lines starting with `#` are comments. You will meet each of these files in the coming weeks.

Commit and push it:
```
git add .gitignore
git commit -m "Add a .gitignore"
git push -u origin add-gitignore
```
Open a pull request with a description, wait for the check, and merge it. Then:
<!-- test: pr "Add a .gitignore" "Keeps secrets (.env) and generated files out of Git." -->
<!-- test: merge -->
```
git checkout main
git pull
```

---

## 11. On your own: the product catalogue

> **From Sarah**
>
> The shop needs its products. The team keeps the catalogue in the engineering handbook, in `data/products.json`. Bring it into your repo, in a `data` folder. And we are launching a new product this week: please add it at the end of the list.
> <!-- test: show -->
> ```json
>   {
>     "id": 13,
>     "sku": "WTR-1L",
>     "name": "Sparkling water 1 L",
>     "category": "Drinks",
>     "price": 110,
>     "currency": "USD",
>     "in_stock": true
>   }
> ```

This time, there are no step-by-step instructions. Use the loop you have learned: branch, change, commit, push, pull request, merge, pull.

Some help:
- `mkdir data` creates the folder. `cp $HOME/gradsfoundry/engineering-handbook/data/products.json data/` copies the file from the handbook.
- Open the file and look at it before you change it. It is **JSON**: a list, in `[ ... ]`, of products, each in `{ ... }`. You will learn more about it in week 3.
- Products are separated by commas: add a comma after the `}` of product 12. There is no comma after the last product.
- In the pull request description, say what you added, and why.

<!-- test: answer week-1/catalogue -->
The check reads the file as JSON. If you made a mistake, such as a missing comma, its message says where.

When this third pull request is merged, you have finished this week. Open your repo on GitHub: the shop has its README and its products.

---

## Week 1 complete

You have set up your tools, started the shop's repo, and used the workflow every engineering team uses: branches, commits, pull requests, automatic checks and merges.

### Interview questions

**What is the difference between Git and GitHub?**
Git is the version control tool on my laptop; it tracks every change. GitHub hosts the shared copy online, and adds pull requests, reviews and automation.

**What is a branch, and why not work on `main` directly?**
A branch is a separate line of work. `main` holds the accepted code, so changes are made on a branch and only merged once they are checked.

**What is a pull request?**
A request to merge a branch into `main`. It is where a change is reviewed and tested before it is accepted.

**What makes a good commit message?**
A short sentence saying what the change does, such as "Fix the order total", so anyone reading the history understands it.

---

**Next week: [Week 2: Your first service](../week-2-your-first-service/README.md)**
