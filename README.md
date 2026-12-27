<h1 align="center">🐳 Docker Image Optimization, Tagging &amp; Rollback</h1>
<h3 align="center">Jhansi Bukke · DevOps Engineer</h3>
<p align="center">
<a href="https://hub.docker.com/r/jhansi977/flask-api"><img src="https://img.shields.io/badge/Docker_Hub-jhansi977%2Fflask--api-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Hub"></a>
<img src="https://img.shields.io/badge/Image_size-1.72GB_%E2%86%92_190MB-16a34a?style=for-the-badge" alt="Image size">
<img src="https://img.shields.io/badge/Rollback-v2_%E2%86%92_v1-db2777?style=for-the-badge" alt="Rollback">
</p>

<p align="center"><img src="docs/architecture.svg" alt="Animated project flow: code, multi-stage build, Docker Hub, deploy v1, v2 fails, rollback" width="100%"></p>

**This project takes a small Python Flask API through a real release cycle with Docker. I shrink the image, give every release a version tag, publish it to Docker Hub, release a broken version on purpose, find the fault from the logs, and roll back to the last good version.**

## 📋 Table of Contents

- [🎯 Overview](#-overview)
- [📚 Prerequisites](#-prerequisites)
- [🗂 Project structure](#-project-structure)
- [📘 Theory in simple words](#-theory-in-simple-words)
- [🔁 Project flow](#-project-flow)
- [🧱 Build it step by step](#-build-it-step-by-step)
- [📦 Practical A: two containers from one image](#-practical-a-two-containers-from-one-image)
- [⚙️ Practical B: CMD vs ENTRYPOINT and COPY vs ADD](#-practical-b-cmd-vs-entrypoint-and-copy-vs-add)
- [🛠 Troubleshooting guide](#-troubleshooting-guide)
- [🔒 Best practices I followed](#-best-practices-i-followed)
- [🏁 Results](#-results)
- [🛠 Author & Community](#-author--community)

---
<p align="center"><img src="docs/banners/goal.svg" alt="Goal and Purpose" width="100%"></p>

## 🎯 Overview

I took a small Python Flask API and ran it through a release cycle the way a DevOps engineer would. Each goal below is something I did and proved with a screenshot.

| Goal | Why it matters in real work |
|---|---|
| Make the image small | Faster push and pull, less storage, fewer packages that can carry security issues |
| Version every release | Anyone can tell which code is inside an image |
| Break a release on purpose | Practise finding the fault from logs, not from guesses |
| Roll back quickly | Users get a working app again before the bug is fixed |

### Key Features

- **Image optimization:** 1.72 GB → 190 MB with a slim base image and a multi-stage build
- **Version tagging:** every release has a version tag (`v1`, `v2`) and a Git commit tag
- **Registry:** five tags published to Docker Hub
- **Failure handling:** a broken `v2` found from container logs
- **Fast recovery:** rollback to `v1` with no rebuild
- **Extra practice:** two containers from one image, `docker exec`, CMD vs ENTRYPOINT, COPY vs ADD

### Project at a Glance

| Project | Tools & Technologies | Description |
|---|---|---|
| **Docker image optimization, tagging and rollback** | Docker, Docker Hub, Python Flask, Git, GitHub, Ubuntu (WSL), VS Code, Jira | Build small images, tag and publish releases, simulate a failed release and roll back |

### Agenda

- Check the tools and set up accounts
- Get the sample app into my own repository
- Write three Dockerfiles and compare the image sizes
- Tag the image and push it to Docker Hub
- Deploy `v1`, release a broken `v2`, find the cause in the logs
- Roll back to `v1`, fix the code and publish everything on GitHub
- Practice: two containers from one image, `docker exec`, CMD vs ENTRYPOINT, COPY vs ADD

---

## 📚 Prerequisites

### Technical Requirements

- **Ubuntu on WSL** with a bash terminal
- **Docker** (I used 29.9.3)
- **Git** (I used 2.53.0)
- **VS Code** to edit the files
- Basic knowledge of the Linux command line

### Accounts and Access

- **Docker Hub** account, with an access token (read and write)
- **GitHub** account, with an empty repository and a token (`repo` permission)
- **Jira** to track the work as tickets

> [!IMPORTANT]
> Tokens are used as the password when I log in to Docker Hub and when I push to GitHub. They are never saved in the repository, the README or the screenshots.

## 🗂 Project structure

```text
docker-optimize-rollback/
├── backend/
│   ├── app.py                  # Flask API, port 5000
│   ├── Dockerfile              # Optimized: python:3.10-slim
│   ├── Dockerfile.single       # Before: full image + extra tools
│   ├── Dockerfile.multistage   # Build stage + small runtime stage
│   ├── Dockerfile.entrypoint   # CMD vs ENTRYPOINT practical
│   └── .dockerignore
├── labs/
│   └── copy-add/               # COPY vs ADD practical
│       ├── Dockerfile
│       ├── app.py
│       └── app.tar.gz
├── docs/                       # Architecture, banners, screenshots, notes
├── Frontend/ and other files   # Trainer's class files, not part of this project
└── README.md
```

| File | What it is for |
|---|---|
| `backend/app.py` | The Flask API. It answers `Hello from Backend API` on port 5000 |
| `backend/Dockerfile.single` | The heavy "before" image |
| `backend/Dockerfile` | The optimized image on a slim base |
| `backend/Dockerfile.multistage` | The image used for every release (`v1`, `v2`) |
| `backend/.dockerignore` | Keeps files such as `.git` and `.env` out of the build |
| `backend/Dockerfile.entrypoint` | Used to test ENTRYPOINT and CMD together |
| `labs/copy-add/` | Used to compare COPY and ADD |

---
<p align="center"><img src="docs/banners/theory.svg" alt="Theory" width="100%"></p>

## 📘 Theory in simple words

**Docker packs an application with everything it needs into an image. A container is a running copy of that image. The same image runs the same way on any machine that has Docker.**

| Term | Meaning |
|---|---|
| **Dockerfile** | The recipe to build an image |
| **Image** | The packed app with everything it needs |
| **Container** | A running copy of an image |
| **Base image** | The starting layer. `slim` carries far fewer tools than the full image |
| **Multi-stage build** | One stage installs, a second clean stage keeps only what is needed to run |
| **`.dockerignore`** | Files Docker must not send into the build |
| **Tag** | A name on an image, such as `v1`, `latest` or a Git commit ID |
| **Registry** | The store for images. Here it is Docker Hub |
| **Port mapping** | `-p host:container` connects your machine to the app inside |
| **Rollback** | Run the last good tag again. No rebuild |

### Docker Workflow

1. **Write a Dockerfile:** describe the environment the app needs
2. **Build the image:** Docker follows the recipe
3. **Test locally:** run a container and check it answers
4. **Push to a registry:** store the image on Docker Hub
5. **Deploy:** run a container from the tag in the registry

### What I Applied

- A slim base image instead of the full one
- A multi-stage build, so build tools do not stay in the final image
- Only the needed file copied into the image
- A `.dockerignore` file
- A version tag and a Git commit tag on every release

---
<p align="center"><img src="docs/banners/flow.svg" alt="Project Flow" width="100%"></p>

## 🔁 Project flow

```mermaid
flowchart LR
    A["👩‍💻 Code<br/>Flask + Git"] --> B["🏗️ Build<br/>multi-stage"]
    B --> C["🏷️ Tag<br/>v1 · latest · SHA"]
    C --> D["☁️ Docker Hub"]
    D --> E["🚀 Deploy v1"]
    E --> F["⚠️ Release v2<br/>wrong port"]
    F --> G["🔍 docker logs"]
    G --> H["⏪ Roll back to v1"]
    H --> I["🛠️ Fix code<br/>commit + push"]
    classDef p fill:#7c3aed,color:#fff,stroke:#fff
    classDef b fill:#0369a1,color:#fff,stroke:#fff
    classDef g fill:#15803d,color:#fff,stroke:#fff
    classDef r fill:#b91c1c,color:#fff,stroke:#fff
    class A,B,C p
    class D,G b
    class E,H,I g
    class F r
```

**Tools:** Docker · Docker Hub · Git · GitHub · Ubuntu (WSL) · VS Code · Jira

---
<p align="center"><img src="docs/banners/steps.svg" alt="Build It Step by Step" width="100%"></p>

## 🧱 Build it step by step

Yellow boxes mark my commands and results. Red boxes mark errors.

### Step 1 · Check the tools

* Check the Docker version
* Check the Git version
* Run a test container

_If Docker or Git is broken, every later step fails in a confusing way. It is better to find that out first. Let's check both versions:_

```bash
docker --version
git --version
```

**Output:**

<p align="center"><img src="docs/screenshots/step1-tool-versions.png" alt="Docker and Git versions" width="95%"><br><sub>📸 Docker and Git versions</sub></p>

_Now let's run `hello-world`, a tiny test image. It proves the whole Docker path works: the client talks to the daemon, the daemon pulls the image from Docker Hub, creates a container and prints the output._

```bash
docker run hello-world
```

**Output:**

<p align="center"><img src="docs/screenshots/step1-hello-world.png" alt="hello-world proves Docker can pull and run" width="95%"><br><sub>📸 hello-world proves Docker can pull and run</sub></p>

✅ **Result:** Docker 29.9.3 and Git 2.53.0 are ready.

> 💡 **What I learned:** The four lines in the `hello-world` output show the Docker flow: client → daemon → pull → container.

---

### Step 2 · Accounts and variables

* Create a Docker Hub access token (read and write)
* Create an empty public GitHub repository
* Create a GitHub token with `repo` permission
* Save both usernames in shell variables

_An image name must start with my Docker Hub username before I can push it, and Git needs a token to push code. I created the tokens in the browser. They are used as passwords and never stored in the repository._

_The GitHub repository is public and empty, with no README, so my first push has no conflict:_

<p align="center"><img src="docs/screenshots/step2-empty-github-repo.png" alt="Empty public GitHub repository" width="95%"><br><sub>📸 Empty public GitHub repository</sub></p>

_Now let's save both usernames in variables, so I do not retype them and make fewer typing mistakes:_

```bash
export DH=<dockerhub-username>
export GH=<github-username>
echo $DH $GH
```

**Output:**

<p align="center"><img src="docs/screenshots/step2-usernames.png" alt="Usernames set in the terminal. The Docker value here still has the "your_" prefix, which caused the push error in Step 6" width="95%"><br><sub>📸 Usernames set in the terminal. The Docker value here still has the "your_" prefix, which caused the push error in Step 6</sub></p>

✅ **Result:** Accounts and an empty repository are ready.

> 💡 **What I learned:** A wrong value in a variable causes an error later. My `DH` variable kept a placeholder prefix, `your_`, and that broke the push in Step 6. Running `echo $DH` and reading the value would have caught it. Variables only live in the current terminal, so I set them again in every new terminal.

---

### Step 3 · Get the app into my own repository

* Clone my trainer's sample app
* Remove the trainer's Git history
* Link the folder to my GitHub repository
* Set my Git name and email

_Cloning copies the files and also the trainer's Git history. I wanted my own history, so my commits go to my repository and not to his. Removing the old `.git` folder and running `git init` gives a clean start. I also replaced the trainer's README with an empty file for my own._

```bash
cd ~
git clone https://github.com/ankit20000/Docker.git docker-optimize-rollback
cd docker-optimize-rollback
rm -rf .git
rm README.md
touch README.md
git init
git branch -M main
git remote add origin https://github.com/Jhansi-112/docker-optimize-rollback.git
git config --global user.name "Jhansi Bukke"
git config --global user.email "<my-email>"
code .
```

**Output:**

<p align="center"><img src="docs/screenshots/step3-clone-and-setup.png" alt="Clone and Git setup" width="95%"><br><sub>📸 Clone and Git setup</sub></p>

_The project lives in the `backend/` folder: `app.py` (a Flask API on port 5000) and the trainer's `Dockerfile`. The other trainer files stay in the repository untouched and are not part of this project._

<p align="center"><img src="docs/screenshots/step3-backend-files.png" alt="backend folder with app.py and Dockerfile" width="95%"><br><sub>📸 backend folder with app.py and Dockerfile</sub></p>

✅ **Result:** The project is now my own Git repository. I replaced the trainer's README with mine.

---

### Step 4 · Write the Dockerfiles

* Write the heavy "before" Dockerfile
* Keep the trainer's slim Dockerfile as the optimized one
* Write the multi-stage Dockerfile
* Add a `.dockerignore` file

_A **Dockerfile** is the recipe Docker follows to build an image. "Smaller image" needs proof, so I used three recipes for the same app: a heavy **before**, an **optimized** one and a **multi-stage** one._

**The three Dockerfiles, side by side**

| File | Role | Key lines | Why it matters |
|---|---|---|---|
| `Dockerfile.single` | Before | `FROM python:3.10`, `COPY . .`, install `gcc`, `vim`, `curl` | The full Python image already carries many tools. `COPY . .` copies every file. The extra tools are not needed to run the app. This is my baseline. |
| `Dockerfile` | Optimized | `FROM python:3.10-slim`, `COPY app.py .` | The `slim` image leaves out most tools. Copying only `app.py` keeps the image small. |
| `Dockerfile.multistage` | Build + run in two stages | Stage 1: `python:3.10 AS builder` installs Flask into `/install`. Stage 2: `python:3.10-slim` copies only `/install` and `app.py`. | Build tools stay in stage 1 and are thrown away. The final image holds only what is needed to run the app. |

**The Dockerfile lines I used**

| Line | What it does |
|---|---|
| `FROM` | Sets the starting image |
| `WORKDIR` | Sets the folder inside the container where commands run |
| `COPY` | Copies a file from my machine into the image |
| `RUN` | Runs a command while the image is built, for example installing Flask |
| `EXPOSE` | Notes which port the app uses. It does not open the port by itself. |
| `CMD` | The default command when a container starts |

_Now let's write the heavy "before" file and the multi-stage file. The optimized `Dockerfile` came with the sample app, so I did not write it._

```bash
cd ~/docker-optimize-rollback/backend

cat > Dockerfile.single <<'EOF'
FROM python:3.10
WORKDIR /app
COPY . .
RUN apt update && apt install -y gcc vim curl
RUN pip install flask
CMD ["python", "app.py"]
EOF

cat > Dockerfile.multistage <<'EOF'
# ---- Build stage ----
FROM python:3.10 AS builder
WORKDIR /build
RUN pip install --no-cache-dir \
    --prefix=/install flask

# ---- Runtime stage ----
FROM python:3.10-slim
WORKDIR /app
COPY --from=builder /install /usr/local
COPY app.py .
CMD ["python", "app.py"]
EOF
```

**Output:**

<p align="center"><img src="docs/screenshots/step4-create-dockerfiles.png" alt="Creating the two new Dockerfiles" width="95%"><br><sub>📸 Creating the two new Dockerfiles</sub></p>

_`.dockerignore` lists files that Docker must not send into the build: `.git`, `__pycache__`, `*.pyc`, `.env` and `README.md`. The build gets faster, and secrets such as `.env` never end up inside an image._

```bash
cat > .dockerignore <<'EOF'
.git
__pycache__
*.pyc
.env
README.md
EOF
```

**Output:**

<p align="center"><img src="docs/screenshots/step4-create-dockerignore.png" alt="Creating .dockerignore" width="95%"><br><sub>📸 Creating .dockerignore</sub></p>

_Now let's check that all the files are in the folder:_

```bash
ls -a
```

**Output:**

<p align="center"><img src="docs/screenshots/step4-verify-files.png" alt="All files present" width="95%"><br><sub>📸 All files present</sub></p>

<p align="center"><img src="docs/screenshots/step4-verify-dockerignore.png" alt="Checking the file contents" width="95%"><br><sub>📸 Checking the file contents</sub></p>

✅ **Result:** Three Dockerfiles and `.dockerignore` are in place. The optimized `Dockerfile` came with the sample app: `python:3.10-slim`, copy `app.py`, install Flask, `EXPOSE 5000`.

> 💡 **What I learned:** `Dockerfile.single` and `Dockerfile.multistage` follow my trainer's class slides. Writing the three side by side shows that the base image and what I copy decide the size of the image.

---

### Step 5 · Build and compare sizes

* Build the three images
* Compare their sizes
* Run the multi-stage image as a test container

_I measure the result, I do not assume it. The numbers are the proof that the optimization worked. `-f` picks the Dockerfile and `-t` gives the image a name. Let's build the heavy image first:_

```bash
docker build -f Dockerfile.single     -t flask-api:single .
```

**Output:**

<p align="center"><img src="docs/screenshots/step5a-build-single-start.png" alt="Building the single-stage image" width="95%"><br><sub>📸 Building the single-stage image</sub></p>

<p align="center"><img src="docs/screenshots/step5b-build-single-done.png" alt="Single-stage build finished" width="95%"><br><sub>📸 Single-stage build finished</sub></p>

_Now the optimized image:_

```bash
docker build -f Dockerfile            -t flask-api:optimized .
```

**Output:**

<p align="center"><img src="docs/screenshots/step5c-build-optimized-done.png" alt="Optimized build finished" width="95%"><br><sub>📸 Optimized build finished</sub></p>

_And the multi-stage image:_

```bash
docker build -f Dockerfile.multistage -t flask-api:multistage .
```

**Output:**

<p align="center"><img src="docs/screenshots/step5d-build-multistage-done.png" alt="Multi-stage build finished" width="95%"><br><sub>📸 Multi-stage build finished</sub></p>

_Now let's list the three images and compare the sizes:_

```bash
docker images flask-api
```

**Output:**

<p align="center"><img src="docs/screenshots/step5e-image-size-comparison.png" alt="Image size comparison" width="95%"><br><sub>📸 Image size comparison</sub></p>

| Image | Size on disk | Compressed |
|---|---|---|
| `flask-api:single` | **1.72 GB** | 446 MB |
| `flask-api:optimized` | **204 MB** | 49.9 MB |
| `flask-api:multistage` | **190 MB** | 46.4 MB |

_Let's run the multi-stage image as a test container, check it with `curl` and in the browser, then remove it:_

```bash
docker run -d --name test -p 5000:5000 flask-api:multistage
curl localhost:5000
docker stop test && docker rm test
```

**Output:**

<p align="center"><img src="docs/screenshots/step5f-run-and-test.png" alt="Test container answers" width="95%"><br><sub>📸 Test container answers</sub></p>

<p align="center"><img src="docs/screenshots/step5g-browser-test.png" alt="Same answer in the browser" width="95%"><br><sub>📸 Same answer in the browser</sub></p>

✅ **Result:** The base image made the biggest difference. Multi-stage saved another 14 MB, a small gain because Flask is a small app.

> 💡 **What I learned:**
> - The base image made the biggest difference: 1.72 GB → 204 MB.
> - Multi-stage helps much more for Java, Node and Go apps, which need many build tools.
> - The compressed size is closer to what travels over the network when I push or pull an image.
> - I used the multi-stage image for all releases (v1 and v2).

---

### Step 6 · Commit, tag and push v1

* Commit the code and get the short commit ID
* Log in to Docker Hub
* Build `v1` and add the tags `latest` and the commit ID
* Fix the wrong username in the image names
* Push all three tags to Docker Hub

_A **version tag** such as `v1` lets me deploy an exact version and go back to it later. `latest` is only a moving label: it points to whatever was pushed last. The **Git commit ID** as a tag ties an image to the exact code that built it. `docker tag` only adds a name to the same image. It copies nothing._

| Tag | Meaning | How I use it |
|---|---|---|
| `v1` | First release | Deploy and roll back to it |
| `latest` | Newest push | Moves when I push, so I do not deploy it |
| `7f38730` | Git commit of the code | Trace the image to the exact code |

_First, let's commit the code and save the short commit ID in a variable:_

```bash
cd ~/docker-optimize-rollback
git status
git add .
git commit -m "v1: Flask API with single, optimized and multi-stage Dockerfiles"
SHA=$(git rev-parse --short HEAD)        # 7f38730
```

**Output:**

<p align="center"><img src="docs/screenshots/step6a-git-status-commit.png" alt="First commit" width="95%"><br><sub>📸 First commit</sub></p>

<p align="center"><img src="docs/screenshots/step6b-commit-and-sha.png" alt="Commit 7f38730 and its short SHA" width="95%"><br><sub>📸 Commit 7f38730 and its short SHA</sub></p>

_Now let's log in to Docker Hub. The password is my access token:_

```bash
cd backend
docker login -u $DH                       # password = access token
```

**Output:**

<p align="center"><img src="docs/screenshots/step6c-sha-and-docker-login.png" alt="Docker Hub login" width="95%"><br><sub>📸 Docker Hub login</sub></p>

_Let's build `v1`, add the other two tags and try the first push:_

```bash
docker build -f Dockerfile.multistage -t $DH/flask-api:v1 .
docker tag $DH/flask-api:v1 $DH/flask-api:latest
docker tag $DH/flask-api:v1 $DH/flask-api:$SHA
docker images $DH/flask-api
docker push $DH/flask-api:v1              # failed: wrong username
```

**Output:**

<p align="center"><img src="docs/screenshots/step6d-build-v1.png" alt="Building v1" width="95%"><br><sub>📸 Building v1</sub></p>

<p align="center"><img src="docs/screenshots/step6e-tag-and-push-error.png" alt="❌ Push access denied: the image name had the wrong username" width="95%"><br><sub>📸 ❌ Push access denied: the image name had the wrong username</sub></p>

_The push failed with `push access denied`. The image names started with `your_jhansi977`, because the placeholder prefix was still in `$DH`. I found my real username with `docker info`, corrected the variable, logged in again and tagged the existing image with the right names. No rebuild was needed:_

```bash
docker info | grep -i username
export DH=jhansi977
docker login -u $DH
docker tag flask-api:multistage $DH/flask-api:v1
docker tag flask-api:multistage $DH/flask-api:latest
docker tag flask-api:multistage $DH/flask-api:$SHA
```

**Output:**

<p align="center"><img src="docs/screenshots/step6f-find-username-and-fix.png" alt="Finding the real username" width="95%"><br><sub>📸 Finding the real username</sub></p>

<p align="center"><img src="docs/screenshots/step6g-login-and-retag.png" alt="Login and re-tag" width="95%"><br><sub>📸 Login and re-tag</sub></p>

_Now let's push `v1` and `latest`:_

```bash
docker push $DH/flask-api:v1
docker push $DH/flask-api:latest
```

**Output:**

<p align="center"><img src="docs/screenshots/step6h-push-v1-latest.png" alt="Pushing v1 and latest" width="95%"><br><sub>📸 Pushing v1 and latest</sub></p>

_Then the commit-ID tag. After that I removed the wrongly named tags from my machine:_

```bash
docker push $DH/flask-api:$SHA
docker rmi your_jhansi977/flask-api:v1 your_jhansi977/flask-api:latest your_jhansi977/flask-api:7f38730
```

**Output:**

<p align="center"><img src="docs/screenshots/step6i-push-sha-and-cleanup.png" alt="Pushing the SHA tag and removing wrong names" width="95%"><br><sub>📸 Pushing the SHA tag and removing wrong names</sub></p>

_Let's check the repository on Docker Hub:_

<p align="center"><img src="docs/screenshots/step6j-docker-hub-repo.png" alt="Repository on Docker Hub" width="95%"><br><sub>📸 Repository on Docker Hub</sub></p>

<p align="center"><img src="docs/screenshots/step6k-docker-hub-tags.png" alt="Three tags on Docker Hub (the "0 tag(s)" text is a display delay)" width="95%"><br><sub>📸 Three tags on Docker Hub (the "0 tag(s)" text is a display delay)</sub></p>

✅ **Result:** `v1`, `latest` and `7f38730` are on Docker Hub.

> 💡 **What I learned:** Three tags point to one image, so nothing is copied. A wrong variable breaks a push, so I check image names before pushing. See the [troubleshooting guide](#-troubleshooting-guide).

---

### Step 7 · Deploy v1

* Remove any old container named `api`
* Start `v1` from the Docker Hub tag
* Check the container with `docker ps` and `curl`

_Deploying a fixed tag means I know exactly what is running. If something breaks, I know which version to go back to. `-d` runs the container in the background. `--name api` gives it a fixed name. `-p 5000:5000` connects port 5000 on my machine to port 5000 inside the container._

```bash
cd ~/docker-optimize-rollback/backend
export DH=jhansi977
docker rm -f api
docker run -d --name api -p 5000:5000 $DH/flask-api:v1
docker ps
curl localhost:5000
```

**Output:**

<p align="center"><img src="docs/screenshots/step7a-deploy-v1.png" alt="v1 running" width="95%"><br><sub>📸 v1 running</sub></p>

<p align="center"><img src="docs/screenshots/step7b-browser-v1.png" alt="v1 in the browser" width="95%"><br><sub>📸 v1 in the browser</sub></p>

✅ **Result:** The app answers `Hello from Backend API`.

> 💡 **What I learned:** `docker ps` shows that the container is running. `curl` shows that the app works. I need both checks. The next step shows why.

---

### Step 8 · Release v2 and watch it fail

* Change the message and, on purpose, the port
* Commit, build, tag and push `v2`
* Deploy `v2`
* Find the cause with `docker ps`, `curl` and `docker logs`

_Real incidents often start with a small change that slips through. Practising the failure is the safest way to learn the recovery. I changed the message to "v2" and changed the app port from 5000 to 5001 on purpose, to simulate a bad release. Let's make the change and look at it with `git diff`:_

```bash
sed -i 's/Hello from Backend API/Hello from Backend API v2/; s/port=5000/port=5001/' app.py
git diff app.py
```

**Output:**

<p align="center"><img src="docs/screenshots/step8a-change-code-v2.png" alt="Changing the code" width="95%"><br><sub>📸 Changing the code</sub></p>

<p align="center"><img src="docs/screenshots/step8b-git-diff.png" alt="git diff shows both changes" width="95%"><br><sub>📸 git diff shows both changes</sub></p>

_Now let's commit the change and build `v2`:_

```bash
cd ~/docker-optimize-rollback
git add .
git commit -m "v2: new message, port changed by mistake"
SHA2=$(git rev-parse --short HEAD)        # 5729d8e
cd backend
docker build -f Dockerfile.multistage -t $DH/flask-api:v2 .
```

**Output:**

<p align="center"><img src="docs/screenshots/step8c-commit-and-build-v2.png" alt="Commit 5729d8e and v2 build" width="95%"><br><sub>📸 Commit 5729d8e and v2 build</sub></p>

_Next, let's add the other tags and push all three to Docker Hub:_

```bash
docker tag $DH/flask-api:v2 $DH/flask-api:latest
docker tag $DH/flask-api:v2 $DH/flask-api:$SHA2
docker push $DH/flask-api:v2
docker push $DH/flask-api:latest
docker push $DH/flask-api:$SHA2
```

**Output:**

<p align="center"><img src="docs/screenshots/step8d-tag-and-push-v2.png" alt="Tag and push v2" width="95%"><br><sub>📸 Tag and push v2</sub></p>

<p align="center"><img src="docs/screenshots/step8e-push-sha2.png" alt="Pushing the SHA tag" width="95%"><br><sub>📸 Pushing the SHA tag</sub></p>

_Docker Hub now has five tags:_

<p align="center"><img src="docs/screenshots/step8f-docker-hub-5-tags.png" alt="Five tags on Docker Hub (the count text lags behind the table)" width="95%"><br><sub>📸 Five tags on Docker Hub (the count text lags behind the table)</sub></p>

_Now let's deploy `v2` in place of `v1` and check it three ways:_

```bash
docker stop api && docker rm api
docker run -d --name api -p 5000:5000 $DH/flask-api:v2
docker ps
curl localhost:5000
docker logs api
```

**Output:**

<p align="center"><img src="docs/screenshots/step8g-v2-failure.png" alt="❌ Container is Up, but curl fails. Logs show port 5001" width="95%"><br><sub>📸 ❌ Container is Up, but curl fails. Logs show port 5001</sub></p>

<p align="center"><img src="docs/screenshots/step8h-browser-v2-failure.png" alt="❌ Browser: ERR_EMPTY_RESPONSE" width="95%"><br><sub>📸 ❌ Browser: ERR_EMPTY_RESPONSE</sub></p>

✅ **Result:** `docker ps` said **Up**, but the app did not answer:

```text
curl: (56) Recv failure: Connection reset by peer
Running on http://172.17.0.2:5001
```

**How I found the cause**

| Check | What I saw | What it means |
|---|---|---|
| `docker ps` | Status **Up** | The process is running |
| `curl localhost:5000` | `Connection reset by peer` | The app does not answer on the port I mapped |
| `docker logs api` | `Running on ...:5001` | The app listens on 5001, but Docker forwards to 5000 |

**Root cause:** Docker forwarded to container port 5000, while the app listened on 5001.

> 💡 **What I learned:** A container can be **Up** and still not work. Logs gave the answer. Pushing `latest` also moved it to the broken release.

---

### Step 9 · Roll back to v1, then fix the code

* Stop and remove the broken container
* Start `v1` again on the same port
* Check it with `curl` and `docker logs`
* Fix the port in the code and commit the fix

_Users come first. A rollback takes seconds, because the old image is still in Docker Hub and nothing has to be rebuilt. Fixing the code calmly, after the service is back, is safer than fixing it in a hurry. Let's roll back:_

```bash
docker stop api && docker rm api
docker run -d --name api -p 5000:5000 $DH/flask-api:v1
docker ps
curl localhost:5000
docker logs api
```

**Output:**

<p align="center"><img src="docs/screenshots/step9a-rollback-to-v1.png" alt="⏪ Rollback to v1" width="95%"><br><sub>📸 ⏪ Rollback to v1</sub></p>

<p align="center"><img src="docs/screenshots/step9b-logs-after-rollback.png" alt="Logs show port 5000 and HTTP 200" width="95%"><br><sub>📸 Logs show port 5000 and HTTP 200</sub></p>

<p align="center"><img src="docs/screenshots/step9c-browser-v1-back.png" alt="Service is back" width="95%"><br><sub>📸 Service is back</sub></p>

_The service is back. Now let's fix the port in the code and commit the fix:_

```bash
sed -i 's/port=5001/port=5000/' app.py
cat app.py
cd ~/docker-optimize-rollback
git add .
git commit -m "fix: restore app port to 5000 after v2 rollback"
git log --oneline
```

**Output:**

<p align="center"><img src="docs/screenshots/step9d-fix-port-and-commit.png" alt="Port fixed and committed" width="95%"><br><sub>📸 Port fixed and committed</sub></p>

<p align="center"><img src="docs/screenshots/step9e-git-log-and-running.png" alt="History, with v1 still running" width="95%"><br><sub>📸 History, with v1 still running</sub></p>

✅ **Result:** Service returned with no rebuild and no code change. The fix went into Git as `064e9c6`.

> 💡 **What I learned:** A rollback means running the last good tag again. This is why I tag every release, and why I do not rely on `latest`.

---

### Step 10 · Document and push to GitHub

* Stop the running container
* Check that `origin` points to my GitHub repository
* Commit the README
* Push the `main` branch

_Code and its documentation belong together, so anyone can follow what I did. A stopped container is not lost. It can be started again later. GitHub asks for a username and a token, not my password._

```bash
docker stop api
cd ~/docker-optimize-rollback
git remote -v
git status
git add .
git commit -m "Add portfolio README with optimization, tagging, failure and rollback"
git log --oneline
git push -u origin main
```

**Output:**

<p align="center"><img src="docs/screenshots/step10a-commit-readme.png" alt="README committed" width="95%"><br><sub>📸 README committed</sub></p>

<p align="center"><img src="docs/screenshots/step10b-git-push.png" alt="Pushing to GitHub" width="95%"><br><sub>📸 Pushing to GitHub</sub></p>

<p align="center"><img src="docs/screenshots/step10c-push-complete.png" alt="Branch main is on GitHub" width="95%"><br><sub>📸 Branch main is on GitHub</sub></p>

✅ **Result:** The project is published.

---

<p align="center"><img src="docs/banners/parta.svg" alt="Practical A: Containers" width="100%"></p>

## 📦 Practical A: two containers from one image

### A1 · Run two containers

* Check what is running and which images I have
* Start a second container from the same image
* Test both containers

_An **image** is a template. A **container** is a running copy. One image can run many containers. They can use the same port inside, but each needs its own port on my machine. First, let's check what is running. My first `docker run` failed, because a stopped container named `api` still owned the name:_

```bash
docker ps
docker images
docker run -d --name api -p 5000:5000 $DH/flask-api:v1     # name conflict
```

**Output:**

<p align="center"><img src="docs/screenshots/partA1-name-conflict.png" alt="❌ The stopped api container still owned the name" width="95%"><br><sub>📸 ❌ The stopped api container still owned the name</sub></p>

_I removed the old container and started `api` on port 5000 and `api2` on port 5001 from the same `v1` image. `-p 5001:5000` means: host port 5001 goes to container port 5000. Then I checked both with `docker ps`, `curl` and the browser:_

```bash
docker rm api
docker run -d --name api  -p 5000:5000 $DH/flask-api:v1
docker run -d --name api2 -p 5001:5000 $DH/flask-api:v1
docker ps
curl localhost:5000
curl localhost:5001
```

**Output:**

<p align="center"><img src="docs/screenshots/partA2-fix-and-two-containers.png" alt="Removed it and started both" width="95%"><br><sub>📸 Removed it and started both</sub></p>

<p align="center"><img src="docs/screenshots/partA3-both-running-curl.png" alt="Both Up, both answer" width="95%"><br><sub>📸 Both Up, both answer</sub></p>

<p align="center"><img src="docs/screenshots/partA5-browser-5000-v1.png" alt="Port 5000" width="95%"><br><sub>📸 Port 5000</sub></p>

<p align="center"><img src="docs/screenshots/partA6-browser-5001-v1.png" alt="Port 5001" width="95%"><br><sub>📸 Port 5001</sub></p>

✅ **Result:** Two independent containers from one v1 image.

> 💡 **What I learned:** The container port can be the same, but the host port must be different. Stopping a container does not remove it, so it keeps its name until I run `docker rm`.

---

### A2 · Look inside with docker exec

* Open a shell inside a running container
* Look at the folder, files, user and Python version
* Run one-line commands without logging in

_`docker exec` lets me debug a running container without stopping it. `-it` keeps the input open and gives me a terminal. Let's log in to `api`:_

```bash
docker exec -it api /bin/bash
pwd
ls
whoami
python --version
ping -c 1 localhost
exit
```

**Output:**

<p align="center"><img src="docs/screenshots/partA4-docker-exec.png" alt="Inside the container" width="95%"><br><sub>📸 Inside the container</sub></p>

_I can also run one command inside a container without logging in:_

```bash
docker exec api cat app.py
docker exec api2 whoami
docker exec api2 ls /app
```

**Output:**

<p align="center"><img src="docs/screenshots/partA7-exec-one-line.png" alt="One-line commands without logging in" width="95%"><br><sub>📸 One-line commands without logging in</sub></p>

✅ **Result:** Working folder `/app`, user `root` (the Dockerfile has no `USER` line), Python 3.10.22. `ping` is not installed in the slim image.

> 💡 **What I learned:** The slim image has very few tools on purpose, so `ping` is missing.

---

### A3 · Save the notes to GitHub

* Write the Part A notes in `docs/part-a-two-containers-exec.md`
* Commit and push them

_The notes explain what I did and stay in the same history as the code._

```bash
git add docs/part-a-two-containers-exec.md
git commit -m "Add Part A notes: two containers and docker exec"
git push
```

**Output:**

<p align="center"><img src="docs/screenshots/partA8-commit-and-push.png" alt="Commit and push" width="95%"><br><sub>📸 Commit and push</sub></p>

<p align="center"><img src="docs/screenshots/partA9-git-history.png" alt="Git history" width="95%"><br><sub>📸 Git history</sub></p>

✅ **Result:** Commit `b26fe51`. [Read the notes](docs/part-a-two-containers-exec.md).

---

<p align="center"><img src="docs/banners/partb.svg" alt="Practical B: Instructions" width="100%"></p>

## ⚙️ Practical B: CMD vs ENTRYPOINT and COPY vs ADD

### B1 · CMD is a default you can replace

* Find the `CMD` line in the Dockerfile
* Run the image with my own command

_`CMD` sets the **default** command. Anything typed after the image name replaces it. The `CMD` line in `Dockerfile.multistage` is `CMD ["python", "app.py"]`, and there is no `ENTRYPOINT`. Let's run the `v1` image with my own commands:_

```bash
grep -n -E "CMD|ENTRYPOINT" Dockerfile.multistage
docker run --rm $DH/flask-api:v1 python --version
docker run --rm $DH/flask-api:v1 ls /app
```

**Output:**

<p align="center"><img src="docs/screenshots/partB1-cmd-override.png" alt="CMD replaced, then Dockerfile.entrypoint created" width="95%"><br><sub>📸 CMD replaced, then Dockerfile.entrypoint created</sub></p>

✅ **Result:** Both commands ran instead of the Flask app.

> 💡 **What I learned:** The Flask app did not start, because my command replaced `CMD`.

---

### B2 · ENTRYPOINT stays fixed

* Make a Dockerfile with `ENTRYPOINT` and `CMD`
* Build the image and run it with extra words
* Run it with no extra words and remove the test container

_With `ENTRYPOINT`, the words typed after the image name are **added** to it. They do not replace it. I copied `Dockerfile.multistage` into `Dockerfile.entrypoint` and changed the last line to `ENTRYPOINT ["python"]` and `CMD ["app.py"]`:_

```bash
sed 's/^CMD .*/ENTRYPOINT ["python"]\nCMD ["app.py"]/' Dockerfile.multistage > Dockerfile.entrypoint
grep -n -E "CMD|ENTRYPOINT" Dockerfile.entrypoint
docker build -f Dockerfile.entrypoint -t flask-entry .
```

**Output:**

<p align="center"><img src="docs/screenshots/partB2-build-entrypoint.png" alt="flask-entry built" width="95%"><br><sub>📸 flask-entry built</sub></p>

_Now let's run it three ways: with `--version`, with `ls /app`, and with nothing extra:_

```bash
docker run --rm flask-entry --version
docker run --rm flask-entry ls /app
docker run -d --name api3 -p 5002:5000 flask-entry
docker ps
curl localhost:5002
```

**Output:**

<p align="center"><img src="docs/screenshots/partB3-entrypoint-test.png" alt="--version works, ls fails, default run starts the app" width="95%"><br><sub>📸 --version works, ls fails, default run starts the app</sub></p>

<p align="center"><img src="docs/screenshots/partB4-browser-5002.png" alt="App on port 5002" width="95%"><br><sub>📸 App on port 5002</sub></p>

_Last, let's remove the test container:_

```bash
docker rm -f api3
```

**Output:**

<p align="center"><img src="docs/screenshots/partB5-remove-api3.png" alt="Test container removed" width="95%"><br><sub>📸 Test container removed</sub></p>

✅ **Result:** `ls /app` failed with `can't open file '/app/ls'`, because Docker ran `python ls /app`. The answer says **v2** because this image was built from the current code, which keeps the new message.

**CMD and ENTRYPOINT together**

| | CMD | ENTRYPOINT |
|---|---|---|
| What it is | Default command | Fixed program |
| Words typed after the image name | **Replace** it | Are **added** to it |
| Together | Default arguments | The program |

> 💡 **What I learned:** `ENTRYPOINT` is the program, and `CMD` gives its default arguments, which I can replace at `docker run`.

---

### B3 · COPY vs ADD

* Pack `app.py` into a tar file
* Write a Dockerfile that uses `COPY` and `ADD` on the same file
* Build it and look inside the image

_`COPY` copies files as they are. `ADD` does the same and also unpacks a local archive. Let's prepare a lab folder with my own `app.py` packed into `app.tar.gz`, and a Dockerfile that uses both:_

```bash
mkdir -p ~/docker-optimize-rollback/labs/copy-add
cd ~/docker-optimize-rollback/labs/copy-add
cp ~/docker-optimize-rollback/backend/app.py .
tar -czf app.tar.gz app.py

cat > Dockerfile <<'EOF'
FROM python:3.10-slim
COPY app.py /copy/app.py
COPY app.tar.gz /copy/app.tar.gz
ADD app.tar.gz /add/
EOF
```

**Output:**

<p align="center"><img src="docs/screenshots/partB6-copy-add-files.png" alt="Preparing the files" width="95%"><br><sub>📸 Preparing the files</sub></p>

_Now let's build it and list the two folders inside the image:_

```bash
docker build -t lab-copyadd .
docker run --rm lab-copyadd ls -l /copy /add
```

**Output:**

<p align="center"><img src="docs/screenshots/partB7-copy-vs-add-result.png" alt="COPY kept the archive packed, ADD unpacked it" width="95%"><br><sub>📸 COPY kept the archive packed, ADD unpacked it</sub></p>

| Instruction | Folder | What was there |
|---|---|---|
| `COPY app.tar.gz /copy/app.tar.gz` | `/copy` | `app.py` and `app.tar.gz`, the archive still packed |
| `ADD app.tar.gz /add/` | `/add` | `app.py`, the archive unpacked |

✅ **Result:** I use **COPY** by default, and **ADD** only when a local archive must be unpacked.

---

<p align="center"><img src="docs/banners/trouble.svg" alt="Troubleshooting Log" width="100%"></p>

## 🛠 Troubleshooting guide

| # | Problem | How I found it | Cause | Fix | Lesson |
|---|---|---|---|---|---|
| 1 | `push access denied ... insufficient_scope` | Image names showed `your_jhansi977` | A placeholder prefix stayed in `$DH` | `docker info`, correct `$DH`, re-tag, push | Check variables and image names before pushing |
| 2 | v2 was **Up** but did not answer | `curl`, then `docker logs api` | App on 5001, mapping to 5000 | Rolled back to v1, then fixed the code | A running container is not always a working app |
| 3 | `container name "/api" is already in use` | Error from `docker run` | Stopped container still existed | `docker rm api` | Stopping does not remove a container |

### Common Issues and Solutions

#### 1. Push access denied

```bash
# Look at the image names. Is the username right?
docker images $DH/flask-api

# Find the username Docker is logged in with
docker info | grep -i username

# Correct the variable, log in again, re-tag the existing image, push
export DH=jhansi977
docker login -u $DH
docker tag flask-api:multistage $DH/flask-api:v1
docker push $DH/flask-api:v1
```

#### 2. Container is Up, but the app does not answer

```bash
docker ps
curl localhost:5000
docker logs api        # which port does the app listen on?

# Restore service first: run the last good tag again
docker stop api && docker rm api
docker run -d --name api -p 5000:5000 $DH/flask-api:v1
```

#### 3. Container name already in use

```bash
# A stopped container still owns the name
docker rm api
docker run -d --name api -p 5000:5000 $DH/flask-api:v1
```

`latest` moved to v2 when I pushed it, so it still points to the broken release. Deploy a fixed tag such as `v1` or a Git SHA, not `latest`.

---

## 🔒 Best practices I followed

- **Slim base image and multi-stage build:** a smaller image with fewer packages
- **`.dockerignore`:** keeps `.git` and `.env` out of the build
- **Tokens, not passwords:** tokens are never saved in the repository, the README or the screenshots
- **Version tags and Git commit tags:** every image can be traced to its code
- **Never deploy `latest`:** deploy `v1` or a commit ID, so I know what is running
- **Roll back first, fix second:** restore the service, then repair the code
- **Check before you push:** read the variables and image names first
- **Notes next to the code:** commands, results and screenshots are in the repository

---
<p align="center"><img src="docs/banners/results.svg" alt="Results" width="100%"></p>

## 🏁 Results

| Measure | Outcome |
|---|---|
| Image size | 1.72 GB → 190 MB (about 89% smaller) |
| Tags on Docker Hub | `v1`, `v2`, `latest`, `7f38730`, `5729d8e` |
| Failure handled | Port mismatch found from logs |
| Recovery | Rolled back to `v1` without a rebuild |

### 🎉 Success!

**I built, published, broke and recovered a containerized Flask API, and documented every step.**

### Verification Checklist

- [x] Docker and Git work (`hello-world` ran)
- [x] Three images built and compared: 1.72 GB, 204 MB and 190 MB
- [x] Five tags on Docker Hub: `v1`, `v2`, `latest`, `7f38730`, `5729d8e`
- [x] `v1` deployed and answering
- [x] The `v2` failure found from the container logs
- [x] Rolled back to `v1` with no rebuild
- [x] The port fix committed as `064e9c6`
- [x] Two containers running from one image, and `docker exec` used
- [x] CMD vs ENTRYPOINT and COPY vs ADD tested
- [x] Code, notes and screenshots on GitHub

**Skills:** Dockerfile writing · image optimization · multi-stage builds · tagging strategy · Docker Hub · port mapping · `docker exec` · log-based troubleshooting · rollback · Git and GitHub

---

## 🛠 Author & Community

This project is built by **Jhansi Bukke**, DevOps Engineer. 💡

🔗 **Find me:**

- **GitHub:** [@Jhansi-112](https://github.com/Jhansi-112)
- **Docker Hub:** [jhansi977/flask-api](https://hub.docker.com/r/jhansi977/flask-api)

If this project helped you, consider **starring** ⭐ the repository.

<p align="center"><b>Jhansi Bukke · DevOps Engineer</b><br>
<sub>Sample app and base Dockerfile from my trainer's repository: <a href="https://github.com/ankit20000/Docker">ankit20000/Docker</a></sub></p>
