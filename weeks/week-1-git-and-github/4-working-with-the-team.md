# Part 4: Working with the team

[Week 1](README.md) › Part 4 of 4

Two more tickets: keep secrets out of Git, then add yourself to the team.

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
Then, as in Part 3:
1. On GitHub, click **Compare & pull request**. In the description, paste: *"Keeps secrets (.env) and generated files out of Git."* Click **Create pull request**.
2. Wait for the grader's comment: **Ready to merge**.
3. Click **Merge pull request**, **Confirm merge**, then **Delete branch**.
<!-- test: pr "Add a .gitignore" "Keeps secrets (.env) and generated files out of Git." -->
<!-- test: merge -->

Back on your laptop, bring `main` up to date:
```
git checkout main
git pull
```

---

## 11. Add yourself to the team

> **From Sarah**
>
> Last ticket of the week: put your name on the shop. Everyone who joins adds themselves in their first week.

It is a small, safe change, and it goes through the same workflow as every other change.

```
git checkout -b add-yourself
```
Open `README.md`. Under **Built by**, it says `Your Name`. Replace those two words with your own name, and leave the rest of the line as it is:
<!-- test: replace README.md "with [Grads Foundry]" -->
```text
Your Name, with [Grads Foundry](https://gradsfoundry.io)
```
Save it. Check the change, then commit and push it:
```
git diff
git add README.md
git commit -m "Add myself to the team"
git push -u origin add-yourself
```
Open the pull request, with the description *"Adds my name to the README."*, wait for **Ready to merge**, and merge it:
<!-- test: pr "Add myself to the team" "Adds my name to the README." -->
<!-- test: merge -->
```
git checkout main
git pull
```
Open your repo on GitHub. Its front page now shows the shop, and your name under **Built by**: the first thing anyone visiting your repo sees.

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
