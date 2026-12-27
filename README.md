<h1 align="center">🐳 Docker Image Optimization, Tagging &amp; Rollback</h1>
<h3 align="center">Jhansi Bukke · DevOps Engineer</h3>
<p align="center">
<a href="https://hub.docker.com/r/jhansi977/flask-api"><img src="https://img.shields.io/badge/Docker_Hub-jhansi977%2Fflask--api-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Hub"></a>
<img src="https://img.shields.io/badge/Image_size-1.72GB_%E2%86%92_190MB-16a34a?style=for-the-badge" alt="Image size">
<img src="https://img.shields.io/badge/Rollback-v2_%E2%86%92_v1-db2777?style=for-the-badge" alt="Rollback">
</p>

<p align="center"><a href="https://jhansi-112.github.io/docker-optimize-rollback/"><b>🌐 Open the portfolio website</b></a></p>

I took a small Python Flask API through a full release cycle: build a small image, tag it, push it to Docker Hub, deploy it, break a release on purpose, find the cause in the logs and roll back.

| Result | Measure |
|---|---|
| 1.72 GB → 190 MB | image size |
| 89% | smaller image |
| 5 | tags on Docker Hub |
| 0 rebuilds | needed to roll back |

**Tools:** Docker · Docker Hub · Git · GitHub · Python · Flask · Ubuntu (WSL) · VS Code · Jira

---
<p align="center"><img src="docs/banners/flow.svg" alt="Project Flow" width="100%"></p>

## 🏗 Architecture

<p align="center"><img src="docs/diagrams/system.svg" alt="Architecture diagram" width="100%"></p>

## 🔁 Design flow

<p align="center"><img src="docs/diagrams/release-flow.svg" alt="Release flow" width="100%"></p>
<p align="center"><img src="docs/architecture.svg" alt="Animated project story" width="100%"></p>

## 🗂 Project structure

<p align="center"><img src="docs/diagrams/structure.svg" alt="Project structure" width="100%"></p>

## 🧭 Design decisions

| Decision | Reason | Instead of |
|---|---|---|
| python:3.10-slim as runtime | Smaller and fewer tools inside | Full python:3.10 image |
| Multi-stage build | Build leftovers stay out of the final image | One stage for everything |
| Commit ID as a tag | Links each image to its exact code | Only v1, v2 names |
| Deploy a fixed tag | latest moved to the broken v2 | Deploy latest |
| Roll back before fixing | Restores service first | Fix while users are down |

---
<p align="center"><img src="docs/banners/steps.svg" alt="Build It Step by Step" width="100%"></p>

## 🧱 Step by step

Yellow boxes mark my commands and results. Red boxes mark errors.

### Step 1 · Check the tools

**What I did:** I checked that Docker and Git are installed, and that Docker can download and run an image.

**Why it matters:** If the tools are broken, every later step fails. A one-minute check saves hours of wrong troubleshooting.

```bash
docker --version
git --version
docker run hello-world
```

**What each command does**

| Command | Meaning |
|---|---|
| `docker --version` | Shows the installed Docker version. |
| `git --version` | Shows the installed Git version. |
| `docker run hello-world` | Downloads a tiny test image and runs it. Proves the Docker engine and Docker Hub connection work. |

<p align="center"><img src="docs/screenshots/step1-tool-versions.png" alt="Docker 29.9.3 and Git 2.53.0 are installed." width="95%"><br><sub>📸 Docker 29.9.3 and Git 2.53.0 are installed.</sub></p>

<p align="center"><img src="docs/screenshots/step1-hello-world.png" alt="&#x27;Hello from Docker!&#x27; means pull and run both work." width="95%"><br><sub>📸 &#x27;Hello from Docker!&#x27; means pull and run both work.</sub></p>

✅ **Result:** The machine is ready to build and run containers.

### Step 2 · Set up accounts and variables

**What I did:** I created an empty GitHub repository for the code and saved my usernames in shell variables. Docker Hub stores the images.

**Why it matters:** Code and images need a home. Variables avoid typing the same name again and again.

```bash
export DH=<dockerhub-username>
export GH=<github-username>
echo $DH $GH
```

**What each command does**

| Command | Meaning |
|---|---|
| `export DH=<dockerhub-username>` | Saves the Docker Hub username in DH. |
| `export GH=<github-username>` | Saves the GitHub username in GH. |
| `echo $DH $GH` | Prints both, to check them. |

