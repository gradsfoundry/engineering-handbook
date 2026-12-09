# Part 1: Your tools

[Week 1](README.md) › Part 1 of 4

Install the tools you will use every day, get the handbook, and create your repo.

---

## 1. VS Code and the terminal

**Official docs:** [Getting started with VS Code](https://code.visualstudio.com/docs/getstarted/getting-started), [Terminal basics](https://code.visualstudio.com/docs/terminal/basics)

**What it is:** *"Visual Studio Code is a code editor for any language."* ([VS Code docs](https://code.visualstudio.com/docs/getstarted/what-is-vscode))

**In plain words:** the app where you write code. It also has a built-in **terminal**: a panel where you type commands and the computer replies.

<!-- test: install code -->
Already have VS Code? Skip the install. Otherwise, install it from [code.visualstudio.com](https://code.visualstudio.com/). Open it, then open the terminal with **Terminal → New Terminal**.

Every grey box in this handbook is a command to type in that terminal, followed by **Enter**. Try one:
```
pwd
```
**You'll see** the folder you are in, for example `C:\Users\Alex`. `pwd` means *print working directory*.

---

## 2. GitHub

**Official docs:** [About GitHub and Git](https://docs.github.com/en/get-started/start-your-journey/about-github-and-git)

**What it is:** *"GitHub is a platform that supports your entire software development process, from planning work to deploying and operating software."* ([GitHub Docs](https://docs.github.com/en/get-started/start-your-journey/about-github-and-git))

**In plain words:** where your team's code lives online, and where changes are proposed, checked and accepted. Your GitHub profile is also your public record as an engineer.

Sign up at [github.com/signup](https://github.com/signup) with your **personal** email address, not your college one: you will keep this account for your whole career. Choose a professional username, such as your first and last name.

---

## 3. Git

**Official docs:** [*Pro Git*](https://git-scm.com/book/en/v2), the official Git book

**What it is:** *"Git is a version control system that tracks changes to files."* ([GitHub Docs](https://docs.github.com/en/get-started/start-your-journey/about-github-and-git))

**In plain words:** Git keeps every version of your code on your laptop, so you can see what changed, when, and go back. GitHub keeps a shared copy online.

First check whether you already have it:
<!-- test: install git -->
```
git --version
```
<!-- test: expect "git version" -->
**You'll see:** `git version 2.56.1.windows.2` (or newer). If you see an error instead, install Git from [git-scm.com/downloads](https://git-scm.com/downloads), with the default options. Then close VS Code completely and open it again, so the terminal finds Git, and run `git --version` again.

Tell Git who you are. It records this on every change you save:
```
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --global init.defaultBranch main
```
Replace `Your Name` with your name, and `your-email@example.com` with the email address of your GitHub account. The last line names the first branch of every new repo `main`, as GitHub does.

---

## 4. Your repo

**Official docs:** [About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)

**What it is:** a repository is *"a place where you can store your code, your files, and each file's revision history."* ([GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories))

**In plain words:** a project folder, together with its full history. You will have two on your laptop:
- **The engineering handbook**: this handbook, and the files the team shares with you, such as the product catalogue and teammates' code. You read it and copy from it; you never change it.
- **Your repo**, `cloud-native-grocery-shop`, in your own GitHub account: the shop you build, from an empty folder to a working system. It is public, so employers can see it.

### Sign in from the terminal

The **GitHub CLI** (`gh`) is GitHub's command-line tool. You will use it to sign your laptop in to GitHub, and to create your repo.

Check whether you already have it with `gh --version`. If you see an error, install it from [cli.github.com](https://cli.github.com/), then close and reopen VS Code.
<!-- test: install gh -->
<!-- test: run "gh --version" -->
<!-- test: instead "gh auth setup-git" "signs in through a browser; this test signs in with the token in .env" -->
```
gh auth login
```
Choose **GitHub.com**, then **HTTPS**, then **Yes**, then **Login with a web browser**, and follow the steps in the browser.
```
gh auth status
```
<!-- test: expect "Logged in to github.com" -->
**You'll see:** `Logged in to github.com account your-username`, with your GitHub username.

### Make a folder for your work

Engineers keep their projects together in one folder. Make yours, and move into it:
```
mkdir $HOME/gradsfoundry
cd $HOME/gradsfoundry
```
- `$HOME` is your home folder, such as `C:\Users\alex`. Your work folder is `$HOME/gradsfoundry`.
- `mkdir` makes a folder, and `cd` moves into it.

Everything goes in this folder: the handbook, and your own repo.

### Get the handbook

**Cloning** downloads a repo, with its whole history, to your laptop.
```
git clone https://github.com/gradsfoundry/engineering-handbook
```
`git clone` downloads the handbook into a new folder, `$HOME/gradsfoundry/engineering-handbook`.

The team improves the handbook from time to time. At the start of each week, bring your copy up to date with `git -C $HOME/gradsfoundry/engineering-handbook pull`.

### Create your repo

```
gh repo create cloud-native-grocery-shop --public --clone
cd cloud-native-grocery-shop
```
- `gh repo create` creates a repo in your GitHub account. `--public` lets anyone see it, and `--clone` also downloads it to your laptop, to `$HOME/gradsfoundry/cloud-native-grocery-shop`.
- `cd` moves into it. It is empty for now.

Your work folder now holds two repos:
<!-- test: show -->
```text
gradsfoundry
├── engineering-handbook          the handbook: you read it and copy from it
└── cloud-native-grocery-shop     your repo: you build the shop here
```

The team has already started the shop: a README, the product catalogue, and the file that checks your work. Copy them in:
```
Copy-Item -Recurse -Force $HOME/gradsfoundry/engineering-handbook/starter/* .
```
- `Copy-Item` copies files. The `.` at the end means "here", the folder you are in: your repo.
- `-Recurse` copies folders too, and `-Force` includes the `.github` folder.

You get three things:
- `README.md`: the shop's front page, saying what it is.
- `data/products.json`: the shop's catalogue, 12 products.
- `.github/workflows/grade.yml`: it asks the **grader** to check every pull request you open.

Save this first version of your repo, and send it to GitHub. Part 2 explains these commands:
```
git add .
git commit -m "Start the shop"
git push -u origin main
```
<!-- test: repo -->

### Protect main

At work, nobody changes `main` directly. Every change goes in through a pull request, and is merged only when its checks pass. Teams switch this on for every repo, with **branch protection**. Switch it on for yours:
```
gh api --method PUT "repos/{owner}/{repo}/branches/main/protection" --input $HOME/gradsfoundry/engineering-handbook/setup/protect-main.json
```
This sends the team's standard settings, from the handbook's `setup/protect-main.json`, to GitHub. `gh` fills in `{owner}` and `{repo}` for the repo you are in. From now on, on your repo:
- **Nobody can push to `main`, not even you.** Every change goes in through a pull request.
- **A pull request can be merged only when the grader's check passes.** That check is called `grade / checks`.

To see the rule, open your repo on GitHub, then **Settings** › **Branches**. Under **Branch protection rules**, `main` is listed.

Now open your repo in VS Code:
```
code .
ls
```
<!-- test: expect "README.md" -->
**You'll see** `data` and `README.md`. (The `.github` folder is there too.) Everything else in this repo, you will build.

Open a terminal in the new VS Code window, and work there from now on. Take a few minutes to look around, as you would on your first day in any team: click `README.md`, then `data/products.json`. You don't need to change anything yet.

---

**Next: [Part 2: Your first commit](2-your-first-commit.md)**
