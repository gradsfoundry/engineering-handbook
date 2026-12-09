# Cloud-Native Grocery Shop: Engineering Handbook

*From [Grads Foundry](https://gradsfoundry.io)*

In eight weeks you build an online grocery shop and run it in the cloud, the way engineering teams do: in small pull requests, with tests, containers, a CI/CD pipeline, observability, secure sign-in, and AWS.

You finish with what most freshers don't have: a working system, in your own GitHub repo, that you built, broke, fixed and shipped. When an interviewer asks *"Tell me about something you have built"*, this is your answer.

## Your journey

| Week | Focus | What you will have at the end |
|---|---|---|
| 1 | [Git and GitHub](weeks/week-1-git-and-github/README.md) | The shop's repo started: its README and its products, through your first pull requests |
| 2 | [Your first service](weeks/week-2-your-first-service/README.md) | A Python service with a health check, and tests |
| 3 | [Orders and payments](weeks/week-3-orders-and-payments/README.md) | Customers can order; orders are charged and saved in a database |
| 4 | [Containers](weeks/week-4-containers/README.md) | The whole shop starts with one command, in containers |
| 5 | [CI/CD](weeks/week-5-ci-cd/README.md) | Every change tested automatically; every merge built and stored as an image |
| 6 | [Observability](weeks/week-6-observability/README.md) | A dashboard with metrics and logs, and an alert that warns you |
| 7 | [Security](weeks/week-7-security/README.md) | Customers sign in through a web shop and see only their own orders; services use short-lived credentials, not stored keys |
| 8 | [Cloud: networking and AWS](weeks/week-8-cloud/README.md) | The shop live on AWS over HTTPS, built with Terraform, deployed by your pipeline with no stored keys |

Plan for about **12 hours a week**, at your own pace.

## Your team

| Name | Role |
|---|---|
| Sarah | Team lead. Sets the work each week. |
| Arun | Teammate. Owns the payments service. |
| You | Engineer on the shop's engineering team. |

## How you work here

- **Two repos.** This engineering handbook says what to do each week, and holds the files the team hands over: you read it and copy from it. Your own repo, `cloud-native-grocery-shop`, in your GitHub account, is where you build the shop. It is public, so you can share it with employers.
- **Every change goes in through a pull request**, on the branch the handbook names, such as `add-health-check`. Nobody pushes straight to `main`.
- **Every pull request is checked automatically.** The grader checks that your change works, and that everything you built before still works. When it does, you merge. When something is missing or broken, the comment on the pull request says exactly what; fix it on the same branch, and push again.
- **When every change in the handbook is merged**, your shop is complete.

**When you are stuck,** copy the exact error message into a search engine or an AI assistant, and read the official docs linked at the top of each step. That is what engineers do first, every day.

## Before you start: check your laptop

From week 4 you run the whole shop in containers, with **Docker Desktop**. Some laptops cannot run it. Check yours now, not in week 4.

**What you need** (from Docker's [system requirements](https://docs.docker.com/desktop/setup/install/windows-install/#system-requirements)):
- 64-bit Windows 10 (version 22H2) or Windows 11 (version 23H2 or later)
- *"8GB system RAM"*
- *"Enable hardware virtualization in BIOS/UEFI."*
- About 20 GB of free disk space, for the images you will download

**The check** (about 30 minutes):
<!-- test: install docker -->
1. Already have Docker Desktop? Skip to step 2. Otherwise, install [Docker Desktop for Windows](https://docs.docker.com/desktop/setup/install/windows-install/) with the default options. Restart if asked.
2. Open Docker Desktop, and wait until it shows **Engine running**.
3. Open a terminal (search for **PowerShell** in the Start menu), and run:
   ```
   docker run hello-world
   ```
   **You'll see:** `Hello from Docker!`. Your laptop is ready.

**If it does not start:**
- An error that mentions **virtualization**, or `HCS_E_HYPERV_NOT_INSTALLED`: virtualisation is turned off in your laptop's BIOS. Docker's [troubleshooting guide](https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/topics/#docker-desktop-fails-due-to-virtualization-not-working) explains how to check it. The setting is *"typically ... called `Virtualization Technology (VTx)` or something similar"*. How to open the BIOS depends on the laptop's maker: search for your laptop model and "enable virtualization".
- An error that mentions **WSL**: open PowerShell as administrator (right-click it in the Start menu, **Run as administrator**), run `wsl --update`, restart, and try again.
- A college or office laptop may block both. Ask whoever manages it, or use your own laptop.

Do not start week 1 until `hello-world` runs.

## Stuck, or found a mistake?

- **A mistake, or a step that does not work as written:** [open an issue](https://github.com/gradsfoundry/engineering-handbook/issues) with the page, the command you ran and what you saw.
- **Anything else, or feedback:** email [admin.gradsfoundry@gmail.com](mailto:admin.gradsfoundry@gmail.com).

---

**Start here: [Week 1: Git and GitHub](weeks/week-1-git-and-github/README.md)**