<p align="center"><img src="docs/screenshots/step2-usernames.png" alt="The values had an extra &#x27;your_&#x27; prefix. This caused the push error in Step 6." width="95%"><br><sub>📸 The values had an extra &#x27;your_&#x27; prefix. This caused the push error in Step 6.</sub></p>

<p align="center"><img src="docs/screenshots/step2-empty-github-repo.png" alt="The new, empty public repository on GitHub." width="95%"><br><sub>📸 The new, empty public repository on GitHub.</sub></p>

✅ **Result:** Accounts and repository are ready.

### Step 3 · Bring the app into my own repository

**What I did:** I took my trainer's sample Flask app, removed its old Git history and connected the folder to my GitHub repository.

**Why it matters:** I wanted my own repository with my own commit history, so every change I made can be traced.

```bash
git clone https://github.com/ankit20000/Docker.git docker-optimize-rollback
cd docker-optimize-rollback
rm -rf .git
mv README.md TRAINER_LABS_README.md
git init
git branch -M main
git remote add origin https://github.com/Jhansi-112/docker-optimize-rollback.git
git config --global user.name "Jhansi Bukke"
git config --global user.email "<my-email>"
cat app.py
```

**What each command does**

| Command | Meaning |
|---|---|
| `git clone https://github.com/ankit20000/Docker.git docker-optimize-rollback` | Copies the trainer's code into a folder with my project name. |
| `cd docker-optimize-rollback` | Goes into the folder. |
| `rm -rf .git` | Removes the trainer's Git history. |
| `mv README.md TRAINER_LABS_README.md` | Renames the trainer's README, so I can write my own. |
| `git init` | Starts a new Git repository. |
| `git branch -M main` | Names the branch main. |
| `git remote add origin https://github.com/Jhansi-112/docker-optimize-rollback.git` | Links the folder to my GitHub repository. |
| `git config --global user.name "Jhansi Bukke"` | Sets the author name on commits. |
| `git config --global user.email "<my-email>"` | Sets the author email on commits. |
| `cat app.py` | Reads the app: one route that returns a message on port 5000. |

<p align="center"><img src="docs/screenshots/step3-clone-and-setup.png" alt="Clone, clean up and Git setup." width="95%"><br><sub>📸 Clone, clean up and Git setup.</sub></p>

<p align="center"><img src="docs/screenshots/step3-backend-files.png" alt="The app and its first Dockerfile." width="95%"><br><sub>📸 The app and its first Dockerfile.</sub></p>

✅ **Result:** The project is now my own Git repository.

### Step 4 · Write the Dockerfiles

**What I did:** I wrote a heavy 'before' Dockerfile and a multi-stage Dockerfile for the same app, plus a .dockerignore.

