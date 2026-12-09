# Part 3: Pull requests

[Week 1](README.md) › Part 3 of 4

Send your branch to GitHub, open a pull request, and merge it.

---

## 7. Push

**Official docs:** [*Pro Git*: Working with remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)

**What it is:** *"To push means to send your committed changes to a remote repository on GitHub.com."* ([GitHub glossary](https://docs.github.com/en/get-started/learning-about-github/github-glossary))

**In plain words:** your commits stay on your laptop until you push them to GitHub.

```
git push -u origin write-the-readme
```
- `origin` is the name Git gives to your repo on GitHub.
- `-u origin write-the-readme` creates the branch on GitHub and links it to yours. After this first time, `git push` is enough.

---

## 8. Pull requests

**Official docs:** [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)

**What it is:** *"Pull requests are proposals to merge code changes into a project."* ([GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests))

**In plain words:** a pull request says: *"Here is my change. Please check it, and add it to `main`."* It is where changes are reviewed, discussed and tested before they are accepted.

### Open it

1. Open your repo on GitHub, in your browser. A yellow banner says **write-the-readme had recent pushes**. Click **Compare & pull request**.
2. Write a description of your change, in one or two sentences: *"Describes the shop, what it does so far, and who is building it."*
3. Click **Create pull request**.
<!-- test: pr "Describe the shop in the README" "Describes the shop, what it does so far, and who is building it." -->
4. Open the **Files changed** tab. This is what a reviewer sees: every line you added.

### The automatic check

Within a minute or two, a comment appears on your pull request. It comes from the **grader**, which `.github/workflows/grade.yml` asks to check every pull request, the way automated checks run on every pull request at most companies.

<!-- test: show -->
```text
Step 1 of 28: Describe the shop in the README
Week 1 · branch write-the-readme

✅ Ready to merge

This step
- ✅ README.md says what the shop is, and who built it
- ✅ main is protected: changes go in through pull requests
```
The grader knows which step of the handbook this is from the branch name, `write-the-readme`. It checks that the step is complete, and that every earlier step still works. Only then does GitHub let you merge, because you protected `main`.

If something is marked ❌, the comment says what is wrong. Fix it on the same branch, commit, and push: the check runs again by itself.

### Merge it

<!-- test: merge -->

1. Click **Merge pull request**, then **Confirm merge**.
2. Click **Delete branch**. The branch's work is now in `main`, so the branch is no longer needed.
3. Open your repo's main page. Your README is now its front page: the first thing anyone visiting your repo sees.

---

## 9. Pull

`main` on GitHub now has your change. `main` on your laptop does not yet. Switch to it, and bring it up to date:
```
git checkout main
git pull
```
<!-- test: expect "Fast-forward" -->
<!-- test: expect "README.md" -->
**You'll see:** `Fast-forward`, and `README.md` in the list of changed files.

`git pull` downloads the latest changes from GitHub and applies them to your files. Run it every time you start new work, so you always build on the latest code.

You have now completed the loop you will use every day:

**branch → change → commit → push → pull request → merge → pull**

---

**Next: [Part 4: Working with the team](4-working-with-the-team.md)**
