# Part 1: Docker and your first image

[Week 4](README.md) › Part 1 of 4

Check Docker, understand images and containers, and write a Dockerfile for orders.

---

## 1. Docker

**Official docs:** [What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/), [Docker Desktop](https://docs.docker.com/desktop/)

**What it is:** *"Docker Desktop is a one-click-install application for your Mac, Linux, or Windows environment that lets you build, share, and run containerized applications and microservices."* ([Docker Docs](https://docs.docker.com/desktop/)) *"An image is a package of everything a container needs to start"* and *"A container is an ordinary process on your computer, such as a Node.js server, that runs in isolation."* ([Docker Docs](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/))

**In plain words:** an **image** packs your service with everything it needs: the operating system files, Python, the packages and your code. A **container** is an image, running. Because the image contains everything, the container runs the same way on any machine with Docker.

You installed Docker Desktop before week 1 (see [Before you start](../../README.md#before-you-start-check-your-laptop)). It uses **WSL 2**, the Windows Subsystem for Linux, to run Linux containers on Windows. Open Docker Desktop, and wait until it shows **Engine running**. Then run the check again:
```
docker run hello-world
```
<!-- test: expect "Hello from Docker!" -->
**You'll see:** `Hello from Docker!`. Docker downloaded a tiny image and ran it as a container.

If Docker Desktop stopped working since then, usually after a Windows update, open PowerShell as administrator and run `wsl --update`, then restart. For other errors, see Docker's [troubleshooting guide](https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/topics/).

```
docker images
docker ps -a
```
- `docker images` lists the images on your laptop: `hello-world` is there.
- `docker ps -a` lists containers, including stopped ones. The hello-world container ran, printed its message, and stopped.

---

## 2. A Dockerfile for orders

**Official docs:** [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)

**What it is:** *"A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image."* ([Docker Docs](https://docs.docker.com/reference/dockerfile/))

**In plain words:** the recipe for an image: which base to start from, what to install, which files to copy in, and how to start the service.

Go to the top of your repo (`~` is your home folder), and start a branch:
```
cd $HOME/gradsfoundry/cloud-native-grocery-shop
git -C $HOME/gradsfoundry/engineering-handbook pull
git checkout main
git pull
git checkout -b add-dockerfiles
```
Create `services/orders/Dockerfile`:
<!-- test: write services/orders/Dockerfile -->
```dockerfile
FROM python:3.15-slim
WORKDIR /app
RUN pip3 install uv
COPY pyproject.toml uv.lock ./
RUN uv sync --no-dev --locked
COPY main.py ./
ENV PYTHONUNBUFFERED=1
EXPOSE 8000
CMD ["uv", "run", "--no-dev", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```
Line by line:
- `FROM python:3.15-slim`: start from an official image with Python 3.15 on a small Linux system.
- `WORKDIR /app`: work in the folder `/app` inside the image.
- `RUN pip3 install uv`: run a command while building the image.
- `COPY pyproject.toml uv.lock ./` then `RUN uv sync --no-dev --locked`: install exactly the versions in `uv.lock`, without the test packages. The package files are copied **before** your code, so changing your code does not reinstall the packages: Docker reuses that step, and builds stay fast.
- `COPY main.py ./`: copy your code in.
- `ENV PYTHONUNBUFFERED=1`: print log lines immediately.
- `EXPOSE 8000`: document that the service listens on port 8000.
- `CMD [...]`: the command that starts the service. `--host 0.0.0.0` accepts requests from outside the container; the default, `127.0.0.1`, would accept requests from inside the container only.

Create `services/payments/Dockerfile`: the same file, with `8001` instead of `8000` in the last two lines.
<!-- test: copy services/orders/Dockerfile services/payments/Dockerfile -->
<!-- test: edit services/payments/Dockerfile "EXPOSE 8000" => "EXPOSE 8001" -->
<!-- test: edit services/payments/Dockerfile "\"8000\"]" => "\"8001\"]" -->

Some files should not be copied into an image: your `.env` with secrets, the `.venv` folder, the local database. A `.dockerignore` file works like `.gitignore`. Create `services/orders/.dockerignore`, and the same in `services/payments/`:
<!-- test: write services/orders/.dockerignore -->
```text
.env
.venv/
__pycache__/
*.db
```

---

<!-- test: copy services/orders/.dockerignore services/payments/.dockerignore -->
## 3. Build the image

From the top of your repo:
```
docker build -t orders services/orders
```
- `-t orders` gives the image the name `orders`.
- `services/orders` is the folder with the Dockerfile and the files to copy.

**You'll see** each step of the Dockerfile run. The first build takes a minute; later builds reuse the steps that have not changed.
```
docker build -t payments services/payments
docker images
```
<!-- test: expect "orders" -->
<!-- test: expect "payments" -->
**You'll see** `orders` and `payments` in the list.

---

**Next: [Part 2: Run, tag and push](2-run-tag-and-push.md)**