**Why it matters:** To prove an image became smaller, you need a fair before and after. Same app, different build method.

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
cat > .dockerignore <<'EOF'
.git
__pycache__
*.pyc
.env
README.md
EOF
ls -a
```

**What each command does**

| Command | Meaning |
|---|---|
| `cd ~/docker-optimize-rollback/backend` | Goes into the app folder. |
| `cat > Dockerfile.single <<'EOF'` (full block above) | Creates the heavy file: full Python image plus gcc, vim and curl, added on purpose as the baseline. |
| `cat > Dockerfile.multistage <<'EOF'` (full block above) | Creates the two-stage file: install Flask in stage 1, copy only the result into a slim stage 2. |
| `cat > .dockerignore <<'EOF'` (full block above) | Keeps Git data, caches, .env and README out of the build. |
| `ls -a` | Lists all files, including hidden ones. |

<p align="center"><img src="docs/screenshots/step4-create-dockerfiles.png" alt="Creating the two Dockerfiles." width="95%"><br><sub>📸 Creating the two Dockerfiles.</sub></p>

<p align="center"><img src="docs/screenshots/step4-create-dockerignore.png" alt="Creating .dockerignore." width="95%"><br><sub>📸 Creating .dockerignore.</sub></p>

<p align="center"><img src="docs/screenshots/step4-verify-files.png" alt="All files are present." width="95%"><br><sub>📸 All files are present.</sub></p>

<p align="center"><img src="docs/screenshots/step4-verify-dockerignore.png" alt="Checking what is inside the files." width="95%"><br><sub>📸 Checking what is inside the files.</sub></p>

✅ **Result:** Three Dockerfiles to compare: single, optimized (came with the sample app) and multi-stage.

### Step 5 · Build the images and compare sizes

**What I did:** I built the same app three ways, compared the sizes and tested the smallest image.

**Why it matters:** Measure, do not guess. A smaller image must also still work.

```bash
docker build -f Dockerfile.single -t flask-api:single .
docker build -f Dockerfile -t flask-api:optimized .
docker build -f Dockerfile.multistage -t flask-api:multistage .
docker images flask-api
docker run -d --name test -p 5000:5000 flask-api:multistage
curl localhost:5000
docker stop test && docker rm test
```

**What each command does**

| Command | Meaning |
|---|---|
| `docker build -f Dockerfile.single -t flask-api:single .` | -f picks the file, -t names the image, the dot is the build folder. |
| `docker build -f Dockerfile -t flask-api:optimized .` | Builds the slim version. |
| `docker build -f Dockerfile.multistage -t flask-api:multistage .` | Builds the multi-stage version. |
| `docker images flask-api` | Shows all three with their sizes. |
| `docker run -d --name test -p 5000:5000 flask-api:multistage` | Starts a test container in the background and maps port 5000. |
| `curl localhost:5000` | Calls the app. |
| `docker stop test && docker rm test` | Stops and removes the test container. |

<p align="center"><img src="docs/screenshots/step5a-build-single-start.png" alt="Single-stage build starts and downloads the large base image." width="95%"><br><sub>📸 Single-stage build starts and downloads the large base image.</sub></p>

<p align="center"><img src="docs/screenshots/step5b-build-single-done.png" alt="Single-stage build finished." width="95%"><br><sub>📸 Single-stage build finished.</sub></p>

<p align="center"><img src="docs/screenshots/step5c-build-optimized-done.png" alt="Optimized build finished." width="95%"><br><sub>📸 Optimized build finished.</sub></p>

<p align="center"><img src="docs/screenshots/step5d-build-multistage-done.png" alt="Multi-stage build finished." width="95%"><br><sub>📸 Multi-stage build finished.</sub></p>

<p align="center"><img src="docs/screenshots/step5e-image-size-comparison.png" alt="1.72 GB, 204 MB and 190 MB." width="95%"><br><sub>📸 1.72 GB, 204 MB and 190 MB.</sub></p>

<p align="center"><img src="docs/screenshots/step5f-run-and-test.png" alt="The smallest image answers correctly." width="95%"><br><sub>📸 The smallest image answers correctly.</sub></p>

<p align="center"><img src="docs/screenshots/step5g-browser-test.png" alt="Same answer in the browser." width="95%"><br><sub>📸 Same answer in the browser.</sub></p>

✅ **Result:** Image size went from 1.72 GB to 190 MB, about 89% smaller.

### Step 6 · Commit, tag and push v1

**What I did:** I committed the code, built v1, gave it three tags (v1, latest, Git commit ID) and pushed it to Docker Hub.

**Why it matters:** The commit ID tag shows exactly which code is inside an image. That is what makes a safe rollback possible.

```bash
git status
git add .
git commit -m "v1: Flask API with single, optimized and multi-stage Dockerfiles"
SHA=$(git rev-parse --short HEAD)
cd backend
docker login -u $DH
docker build -f Dockerfile.multistage -t $DH/flask-api:v1 .
docker tag $DH/flask-api:v1 $DH/flask-api:latest
docker tag $DH/flask-api:v1 $DH/flask-api:$SHA
docker push $DH/flask-api:v1
docker info | grep -i username
export DH=jhansi977
docker login -u $DH
docker tag flask-api:multistage $DH/flask-api:v1
docker tag flask-api:multistage $DH/flask-api:latest
docker tag flask-api:multistage $DH/flask-api:$SHA
docker push $DH/flask-api:v1
docker push $DH/flask-api:latest
docker push $DH/flask-api:$SHA
docker rmi your_jhansi977/flask-api:v1 your_jhansi977/flask-api:latest your_jhansi977/flask-api:7f38730
```

**What each command does**

| Command | Meaning |
|---|---|
| `git status` | Shows files not yet saved in Git. |
| `git add .` | Stages all files. |
| `git commit -m "v1: Flask API with single, optimized and multi-stage Dockerfiles"` | Saves version 1. |
| `SHA=$(git rev-parse --short HEAD)` | Stores the short commit ID (7f38730). |
| `cd backend` | Goes into the app folder. |
| `docker login -u $DH` | Logs in to Docker Hub with an access token. |
| `docker build -f Dockerfile.multistage -t $DH/flask-api:v1 .` | Builds the image with the registry name. |
| `docker tag $DH/flask-api:v1 $DH/flask-api:latest` | Adds the latest name to the same image. |
| `docker tag $DH/flask-api:v1 $DH/flask-api:$SHA` | Adds the commit ID name. |
| `docker push $DH/flask-api:v1` | First try failed: wrong username. |
| `docker info \| grep -i username` | Fix: finds the real username. |
| `export DH=jhansi977` | Corrects the variable. |
| `docker login -u $DH` | Logs in again with the right name. |
| `docker tag flask-api:multistage $DH/flask-api:v1` | Tags the built image with the right name. |
| `docker tag flask-api:multistage $DH/flask-api:latest` | Same image, latest tag. |
| `docker tag flask-api:multistage $DH/flask-api:$SHA` | Same image, commit ID tag. |
| `docker push $DH/flask-api:v1` | Uploads v1. |
| `docker push $DH/flask-api:latest` | Uploads latest. |
| `docker push $DH/flask-api:$SHA` | Uploads the commit ID tag. |
| `docker rmi your_jhansi977/flask-api:v1 your_jhansi977/flask-api:latest your_jhansi977/flask-api:7f38730` | Removes the wrongly named tags. |

<p align="center"><img src="docs/screenshots/step6a-git-status-commit.png" alt="First commit." width="95%"><br><sub>📸 First commit.</sub></p>

<p align="center"><img src="docs/screenshots/step6b-commit-and-sha.png" alt="Commit 7f38730 created." width="95%"><br><sub>📸 Commit 7f38730 created.</sub></p>

<p align="center"><img src="docs/screenshots/step6c-sha-and-docker-login.png" alt="Docker Hub login succeeded." width="95%"><br><sub>📸 Docker Hub login succeeded.</sub></p>

<p align="center"><img src="docs/screenshots/step6d-build-v1.png" alt="Building v1." width="95%"><br><sub>📸 Building v1.</sub></p>

<p align="center"><img src="docs/screenshots/step6e-tag-and-push-error.png" alt="Red box: push access denied." width="95%"><br><sub>📸 Red box: push access denied.</sub></p>

<p align="center"><img src="docs/screenshots/step6f-find-username-and-fix.png" alt="Found the real username." width="95%"><br><sub>📸 Found the real username.</sub></p>

<p align="center"><img src="docs/screenshots/step6g-login-and-retag.png" alt="Logged in again and re-tagged." width="95%"><br><sub>📸 Logged in again and re-tagged.</sub></p>

<p align="center"><img src="docs/screenshots/step6h-push-v1-latest.png" alt="v1 and latest uploaded." width="95%"><br><sub>📸 v1 and latest uploaded.</sub></p>

<p align="center"><img src="docs/screenshots/step6i-push-sha-and-cleanup.png" alt="SHA tag uploaded, wrong names removed." width="95%"><br><sub>📸 SHA tag uploaded, wrong names removed.</sub></p>

<p align="center"><img src="docs/screenshots/step6j-docker-hub-repo.png" alt="The repository on Docker Hub." width="95%"><br><sub>📸 The repository on Docker Hub.</sub></p>

<p align="center"><img src="docs/screenshots/step6k-docker-hub-tags.png" alt="Three tags are live." width="95%"><br><sub>📸 Three tags are live.</sub></p>

✅ **Result:** v1, latest and 7f38730 are on Docker Hub.

### Step 7 · Deploy v1

**What I did:** I started a container from the v1 image and checked that the app answers.

**Why it matters:** Deploy a named version, so you always know what is running.

```bash
docker rm -f api
docker run -d --name api -p 5000:5000 $DH/flask-api:v1
docker ps
curl localhost:5000
```

**What each command does**

| Command | Meaning |
|---|---|
| `docker rm -f api` | Removes an old container with the same name, if any. |
| `docker run -d --name api -p 5000:5000 $DH/flask-api:v1` | Runs v1. Host port 5000 goes to container port 5000. |
| `docker ps` | Lists running containers. |
| `curl localhost:5000` | Health check by calling the app. |

<p align="center"><img src="docs/screenshots/step7a-deploy-v1.png" alt="v1 is Up and answers." width="95%"><br><sub>📸 v1 is Up and answers.</sub></p>

<p align="center"><img src="docs/screenshots/step7b-browser-v1.png" alt="v1 in the browser." width="95%"><br><sub>📸 v1 in the browser.</sub></p>

✅ **Result:** The app answers 'Hello from Backend API'.

### Step 8 · Release v2 and watch it fail

**What I did:** I changed the message and also changed the port to 5001 on purpose. I pushed v2 and deployed it.

**Why it matters:** To practise a real failure: the container looks healthy, but users get nothing.

```bash
sed -i 's/Hello from Backend API/Hello from Backend API v2/; s/port=5000/port=5001/' app.py
git diff app.py
cd ~/docker-optimize-rollback
git add .
git commit -m "v2: new message, port changed by mistake"
SHA2=$(git rev-parse --short HEAD)
cd backend
docker build -f Dockerfile.multistage -t $DH/flask-api:v2 .
docker tag $DH/flask-api:v2 $DH/flask-api:latest
docker tag $DH/flask-api:v2 $DH/flask-api:$SHA2
docker push $DH/flask-api:v2
docker push $DH/flask-api:latest
docker push $DH/flask-api:$SHA2
docker stop api && docker rm api
docker run -d --name api -p 5000:5000 $DH/flask-api:v2
docker ps
curl localhost:5000
docker logs api
```

**What each command does**

| Command | Meaning |
|---|---|
| `sed -i 's/Hello from Backend API/Hello from Backend API v2/; s/port=5000/port=5001/' app.py` | Edits the message and the port. |
| `git diff app.py` | Shows exactly what changed. |
| `cd ~/docker-optimize-rollback` | Goes to the project root. |
| `git add .` | Stages the change. |
| `git commit -m "v2: new message, port changed by mistake"` | Saves v2 (commit 5729d8e). |
| `SHA2=$(git rev-parse --short HEAD)` | Stores the new commit ID. |
| `cd backend` | Back to the app folder. |
| `docker build -f Dockerfile.multistage -t $DH/flask-api:v2 .` | Builds v2. |
| `docker tag $DH/flask-api:v2 $DH/flask-api:latest` | Moves latest to v2. |
| `docker tag $DH/flask-api:v2 $DH/flask-api:$SHA2` | Adds the commit ID tag. |
| `docker push $DH/flask-api:v2` | Uploads v2. |
| `docker push $DH/flask-api:latest` | Uploads latest. |
| `docker push $DH/flask-api:$SHA2` | Uploads the commit ID tag. |
| `docker stop api && docker rm api` | Removes v1. |
| `docker run -d --name api -p 5000:5000 $DH/flask-api:v2` | Deploys v2. |
| `docker ps` | Says Up. |
| `curl localhost:5000` | Fails: connection reset. |
| `docker logs api` | Shows the app is listening on 5001. |

<p align="center"><img src="docs/screenshots/step8a-change-code-v2.png" alt="Changing the code." width="95%"><br><sub>📸 Changing the code.</sub></p>

<p align="center"><img src="docs/screenshots/step8b-git-diff.png" alt="Both changes visible." width="95%"><br><sub>📸 Both changes visible.</sub></p>

<p align="center"><img src="docs/screenshots/step8c-commit-and-build-v2.png" alt="Commit and build." width="95%"><br><sub>📸 Commit and build.</sub></p>

<p align="center"><img src="docs/screenshots/step8d-tag-and-push-v2.png" alt="Tag and push." width="95%"><br><sub>📸 Tag and push.</sub></p>

<p align="center"><img src="docs/screenshots/step8e-push-sha2.png" alt="SHA tag pushed." width="95%"><br><sub>📸 SHA tag pushed.</sub></p>

<p align="center"><img src="docs/screenshots/step8f-docker-hub-5-tags.png" alt="Five tags on Docker Hub." width="95%"><br><sub>📸 Five tags on Docker Hub.</sub></p>

<p align="center"><img src="docs/screenshots/step8g-v2-failure.png" alt="Red box: curl fails. Logs show port 5001." width="95%"><br><sub>📸 Red box: curl fails. Logs show port 5001.</sub></p>

<p align="center"><img src="docs/screenshots/step8h-browser-v2-failure.png" alt="The user&#x27;s view: page not working." width="95%"><br><sub>📸 The user&#x27;s view: page not working.</sub></p>

✅ **Result:** Root cause: Docker sent traffic to port 5000, but the app listened on 5001.

### Step 9 · Roll back to v1, then fix the code

**What I did:** I ran the old v1 image again to restore the service. After that I fixed the port in the code and committed it.

**Why it matters:** Users come first: restore service, then fix the bug.

```bash
docker stop api && docker rm api
docker run -d --name api -p 5000:5000 $DH/flask-api:v1
curl localhost:5000
docker logs api
sed -i 's/port=5001/port=5000/' app.py
cd ~/docker-optimize-rollback
git add .
git commit -m "fix: restore app port to 5000 after v2 rollback"
git log --oneline
```

**What each command does**

| Command | Meaning |
|---|---|
| `docker stop api && docker rm api` | Removes the broken container. |
| `docker run -d --name api -p 5000:5000 $DH/flask-api:v1` | Rollback: runs the last good version. No rebuild. |
| `curl localhost:5000` | Confirms the app answers. |
| `docker logs api` | Shows port 5000 and HTTP 200. |
| `sed -i 's/port=5001/port=5000/' app.py` | Fixes the port in the code. |
| `cd ~/docker-optimize-rollback` | Goes to the project root. |
| `git add .` | Stages the fix. |
| `git commit -m "fix: restore app port to 5000 after v2 rollback"` | Saves the fix (064e9c6). |
| `git log --oneline` | Shows the history: v1, v2, fix. |

<p align="center"><img src="docs/screenshots/step9a-rollback-to-v1.png" alt="Rollback to v1." width="95%"><br><sub>📸 Rollback to v1.</sub></p>

<p align="center"><img src="docs/screenshots/step9b-logs-after-rollback.png" alt="Port 5000 and HTTP 200." width="95%"><br><sub>📸 Port 5000 and HTTP 200.</sub></p>

<p align="center"><img src="docs/screenshots/step9c-browser-v1-back.png" alt="Service is back." width="95%"><br><sub>📸 Service is back.</sub></p>

<p align="center"><img src="docs/screenshots/step9d-fix-port-and-commit.png" alt="Port fixed and committed." width="95%"><br><sub>📸 Port fixed and committed.</sub></p>

<p align="center"><img src="docs/screenshots/step9e-git-log-and-running.png" alt="History, with v1 still running." width="95%"><br><sub>📸 History, with v1 still running.</sub></p>

✅ **Result:** Service restored without a rebuild. The fix is in Git.

### Step 10 · Document and push to GitHub

**What I did:** I wrote the README and pushed the whole project to GitHub.

**Why it matters:** Work that is not documented cannot be repeated by a teammate.

```bash
docker stop api
git remote -v
git add .
git commit -m "Add portfolio README with optimization, tagging, failure and rollback"
git push -u origin main
```

**What each command does**

| Command | Meaning |
|---|---|
| `docker stop api` | Stops the container. |
| `git remote -v` | Checks the GitHub link. |
| `git add .` | Stages the README. |
| `git commit -m "Add portfolio README with optimization, tagging, failure and rollback"` | Saves it. |
| `git push -u origin main` | Uploads to GitHub and remembers the branch. |

<p align="center"><img src="docs/screenshots/step10a-commit-readme.png" alt="README committed." width="95%"><br><sub>📸 README committed.</sub></p>

<p align="center"><img src="docs/screenshots/step10b-git-push.png" alt="Pushing." width="95%"><br><sub>📸 Pushing.</sub></p>

<p align="center"><img src="docs/screenshots/step10c-push-complete.png" alt="The main branch is on GitHub." width="95%"><br><sub>📸 The main branch is on GitHub.</sub></p>

✅ **Result:** The project is public.

---
<p align="center"><img src="docs/banners/parta.svg" alt="Practical A" width="100%"></p>

### Practical A1 · Two containers from one image

**What I did:** I ran two containers from v1 on two different host ports.

**Why it matters:** One image can serve many copies. This is the base idea of scaling.

```bash
docker run -d --name api -p 5000:5000 $DH/flask-api:v1
docker rm api
docker run -d --name api -p 5000:5000 $DH/flask-api:v1
docker run -d --name api2 -p 5001:5000 $DH/flask-api:v1
curl localhost:5000 ; curl localhost:5001
```

**What each command does**

| Command | Meaning |
|---|---|
| `docker run -d --name api -p 5000:5000 $DH/flask-api:v1` | First try failed: the old stopped container still used the name. |
| `docker rm api` | Removes the old container. |
| `docker run -d --name api -p 5000:5000 $DH/flask-api:v1` | Container 1 on port 5000. |
| `docker run -d --name api2 -p 5001:5000 $DH/flask-api:v1` | Container 2 on port 5001. |
| `curl localhost:5000 ; curl localhost:5001` | Both answer. |

<p align="center"><img src="docs/screenshots/partA1-name-conflict.png" alt="Red box: name already in use." width="95%"><br><sub>📸 Red box: name already in use.</sub></p>

<p align="center"><img src="docs/screenshots/partA2-fix-and-two-containers.png" alt="Removed it and started both." width="95%"><br><sub>📸 Removed it and started both.</sub></p>

<p align="center"><img src="docs/screenshots/partA3-both-running-curl.png" alt="Both are Up." width="95%"><br><sub>📸 Both are Up.</sub></p>

<p align="center"><img src="docs/screenshots/partA5-browser-5000-v1.png" alt="Port 5000." width="95%"><br><sub>📸 Port 5000.</sub></p>

<p align="center"><img src="docs/screenshots/partA6-browser-5001-v1.png" alt="Port 5001." width="95%"><br><sub>📸 Port 5001.</sub></p>

✅ **Result:** Two independent containers from one image.

### Practical A2 · Look inside with docker exec

**What I did:** I opened a shell inside a running container.

**Why it matters:** You can check files and settings without stopping the app.

```bash
docker exec -it api /bin/bash
pwd ; ls ; whoami
python --version
ping -c 1 localhost
docker exec api cat app.py
docker exec api2 ls /app
```

**What each command does**

| Command | Meaning |
|---|---|
| `docker exec -it api /bin/bash` | Opens an interactive shell inside the container. |
| `pwd ; ls ; whoami` | Shows the folder, files and user. |
| `python --version` | Shows the Python inside the image. |
| `ping -c 1 localhost` | Not found: slim images carry few tools. |
| `docker exec api cat app.py` | Runs one command without entering. |
| `docker exec api2 ls /app` | Same, on the second container. |

<p align="center"><img src="docs/screenshots/partA4-docker-exec.png" alt="Inside the container." width="95%"><br><sub>📸 Inside the container.</sub></p>

<p align="center"><img src="docs/screenshots/partA7-exec-one-line.png" alt="One-line commands." width="95%"><br><sub>📸 One-line commands.</sub></p>

✅ **Result:** Folder /app, user root (no USER line yet), Python 3.10.22.

### Practical A3 · Save the notes

**What I did:** I wrote short notes on this practical and pushed them.

**Why it matters:** Keep the learning next to the code.

```bash
git add docs/part-a-two-containers-exec.md
git commit -m "Add Part A notes: two containers and docker exec"
git push
```

**What each command does**

| Command | Meaning |
|---|---|
| `git add docs/part-a-two-containers-exec.md` | Stages the notes. |
| `git commit -m "Add Part A notes: two containers and docker exec"` | Saves them. |
| `git push` | Uploads them. |

<p align="center"><img src="docs/screenshots/partA8-commit-and-push.png" alt="Commit and push." width="95%"><br><sub>📸 Commit and push.</sub></p>

<p align="center"><img src="docs/screenshots/partA9-git-history.png" alt="Git history." width="95%"><br><sub>📸 Git history.</sub></p>

✅ **Result:** Commit b26fe51.

---
<p align="center"><img src="docs/banners/partb.svg" alt="Practical B" width="100%"></p>

### Practical B1 · CMD can be replaced

**What I did:** I typed my own command after the image name.

**Why it matters:** CMD is only the default command.

```bash
grep -n -E "CMD|ENTRYPOINT" Dockerfile.multistage
docker run --rm $DH/flask-api:v1 python --version
docker run --rm $DH/flask-api:v1 ls /app
```

**What each command does**

| Command | Meaning |
|---|---|
| `grep -n -E "CMD\|ENTRYPOINT" Dockerfile.multistage` | Finds the start command in the file. |
| `docker run --rm $DH/flask-api:v1 python --version` | Runs this instead of the app. --rm deletes the container after. |
| `docker run --rm $DH/flask-api:v1 ls /app` | Again replaces CMD. |

<p align="center"><img src="docs/screenshots/partB1-cmd-override.png" alt="CMD replaced." width="95%"><br><sub>📸 CMD replaced.</sub></p>

✅ **Result:** The app did not start. My command ran instead.

### Practical B2 · ENTRYPOINT stays fixed

**What I did:** I made a version with ENTRYPOINT python and CMD app.py, then tested it.

**Why it matters:** ENTRYPOINT fixes the program. CMD gives the default argument.

```bash
sed 's/^CMD .*/ENTRYPOINT ["python"]\nCMD ["app.py"]/' Dockerfile.multistage > Dockerfile.entrypoint
docker build -f Dockerfile.entrypoint -t flask-entry .
docker run --rm flask-entry --version
docker run --rm flask-entry ls /app
docker run -d --name api3 -p 5002:5000 flask-entry
docker rm -f api3
```

**What each command does**

| Command | Meaning |
|---|---|
| `sed 's/^CMD .*/ENTRYPOINT ["python"]\nCMD ["app.py"]/' Dockerfile.multistage > Dockerfile.entrypoint` | Creates the new Dockerfile. |
| `docker build -f Dockerfile.entrypoint -t flask-entry .` | Builds it. |
| `docker run --rm flask-entry --version` | Becomes python --version. |
| `docker run --rm flask-entry ls /app` | Becomes python ls /app, so it fails. |
| `docker run -d --name api3 -p 5002:5000 flask-entry` | Default run starts the app. |
| `docker rm -f api3` | Cleans up. |

<p align="center"><img src="docs/screenshots/partB2-build-entrypoint.png" alt="Image built." width="95%"><br><sub>📸 Image built.</sub></p>

<p align="center"><img src="docs/screenshots/partB3-entrypoint-test.png" alt="The three tests." width="95%"><br><sub>📸 The three tests.</sub></p>

<p align="center"><img src="docs/screenshots/partB4-browser-5002.png" alt="App on port 5002 (says v2: built from current code)." width="95%"><br><sub>📸 App on port 5002 (says v2: built from current code).</sub></p>

<p align="center"><img src="docs/screenshots/partB5-remove-api3.png" alt="Test container removed." width="95%"><br><sub>📸 Test container removed.</sub></p>

✅ **Result:** Words after the image name are added to ENTRYPOINT.

### Practical B3 · COPY vs ADD

**What I did:** I copied an archive with COPY and with ADD and compared the result.

**Why it matters:** Choosing the wrong one can unpack files you did not expect.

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
docker build -t lab-copyadd .
docker run --rm lab-copyadd ls -l /copy /add
```

