# Part 2: Your first commit

[Week 1](README.md) › Part 2 of 4

Make a branch, write the shop's README, and save the change in Git.

---

> **From Sarah**
>
> Every project starts with its README: the front page of the repo, and the first thing anyone reads. Tell people what the shop is, and who is building it.

## 5. Branches

**Official docs:** [*Pro Git*: Branches in a nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)

**What it is:** *"A branch is a parallel version of a repository. It is contained within the repository, but does not affect the primary or main branch allowing you to work freely without disrupting the "live" version."* ([GitHub glossary](https://docs.github.com/en/get-started/learning-about-github/github-glossary))

**In plain words:** `main` holds the team's accepted code. You never change it directly. Instead, you create a branch, make your change there, and ask for it to be added to `main`. In this team, as in most companies, GitHub does not allow anyone to push to `main`.

Create a branch for your first change:
```
git checkout -b write-the-readme
```
<!-- test: expect "Switched to a new branch 'write-the-readme'" -->
**You'll see:** `Switched to a new branch 'write-the-readme'`. The bottom-left corner of VS Code now shows `write-the-readme`.

---

## 6. Commits

**Official docs:** [*Pro Git*: Recording changes](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)

**What it is:** *"A commit, or "revision", is an individual change to a file (or set of files)."* ([GitHub glossary](https://docs.github.com/en/get-started/learning-about-github/github-glossary))

**In plain words:** a saved snapshot of your work, with a short message that says what changed. Saving a file in VS Code is not enough; the change is only in Git's history once you commit it.

Open `README.md` in VS Code, and replace its one line with a description of the shop. Use this outline, in your own words, and put your name under **Built by**:
<!-- test: write README.md -->
```text
# Grocery shop

The backend of an online grocery shop. Customers browse products, place orders and pay for them.

## What it does

- Products: the shop's catalogue
- Orders and payments: coming soon

## Built by

Your Name, with [Grads Foundry](https://gradsfoundry.io)
```
Save it with **Ctrl+S**. `.md` files use **Markdown**, a simple way to format text: `#` makes a heading, `##` a smaller one, and `-` a list item. GitHub shows them formatted.

Ask Git what has changed:
```
git status
```
**You'll see:**
```text
Changes not staged for commit:
        modified:   README.md
```
Git has noticed that the file changed, but the change is not saved in its history yet.

Choose the file for your next commit:
```
git add README.md
```
Commit it, with a message:
```
git commit -m "Describe the shop in the README"
```
<!-- test: expect "1 file changed" -->
**You'll see:** `1 file changed`, with the number of lines added and removed.

See your history:
```
git log --oneline
```
**You'll see** your commit at the top, and the commit that created the repo below it.

### A good commit message

A commit message tells your team what the change does, in a few words: *"Describe the shop in the README"*, *"Fix the order total"*, *"Add a health check"*. Avoid messages such as *"update"*, *"changes"* or *"final"*. In a year, nobody will know what they meant.

### See exactly what changed

Add a section to the end of `README.md`, listing what the shop is built with so far. You will add to it every week:
<!-- test: append README.md -->
```text
## Built with

- Git and GitHub
```
Save it. Then:
```
git diff
```
<!-- test: expect "+## Built with" -->
**You'll see** your new lines, each marked with `+`. `git diff` shows the exact lines you changed but have not yet committed. (If the output fills the screen, press **q** to leave.)

Commit it:
```
git add README.md
git commit -m "List what the shop is built with"
```

---

**Next: [Part 3: Pull requests](3-pull-requests.md)**
