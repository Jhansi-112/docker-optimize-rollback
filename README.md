<h1 align="center">🐳 Docker Image Optimization, Tagging &amp; Rollback</h1>
<h3 align="center">Jhansi Bukke · DevOps Engineer</h3>
<p align="center">
<a href="https://hub.docker.com/r/jhansi977/flask-api"><img src="https://img.shields.io/badge/Docker_Hub-jhansi977%2Fflask--api-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Hub"></a>
<img src="https://img.shields.io/badge/Image_size-1.72GB_%E2%86%92_190MB-16a34a?style=for-the-badge" alt="Image size">
<img src="https://img.shields.io/badge/Rollback-v2_%E2%86%92_v1-db2777?style=for-the-badge" alt="Rollback">
</p>

<p align="center"><img src="docs/architecture.svg" alt="Animated project flow: code, multi-stage build, Docker Hub, deploy v1, v2 fails, rollback" width="100%"></p>

## 🏗 Architecture design

<p align="center"><img src="docs/diagrams/system.svg" alt="Architecture design" width="100%"></p>

**Contents:** [Goal](#-goal-and-purpose) · [Theory](#-theory-in-simple-words) · [Flow](#-project-flow) · [Structure](#-project-structure) · [Steps 1–10](#-build-it-step-by-step) · [Containers & exec](#-practical-a-two-containers-from-one-image) · [CMD, ENTRYPOINT, COPY, ADD](#-practical-b-cmd-vs-entrypoint-and-copy-vs-add) · [Troubleshooting](#-troubleshooting-log) · [Results](#-results)

---
<p align="center"><img src="docs/banners/goal.svg" alt="Goal and Purpose" width="100%"></p>

## 🎯 Goal and purpose

I took a small Python Flask API and ran it through a release cycle the way a DevOps engineer would.

| Goal | Why it matters in real work |
|---|---|
| Make the image small | Faster push and pull, less storage, fewer packages that can carry security issues |
| Version every release | Anyone can tell which code is inside an image |
| Break a release on purpose | Practise finding the fault from logs, not from guesses |
| Roll back quickly | Users get a working app again before the bug is fixed |

---
<p align="center"><img src="docs/banners/theory.svg" alt="Theory" width="100%"></p>

## 📘 Theory in simple words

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

---
<p align="center"><img src="docs/banners/flow.svg" alt="Project Flow" width="100%"></p>

## 🔁 Project flow

<p align="center"><img src="docs/diagrams/release-flow.svg" alt="Architecture design flow" width="100%"></p>

**Tools:** Docker · Docker Hub · Git · GitHub · Ubuntu (WSL) · VS Code · Jira

## 🗂 Project structure

<p align="center"><img src="docs/diagrams/structure.svg" alt="Project structure" width="100%"></p>

---
<p align="center"><img src="docs/banners/steps.svg" alt="Build It Step by Step" width="100%"></p>

## 🧱 Build it step by step

Yellow boxes mark my commands and results. Red boxes mark errors.

### Step 1 · Check the tools

**Why:** Confirm Docker and Git work before starting.

**What we do in this step:**

1. Install Docker and Git on Ubuntu (WSL).
2. Check both versions.
3. Run a test image to confirm Docker works.

**Install (only if not installed already):**

```bash
sudo apt update
sudo apt install -y git docker.io
sudo service docker start
sudo usermod -aG docker $USER   # then close and reopen the terminal
```

**Check:**

```bash
docker --version
git --version
docker run hello-world
```

<p align="center"><img src="docs/screenshots/step1-tool-versions.png" alt="Docker and Git versions" width="95%"><br><sub>📸 Docker and Git versions</sub></p>

<p align="center"><img src="docs/screenshots/step1-hello-world.png" alt="hello-world proves Docker can pull and run" width="95%"><br><sub>📸 hello-world proves Docker can pull and run</sub></p>

✅ **Result:** Docker 29.9.3 and Git 2.53.0 are ready.

---

### Step 2 · Accounts and variables

**Why:** I need a registry for images and a repository for code. Variables save retyping usernames. Access tokens are used instead of passwords and are never stored in the repo.

**What we do in this step:**

1. Create a Docker Hub account and a GitHub account.
2. Create an empty public repository on GitHub.
3. Create access tokens to use as passwords.
4. Save both usernames in the terminal.

```bash
export DH=<dockerhub-username>
export GH=<github-username>
echo $DH $GH
```

<p align="center"><img src="docs/screenshots/step2-usernames.png" alt="Usernames set in the terminal. The Docker value here still has the "your_" prefix, which caused the push error in Step 6" width="95%"><br><sub>📸 Usernames set in the terminal. The Docker value here still has the "your_" prefix, which caused the push error in Step 6</sub></p>

<p align="center"><img src="docs/screenshots/step2-empty-github-repo.png" alt="Empty public GitHub repository" width="95%"><br><sub>📸 Empty public GitHub repository</sub></p>

✅ **Result:** Accounts and an empty repository are ready.

---

### Step 3 · Get the app into my own repository

**Why:** I started from my trainer's sample app, removed its Git history and linked the folder to my GitHub repository.

**What we do in this step:**

1. Download the sample app into your project folder.
2. Remove the old Git history.
3. Start your own Git repository and link it to GitHub.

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

<p align="center"><img src="docs/screenshots/step3-clone-and-setup.png" alt="Clone and Git setup" width="95%"><br><sub>📸 Clone and Git setup</sub></p>

<p align="center"><img src="docs/screenshots/step3-backend-files.png" alt="backend folder with app.py and Dockerfile" width="95%"><br><sub>📸 backend folder with app.py and Dockerfile</sub></p>

✅ **Result:** The project is now my own Git repository. I replaced the trainer's README with mine.

---

### Step 4 · Write the Dockerfiles

**Why:** To prove an image got smaller, I need a heavy "before" file, an optimized file and a multi-stage file for the same app.

**What we do in this step:**

1. Go to the backend folder.
2. Write a heavy Dockerfile (the 'before').
3. Write a multi-stage Dockerfile (the 'after').
4. Add .dockerignore to keep extra files out.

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

<p align="center"><img src="docs/screenshots/step4-create-dockerfiles.png" alt="Creating the two new Dockerfiles" width="95%"><br><sub>📸 Creating the two new Dockerfiles</sub></p>

<p align="center"><img src="docs/screenshots/step4-create-dockerignore.png" alt="Creating .dockerignore" width="95%"><br><sub>📸 Creating .dockerignore</sub></p>

<p align="center"><img src="docs/screenshots/step4-verify-files.png" alt="All files present" width="95%"><br><sub>📸 All files present</sub></p>

<p align="center"><img src="docs/screenshots/step4-verify-dockerignore.png" alt="Checking the file contents" width="95%"><br><sub>📸 Checking the file contents</sub></p>

✅ **Result:** Three Dockerfiles and `.dockerignore` are in place. The optimized `Dockerfile` came with the sample app: `python:3.10-slim`, copy `app.py`, install Flask, `EXPOSE 5000`.

---

### Step 5 · Build and compare sizes

**Why:** Measure, do not assume.

**What we do in this step:**

1. Build three images from the same app.
2. Compare their sizes.
3. Run the smallest one and test it.

```bash
docker build -f Dockerfile.single     -t flask-api:single .
docker build -f Dockerfile            -t flask-api:optimized .
docker build -f Dockerfile.multistage -t flask-api:multistage .
docker images flask-api

docker run -d --name test -p 5000:5000 flask-api:multistage
curl localhost:5000
docker stop test && docker rm test
```

<p align="center"><img src="docs/screenshots/step5a-build-single-start.png" alt="Building the single-stage image" width="95%"><br><sub>📸 Building the single-stage image</sub></p>

<p align="center"><img src="docs/screenshots/step5b-build-single-done.png" alt="Single-stage build finished" width="95%"><br><sub>📸 Single-stage build finished</sub></p>

<p align="center"><img src="docs/screenshots/step5c-build-optimized-done.png" alt="Optimized build finished" width="95%"><br><sub>📸 Optimized build finished</sub></p>

<p align="center"><img src="docs/screenshots/step5d-build-multistage-done.png" alt="Multi-stage build finished" width="95%"><br><sub>📸 Multi-stage build finished</sub></p>

<p align="center"><img src="docs/screenshots/step5e-image-size-comparison.png" alt="Image size comparison" width="95%"><br><sub>📸 Image size comparison</sub></p>

<p align="center"><img src="docs/screenshots/step5f-run-and-test.png" alt="Test container answers" width="95%"><br><sub>📸 Test container answers</sub></p>

<p align="center"><img src="docs/screenshots/step5g-browser-test.png" alt="Same answer in the browser" width="95%"><br><sub>📸 Same answer in the browser</sub></p>

✅ **Result:** 

| Image | Size on disk | Compressed |
|---|---|---|
| `flask-api:single` | **1.72 GB** | 446 MB |
| `flask-api:optimized` | **204 MB** | 49.9 MB |
| `flask-api:multistage` | **190 MB** | 46.4 MB |

The base image made the biggest difference. Multi-stage saved another 14 MB, a small gain because Flask is a small app.

---

### Step 6 · Commit, tag and push v1

**Why:** The Git commit ID as a tag ties an image to the exact code. `docker tag` adds a name to the same image and copies nothing.

**What we do in this step:**

1. Save the code in Git and note the commit ID.
2. Log in to Docker Hub.
3. Build v1 and give it three tags.
4. Push all three tags.

```bash
cd ~/docker-optimize-rollback
git status
git add .
git commit -m "v1: Flask API with single, optimized and multi-stage Dockerfiles"
SHA=$(git rev-parse --short HEAD)        # 7f38730

cd backend
docker login -u $DH                       # password = access token
docker build -f Dockerfile.multistage -t $DH/flask-api:v1 .
docker tag $DH/flask-api:v1 $DH/flask-api:latest
docker tag $DH/flask-api:v1 $DH/flask-api:$SHA
docker images $DH/flask-api
docker push $DH/flask-api:v1              # failed: wrong username

# fix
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

<p align="center"><img src="docs/screenshots/step6a-git-status-commit.png" alt="First commit" width="95%"><br><sub>📸 First commit</sub></p>

<p align="center"><img src="docs/screenshots/step6b-commit-and-sha.png" alt="Commit 7f38730 and its short SHA" width="95%"><br><sub>📸 Commit 7f38730 and its short SHA</sub></p>

<p align="center"><img src="docs/screenshots/step6c-sha-and-docker-login.png" alt="Docker Hub login" width="95%"><br><sub>📸 Docker Hub login</sub></p>

<p align="center"><img src="docs/screenshots/step6d-build-v1.png" alt="Building v1" width="95%"><br><sub>📸 Building v1</sub></p>

<p align="center"><img src="docs/screenshots/step6e-tag-and-push-error.png" alt="❌ Push access denied: the image name had the wrong username" width="95%"><br><sub>📸 ❌ Push access denied: the image name had the wrong username</sub></p>

<p align="center"><img src="docs/screenshots/step6f-find-username-and-fix.png" alt="Finding the real username" width="95%"><br><sub>📸 Finding the real username</sub></p>

<p align="center"><img src="docs/screenshots/step6g-login-and-retag.png" alt="Login and re-tag" width="95%"><br><sub>📸 Login and re-tag</sub></p>

<p align="center"><img src="docs/screenshots/step6h-push-v1-latest.png" alt="Pushing v1 and latest" width="95%"><br><sub>📸 Pushing v1 and latest</sub></p>

<p align="center"><img src="docs/screenshots/step6i-push-sha-and-cleanup.png" alt="Pushing the SHA tag and removing wrong names" width="95%"><br><sub>📸 Pushing the SHA tag and removing wrong names</sub></p>

<p align="center"><img src="docs/screenshots/step6j-docker-hub-repo.png" alt="Repository on Docker Hub" width="95%"><br><sub>📸 Repository on Docker Hub</sub></p>

<p align="center"><img src="docs/screenshots/step6k-docker-hub-tags.png" alt="Three tags on Docker Hub (the "0 tag(s)" text is a display delay)" width="95%"><br><sub>📸 Three tags on Docker Hub (the "0 tag(s)" text is a display delay)</sub></p>

✅ **Result:** `v1`, `latest` and `7f38730` are on Docker Hub.

---

### Step 7 · Deploy v1

**Why:** Run the exact version from the registry tag.

**What we do in this step:**

1. Remove any old container.
2. Run v1 from Docker Hub.
3. Check that the app answers.

```bash
cd ~/docker-optimize-rollback/backend
export DH=jhansi977
docker rm -f api
docker run -d --name api -p 5000:5000 $DH/flask-api:v1
docker ps
curl localhost:5000
```

<p align="center"><img src="docs/screenshots/step7a-deploy-v1.png" alt="v1 running" width="95%"><br><sub>📸 v1 running</sub></p>

<p align="center"><img src="docs/screenshots/step7b-browser-v1.png" alt="v1 in the browser" width="95%"><br><sub>📸 v1 in the browser</sub></p>

✅ **Result:** The app answers `Hello from Backend API`.

---

### Step 8 · Release v2 and watch it fail

**Why:** I changed the message and also changed the port from 5000 to 5001, to simulate a bad release.

**What we do in this step:**

1. Change the message and the port in the code.
2. Build and push v2.
3. Replace v1 with v2.
4. Test it, then read the logs to find the fault.

```bash
sed -i 's/Hello from Backend API/Hello from Backend API v2/; s/port=5000/port=5001/' app.py
git diff app.py
cd ~/docker-optimize-rollback
git add .
git commit -m "v2: new message, port changed by mistake"
SHA2=$(git rev-parse --short HEAD)        # 5729d8e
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

<p align="center"><img src="docs/screenshots/step8a-change-code-v2.png" alt="Changing the code" width="95%"><br><sub>📸 Changing the code</sub></p>

<p align="center"><img src="docs/screenshots/step8b-git-diff.png" alt="git diff shows both changes" width="95%"><br><sub>📸 git diff shows both changes</sub></p>

<p align="center"><img src="docs/screenshots/step8c-commit-and-build-v2.png" alt="Commit 5729d8e and v2 build" width="95%"><br><sub>📸 Commit 5729d8e and v2 build</sub></p>

<p align="center"><img src="docs/screenshots/step8d-tag-and-push-v2.png" alt="Tag and push v2" width="95%"><br><sub>📸 Tag and push v2</sub></p>

<p align="center"><img src="docs/screenshots/step8e-push-sha2.png" alt="Pushing the SHA tag" width="95%"><br><sub>📸 Pushing the SHA tag</sub></p>

<p align="center"><img src="docs/screenshots/step8f-docker-hub-5-tags.png" alt="Five tags on Docker Hub (the count text lags behind the table)" width="95%"><br><sub>📸 Five tags on Docker Hub (the count text lags behind the table)</sub></p>

<p align="center"><img src="docs/screenshots/step8g-v2-failure.png" alt="❌ Container is Up, but curl fails. Logs show port 5001" width="95%"><br><sub>📸 ❌ Container is Up, but curl fails. Logs show port 5001</sub></p>

<p align="center"><img src="docs/screenshots/step8h-browser-v2-failure.png" alt="❌ Browser: ERR_EMPTY_RESPONSE" width="95%"><br><sub>📸 ❌ Browser: ERR_EMPTY_RESPONSE</sub></p>

✅ **Result:** `docker ps` said **Up**, but the app did not answer:

```text
curl: (56) Recv failure: Connection reset by peer
Running on http://172.17.0.2:5001
```

**Root cause:** Docker forwarded to container port 5000, while the app listened on 5001.

---

### Step 9 · Roll back to v1, then fix the code

**Why:** Restore service first, fix second.

**What we do in this step:**

1. Remove the broken v2 container.
2. Run v1 again.
3. Fix the port in the code and commit.

```bash
docker stop api && docker rm api
docker run -d --name api -p 5000:5000 $DH/flask-api:v1
docker ps
curl localhost:5000
docker logs api

sed -i 's/port=5001/port=5000/' app.py
cat app.py
cd ~/docker-optimize-rollback
git add .
git commit -m "fix: restore app port to 5000 after v2 rollback"
git log --oneline
```

<p align="center"><img src="docs/screenshots/step9a-rollback-to-v1.png" alt="⏪ Rollback to v1" width="95%"><br><sub>📸 ⏪ Rollback to v1</sub></p>

<p align="center"><img src="docs/screenshots/step9b-logs-after-rollback.png" alt="Logs show port 5000 and HTTP 200" width="95%"><br><sub>📸 Logs show port 5000 and HTTP 200</sub></p>

<p align="center"><img src="docs/screenshots/step9c-browser-v1-back.png" alt="Service is back" width="95%"><br><sub>📸 Service is back</sub></p>

<p align="center"><img src="docs/screenshots/step9d-fix-port-and-commit.png" alt="Port fixed and committed" width="95%"><br><sub>📸 Port fixed and committed</sub></p>

<p align="center"><img src="docs/screenshots/step9e-git-log-and-running.png" alt="History, with v1 still running" width="95%"><br><sub>📸 History, with v1 still running</sub></p>

✅ **Result:** Service returned with no rebuild and no code change. The fix went into Git as `064e9c6`.

---

### Step 10 · Document and push to GitHub

**Why:** Code and documentation belong together. A stopped container can be started again later.

**What we do in this step:**

1. Stop the container.
2. Commit the README.
3. Push the project to GitHub.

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

<p align="center"><img src="docs/screenshots/step10a-commit-readme.png" alt="README committed" width="95%"><br><sub>📸 README committed</sub></p>

<p align="center"><img src="docs/screenshots/step10b-git-push.png" alt="Pushing to GitHub" width="95%"><br><sub>📸 Pushing to GitHub</sub></p>

<p align="center"><img src="docs/screenshots/step10c-push-complete.png" alt="Branch main is on GitHub" width="95%"><br><sub>📸 Branch main is on GitHub</sub></p>

✅ **Result:** The project is published.

---

<p align="center"><img src="docs/banners/parta.svg" alt="Practical A: Containers" width="100%"></p>

## 📦 Practical A: two containers from one image

### A1 · Run two containers

**Why:** One image can run many containers. They can share a container port, but each needs its own host port.

**What we do in this step:**

1. Run two containers from the v1 image on two ports.
2. Test both.

```bash
docker ps
docker images
docker run -d --name api -p 5000:5000 $DH/flask-api:v1     # name conflict
docker rm api
docker run -d --name api  -p 5000:5000 $DH/flask-api:v1
docker run -d --name api2 -p 5001:5000 $DH/flask-api:v1
docker ps
curl localhost:5000
curl localhost:5001
```

<p align="center"><img src="docs/screenshots/partA1-name-conflict.png" alt="❌ The stopped api container still owned the name" width="95%"><br><sub>📸 ❌ The stopped api container still owned the name</sub></p>

<p align="center"><img src="docs/screenshots/partA2-fix-and-two-containers.png" alt="Removed it and started both" width="95%"><br><sub>📸 Removed it and started both</sub></p>

<p align="center"><img src="docs/screenshots/partA3-both-running-curl.png" alt="Both Up, both answer" width="95%"><br><sub>📸 Both Up, both answer</sub></p>

<p align="center"><img src="docs/screenshots/partA5-browser-5000-v1.png" alt="Port 5000" width="95%"><br><sub>📸 Port 5000</sub></p>

<p align="center"><img src="docs/screenshots/partA6-browser-5001-v1.png" alt="Port 5001" width="95%"><br><sub>📸 Port 5001</sub></p>

✅ **Result:** Two independent containers from one v1 image.

---

### A2 · Look inside with docker exec

**Why:** Debug a running container without stopping it.

**What we do in this step:**

1. Open a shell inside the running container.
2. Check the folder, user and Python version.

```bash
docker exec -it api /bin/bash
pwd
ls
whoami
python --version
ping -c 1 localhost
exit
docker exec api cat app.py
docker exec api2 whoami
docker exec api2 ls /app
```

<p align="center"><img src="docs/screenshots/partA4-docker-exec.png" alt="Inside the container" width="95%"><br><sub>📸 Inside the container</sub></p>

<p align="center"><img src="docs/screenshots/partA7-exec-one-line.png" alt="One-line commands without logging in" width="95%"><br><sub>📸 One-line commands without logging in</sub></p>

✅ **Result:** Working folder `/app`, user `root` (the Dockerfile has no `USER` line), Python 3.10.22. `ping` is not installed in the slim image.

---

### A3 · Save the notes to GitHub

**Why:** Keep a record next to the code.

**What we do in this step:**

1. Write your notes in the docs folder.
2. Commit and push them.

```bash
git add docs/part-a-two-containers-exec.md
git commit -m "Add Part A notes: two containers and docker exec"
git push
```

<p align="center"><img src="docs/screenshots/partA8-commit-and-push.png" alt="Commit and push" width="95%"><br><sub>📸 Commit and push</sub></p>

<p align="center"><img src="docs/screenshots/partA9-git-history.png" alt="Git history" width="95%"><br><sub>📸 Git history</sub></p>

✅ **Result:** Commit `b26fe51`. [Read the notes](docs/part-a-two-containers-exec.md).

---

<p align="center"><img src="docs/banners/partb.svg" alt="Practical B: Instructions" width="100%"></p>

## ⚙️ Practical B: CMD vs ENTRYPOINT and COPY vs ADD

### B1 · CMD is a default you can replace

**Why:** Anything typed after the image name replaces CMD.

**What we do in this step:**

1. Check the CMD line in the Dockerfile.
2. Run the image with a different command.

```bash
grep -n -E "CMD|ENTRYPOINT" Dockerfile.multistage
docker run --rm $DH/flask-api:v1 python --version
docker run --rm $DH/flask-api:v1 ls /app
```

<p align="center"><img src="docs/screenshots/partB1-cmd-override.png" alt="CMD replaced, then Dockerfile.entrypoint created" width="95%"><br><sub>📸 CMD replaced, then Dockerfile.entrypoint created</sub></p>

✅ **Result:** Both commands ran instead of the Flask app.

---

### B2 · ENTRYPOINT stays fixed

**Why:** Words typed after the image name are added to ENTRYPOINT.

**What we do in this step:**

1. Create a Dockerfile with ENTRYPOINT.
2. Build it and test three ways.

```bash
sed 's/^CMD .*/ENTRYPOINT ["python"]\nCMD ["app.py"]/' Dockerfile.multistage > Dockerfile.entrypoint
grep -n -E "CMD|ENTRYPOINT" Dockerfile.entrypoint
docker build -f Dockerfile.entrypoint -t flask-entry .
docker run --rm flask-entry --version
docker run --rm flask-entry ls /app
docker run -d --name api3 -p 5002:5000 flask-entry
docker ps
curl localhost:5002
docker rm -f api3
```

<p align="center"><img src="docs/screenshots/partB2-build-entrypoint.png" alt="flask-entry built" width="95%"><br><sub>📸 flask-entry built</sub></p>

<p align="center"><img src="docs/screenshots/partB3-entrypoint-test.png" alt="--version works, ls fails, default run starts the app" width="95%"><br><sub>📸 --version works, ls fails, default run starts the app</sub></p>

<p align="center"><img src="docs/screenshots/partB4-browser-5002.png" alt="App on port 5002" width="95%"><br><sub>📸 App on port 5002</sub></p>

<p align="center"><img src="docs/screenshots/partB5-remove-api3.png" alt="Test container removed" width="95%"><br><sub>📸 Test container removed</sub></p>

✅ **Result:** `ls /app` failed with `can't open file '/app/ls'`, because Docker ran `python ls /app`. The answer says **v2** because this image was built from the current code, which keeps the new message.

---

### B3 · COPY vs ADD

**Why:** COPY copies files as they are. ADD also unpacks a local archive.

**What we do in this step:**

1. Make a small archive.
2. Use COPY and ADD on it.
3. Compare the results.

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

<p align="center"><img src="docs/screenshots/partB6-copy-add-files.png" alt="Preparing the files" width="95%"><br><sub>📸 Preparing the files</sub></p>

<p align="center"><img src="docs/screenshots/partB7-copy-vs-add-result.png" alt="COPY kept the archive packed, ADD unpacked it" width="95%"><br><sub>📸 COPY kept the archive packed, ADD unpacked it</sub></p>

✅ **Result:** I use **COPY** by default, and **ADD** only when a local archive must be unpacked.

---

<p align="center"><img src="docs/banners/trouble.svg" alt="Troubleshooting Log" width="100%"></p>

## 🛠 Troubleshooting log

| # | Problem | How I found it | Cause | Fix | Lesson |
|---|---|---|---|---|---|
| 1 | `push access denied ... insufficient_scope` | Image names showed `your_jhansi977` | A placeholder prefix stayed in `$DH` | `docker info`, correct `$DH`, re-tag, push | Check variables and image names before pushing |
| 2 | v2 was **Up** but did not answer | `curl`, then `docker logs api` | App on 5001, mapping to 5000 | Rolled back to v1, then fixed the code | A running container is not always a working app |
| 3 | `container name "/api" is already in use` | Error from `docker run` | Stopped container still existed | `docker rm api` | Stopping does not remove a container |

`latest` moved to v2 when I pushed it, so it still points to the broken release. Deploy a fixed tag such as `v1` or a Git SHA, not `latest`.

---
<p align="center"><img src="docs/banners/results.svg" alt="Results" width="100%"></p>

## 🏁 Results

| Measure | Outcome |
|---|---|
| Image size | 1.72 GB → 190 MB (about 89% smaller) |
| Tags on Docker Hub | `v1`, `v2`, `latest`, `7f38730`, `5729d8e` |
| Failure handled | Port mismatch found from logs |
| Recovery | Rolled back to `v1` without a rebuild |

**Skills:** Dockerfile writing · image optimization · multi-stage builds · tagging strategy · Docker Hub · port mapping · `docker exec` · log-based troubleshooting · rollback · Git and GitHub

---

<p align="center"><b>Jhansi Bukke · DevOps Engineer</b><br>
<sub>Sample app and base Dockerfile from my trainer's repository: <a href="https://github.com/ankit20000/Docker">ankit20000/Docker</a></sub></p>