**What each command does**

| Command | Meaning |
|---|---|
| `mkdir -p ~/docker-optimize-rollback/labs/copy-add` | Makes the practical folder. |
| `cd ~/docker-optimize-rollback/labs/copy-add` | Goes into it. |
| `cp ~/docker-optimize-rollback/backend/app.py .` | Copies the app here. |
| `tar -czf app.tar.gz app.py` | Packs app.py into an archive. |
| `cat > Dockerfile <<'EOF'` (full block above) | Uses COPY and ADD on the same archive. |
| `docker build -t lab-copyadd .` | Builds an image that uses both COPY and ADD. |
| `docker run --rm lab-copyadd ls -l /copy /add` | Lists both results. |

<p align="center"><img src="docs/screenshots/partB6-copy-add-files.png" alt="Preparing the files." width="95%"><br><sub>📸 Preparing the files.</sub></p>

<p align="center"><img src="docs/screenshots/partB7-copy-vs-add-result.png" alt="COPY kept it packed. ADD unpacked it." width="95%"><br><sub>📸 COPY kept it packed. ADD unpacked it.</sub></p>

✅ **Result:** I use COPY by default, and ADD only to unpack a local archive.

---
<p align="center"><img src="docs/banners/trouble.svg" alt="Troubleshooting" width="100%"></p>

