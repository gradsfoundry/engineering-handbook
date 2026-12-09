# Part 1: Python, pip3 and uv

[Week 2](README.md) › Part 1 of 4

Install Python and the tools that manage Python packages.

---

## 1. Python

**Official docs:** [python.org](https://www.python.org/), [The Python tutorial](https://docs.python.org/3/tutorial/)

**What it is:** *"Python is a programming language that lets you work quickly and integrate systems more effectively."* ([python.org](https://www.python.org/))

**In plain words:** the language our services are written in. It is easy to read, and widely used for backend services, automation and data.

First check whether you already have it:
<!-- test: install python -->
```
python --version
```
<!-- test: expect "Python 3." -->
**You'll see:** `Python 3.15.2` (or newer). If you see an error or an older version, install it from [python.org/downloads](https://www.python.org/downloads/). On the first screen of the installer, tick **Add python.exe to PATH**, then click **Install Now**. Close VS Code completely and open it again, and run `python --version` again.

If `python` opens the Microsoft Store instead, the PATH box was not ticked. Run the installer again, choose **Uninstall**, then install again with the box ticked.

---

## 2. Packages and pip3

**Official docs:** [pip](https://pip.pypa.io/en/stable/)

**What it is:** *"Pip is the package installer for Python."* ([pip](https://pip.pypa.io/en/stable/))

**In plain words:** a **package** is code someone else wrote that you can use in your own, such as a web framework. pip downloads and installs packages from the Python Package Index (PyPI). It comes with Python. The command is `pip3` (or `pip`): the `3` makes clear it is the one for Python 3.

```
pip3 --version
```
<!-- test: expect "pip " -->
**You'll see:** `pip 26.3 from ... (python 3.15)`.

See which packages are installed:
```
pip3 list
```
**You'll see** a short list, because Python has only just been installed.

---

## 3. uv

**Official docs:** [uv](https://docs.astral.sh/uv/)

**What it is:** *"An extremely fast Python package and project manager, written in Rust."* ([uv](https://docs.astral.sh/uv/))

**In plain words:** uv does what pip does, much faster, and more. For each project, it keeps the packages in a separate folder (`.venv`), so projects don't affect each other, and it records the **exact** versions used, so everyone on the team, and every server, gets the same ones.

Install uv, with pip3:
```
pip3 install uv
```
```
uv --version
```
<!-- test: expect "uv " -->
**You'll see:** `uv 0.13.13` (or newer).

### pip3 or uv?

You will meet both at work. This is how they compare:

| | pip3 | uv |
|---|---|---|
| Installs packages | yes | yes, much faster |
| Keeps each project's packages separate | only if you set up a virtual environment yourself | yes, automatically (`.venv`) |
| Records the project's packages | in `requirements.txt`, if you write it | in `pyproject.toml`, automatically |
| Records exact versions | only with extra steps | yes, in `uv.lock` |

In this team we use **uv** for projects. You used **pip3** to install uv itself, and you will still see it in older projects and many tutorials.

---

**Next: [Part 2: The health check](2-the-health-check.md)**