## 🚨 Incident report: failed v2 release

<p align="center"><img src="docs/diagrams/port-mismatch.svg" alt="Port mismatch" width="100%"></p>
| Item | Detail |
|---|---|
| What happened | v2 container showed Up, but requests failed with 'Connection reset by peer'. |
| How it was found | curl failed. docker logs showed the app on port 5001. |
| Root cause | Code used port 5001. Docker mapped to port 5000. |
| Recovery | Ran the v1 image again. No rebuild. |
| Permanent fix | Port set back to 5000 and committed (064e9c6). |
| Lesson | Up does not mean working. Always call the app after a deploy. |

### Troubleshooting log

| Problem | Cause | Fix |
|---|---|---|
| push access denied (insufficient_scope) | Wrong username prefix in $DH | Corrected it, re-tagged, pushed |
| v2 Up but not answering | App port 5001, mapping 5000 | Rolled back, then fixed code |
| name "/api" already in use | Stopped container still existed | docker rm api |

---
<p align="center"><img src="docs/banners/results.svg" alt="Results" width="100%"></p>

## 🔭 Next improvements (planned)

| Improvement | Why |
|---|---|
| GitHub Actions pipeline | Build and push automatically, tagged with the commit ID |
| HEALTHCHECK | Docker marks a broken container as unhealthy |
| Non-root USER | The image runs as root today |
| Image scan | Find known vulnerabilities before release |
| Production server | Replace the Flask development server, for example with Gunicorn |

---

<p align="center"><b>Jhansi Bukke · DevOps Engineer</b><br>
<sub>Sample app and base Dockerfile from my trainer's repository: <a href="https://github.com/ankit20000/Docker">ankit20000/Docker</a></sub></p>
