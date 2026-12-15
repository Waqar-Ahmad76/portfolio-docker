# Portfolio Website on AWS EC2 with Nginx inside Docker

A hands-on Cloud & DevOps lab: deploying a static portfolio website on an AWS EC2 Ubuntu server, served by **Nginx running inside a Docker container**. The site files and a `Dockerfile` live on **GitHub**; the server only **pulls** the repo, **builds** a custom image on top of the official `nginx:alpine` image, and **runs** it as a container with port mapping.

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Container-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Web%20Server-009639?logo=nginx&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Source-181717?logo=github&logoColor=white)

---
**LinkedIn Post** [Here](https://lnkd.in/p/dUxyYrtt)

## Table of Contents

- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Step 1 – Prepare the Repository on GitHub](#step-1--prepare-the-repository-on-github)
- [Step 2 – Add the Dockerfile and .dockerignore](#step-2--add-the-dockerfile-and-dockerignore)
- [Step 3 – Launch the EC2 Instance](#step-3--launch-the-ec2-instance)
- [Step 4 – Install Docker and Git](#step-4--install-docker-and-git)
- [Step 5 – Clone the Repo and Build the Image](#step-5--clone-the-repo-and-build-the-image)
- [Step 6 – Run the Container](#step-6--run-the-container)
- [Step 7 – Update Workflow](#step-7--update-workflow)
- [Verifying What's Inside the Image](#verifying-whats-inside-the-image)
- [Screenshots](#screenshots)
- [Troubleshooting](#troubleshooting)
- [Key Learnings](#key-learnings)
- [Acknowledgments](#acknowledgments)

---

## Architecture

```
  Developer (browser)
     │  edits files / commits on GitHub
     ▼
  GitHub Repository  (index.html, assets, Dockerfile, .dockerignore)
     │
     │  git clone / git pull   (pull-only, no pushes from the server)
     ▼
  Ubuntu EC2 Instance
  ┌──────────────────────────────────────────────┐
  │ ~/portfolio-docker   (build context)         │
  │        │ docker build                        │
  │        ▼                                     │
  │ Image: portfolio  (nginx:alpine + site files)│
  │        │ docker run -p 80:80                 │
  │        ▼                                     │
  │ ┌──────────────────────────────────────────┐ │
  │ │ Container: portfolio                     │ │
  │ │  Nginx :80 → /usr/share/nginx/html       │ │
  │ └──────────────────────────────────────────┘ │
  └──────────────────────────────────────────────┘
     ▲
     │  Security Group (22 / 80)
     │
  Browser  →  http://<EC2_PUBLIC_IP>
```

---

## Tech Stack

| Component        | Purpose                                                   |
|------------------|-----------------------------------------------------------|
| GitHub           | Source of truth for site files and the Dockerfile         |
| AWS EC2 (Ubuntu) | Virtual server that builds and runs the container         |
| Security Groups  | Instance-level firewall rules (inbound and outbound)      |
| Docker           | Builds the image and runs the container                   |
| nginx:alpine     | Lightweight official base image with Nginx preinstalled   |
| Nginx            | Web server serving the static portfolio inside the container |

---

## Prerequisites

- An AWS account
- A GitHub account and a static HTML/CSS/JS portfolio template
- An SSH client and the EC2 key pair (`.pem` file)
- Basic familiarity with the Linux terminal and Git

---

## Step 1 – Prepare the Repository on GitHub

GitHub allows only **one fork of a repository per account**. Since the template was already forked for an earlier project, a fresh, independent copy was created using the **GitHub Importer**:

1. Go to **github.com/new/import**.
2. Paste the URL of the **original** template repository.
3. Name the new repository (e.g. `portfolio-docker`) and click **Begin import**.

> Alternatives: the **Use this template** button (if the original repo is marked as a template), or a separate branch in the existing fork.

Make sure `index.html` sits at the **root** of the repository.

---

## Step 2 – Add the Dockerfile and .dockerignore

All files are written directly on GitHub (**Add file → Create new file**). The server never pushes code back.

**`Dockerfile`**

```dockerfile
# Start from the official Nginx image (alpine = small, lightweight version)
FROM nginx:alpine

# Remove Nginx's default welcome page
RUN rm -rf /usr/share/nginx/html/*

# Copy the portfolio files into the folder Nginx serves from
COPY . /usr/share/nginx/html

# Document that the container listens on port 80
EXPOSE 80
```

| Instruction | What it does |
|---|---|
| `FROM nginx:alpine` | Uses an image that already has Nginx installed and configured |
| `RUN rm -rf ...` | Deletes the default "Welcome to nginx!" page inside the image |
| `COPY . /usr/share/nginx/html` | Copies files **from the build context on the host into the image's** web root |
| `EXPOSE 80` | Documentation only; the real port publishing happens with `-p` |

No `CMD` is needed: the base image already starts Nginx in the foreground.

**`.dockerignore`**

```
.git
.github
Dockerfile
.dockerignore
README.md
```

This keeps non-website files (like Git history) out of the image, so Nginx never serves them publicly.

---

## Step 3 – Launch the EC2 Instance

1. In the AWS Console, go to **EC2 → Launch instance**.
2. Choose an **Ubuntu Server** AMI and a free-tier eligible instance type (e.g. `t2.micro` / `t3.micro`).
3. Create or select a key pair for SSH access.
4. In **Network settings**, click **Edit** to reveal the security group **name** field, choose **Create security group**, and give it a meaningful name (e.g. `portfolio-web-sg`).
5. Configure the **inbound rules**:

| Type | Protocol | Port | Source          | Reason                  |
|------|----------|------|-----------------|-------------------------|
| SSH  | TCP      | 22   | My IP only      | Restricted admin access |
| HTTP | TCP      | 80   | 0.0.0.0/0       | Web traffic to Nginx    |

6. Confirm the **outbound rules** allow internet access (needed for `apt`, `git clone`, and pulling the base image):

| Type        | Protocol | Port | Destination |
|-------------|----------|------|-------------|
| All traffic | All      | All  | 0.0.0.0/0   |

7. Launch the instance and note its **Public IPv4 address**.

> Security groups created in the launch wizard are **separate, persistent resources**. They survive instance termination and can be reused or deleted later from **EC2 → Security Groups**.

Connect over SSH:

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
```

---

## Step 4 – Install Docker and Git

```bash
sudo apt update
sudo apt install -y docker.io git
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
```

Log out and SSH back in so the `docker` group membership takes effect, then verify:

```bash
docker --version
docker ps
```

`docker ps` should show an empty table with column headers (no permission errors).

---

## Step 5 – Clone the Repo and Build the Image

```bash
git clone https://github.com/<your-username>/portfolio-docker.git
cd portfolio-docker
ls
```

`ls` should list `index.html`, `Dockerfile`, and the site assets.

Build the image:

```bash
docker build -t portfolio .
docker images
```

- `-t portfolio` names (tags) the image.
- `.` is the **build context**: the folder whose files `COPY` can see.

---

## Step 6 – Run the Container

**Option A – one command (`docker run` = create + start):**

```bash
docker run -d --name portfolio -p 80:80 --restart unless-stopped portfolio
```

**Option B – two steps:**

```bash
docker create --name portfolio -p 80:80 portfolio
docker start portfolio
docker update --restart unless-stopped portfolio
```

| Flag | Meaning |
|---|---|
| `-d` | Run in the background (detached); `docker start` already does this by default |
| `--name portfolio` | Gives the container a fixed name |
| `-p 80:80` | Maps port 80 on the EC2 host to port 80 in the container |
| `--restart unless-stopped` | Brings the container back after an instance reboot |

Verify:

```bash
docker ps
curl localhost
```

The `PORTS` column should show `0.0.0.0:80->80/tcp`. Then open:

```
http://<EC2_PUBLIC_IP>
```

---

## Step 7 – Update Workflow

Changes are made **on GitHub only**. On the server:

```bash
cd ~/portfolio-docker
git pull
docker build -t portfolio .
docker rm -f portfolio
docker run -d --name portfolio -p 80:80 --restart unless-stopped portfolio
```

The image holds its **own copy** of the files from build time, so changes appear only after rebuilding the image and replacing the container.

---

## Verifying What's Inside the Image

The Dockerfile is not a script that changes the server; it produces a self-contained image. These commands prove it:

```bash
# List the site files inside the image (throwaway container)
docker run --rm portfolio ls /usr/share/nginx/html

# Show the layers, including the COPY step
docker history portfolio
```

Even if the cloned project folder is moved or deleted, the running container keeps serving the site, because it runs from the image, not from the folder.

---

## Screenshots

> Place the images in a `screenshots/` folder in the repository (rename the paths below if your file names differ).

### 1. Container Running (`docker ps`)
<img width="1920" height="967" alt="Screenshot From 2026-12-14 21-56-42" src="https://github.com/user-attachments/assets/9789cbba-fc9e-4e45-ab93-b2161a6e3331" />


### 2. Portfolio Live at the EC2 Public IP
<img width="1920" height="1033" alt="Screenshot From 2026-12-14 21-54-50" src="https://github.com/user-attachments/assets/b7e7d19a-8a52-458b-9a0d-c6c277c30d7e" />



---

## Troubleshooting

| Problem | Likely Cause / Fix |
|---|---|
| `Package 'docker.io' has no installation candidate` | Package lists are empty; run `sudo apt update` first and check it finishes without errors. If needed: `sudo add-apt-repository -y universe` |
| `apt update` shows `connection timed out` on IPv4 addresses | Outbound traffic is blocked; add an outbound rule **All traffic → 0.0.0.0/0** to the security group |
| `Network is unreachable` on IPv6 addresses | Harmless if the instance has no IPv6; apt falls back to IPv4 |
| `Unit docker.service does not exist` / `group 'docker' does not exist` | Docker was never installed; fix the apt issue above first |
| `permission denied ... docker.sock` | Log out and SSH back in after `usermod -aG docker ubuntu` |
| `unknown shorthand flag: 'd' in -d` | `docker start` doesn't take `-d`/`-p`; use `docker run`, or `docker start <name>` for an existing container |
| `Conflict. The container name "/portfolio" is already in use` | Remove the old one: `docker rm -f portfolio` |
| `port is already allocated` / `address already in use` | Something else is on port 80 (e.g. a host-level Nginx); stop it or map another port like `-p 8080:80` and open it in the security group |
| Site shows "Welcome to nginx!" | `index.html` isn't at the repo root, or the default page wasn't removed |
| Changes on GitHub don't appear | Run `git pull`, rebuild the image, and replace the container |
| Site doesn't load in browser but `curl localhost` works | Security group is missing the inbound HTTP (80) rule; use `http://`, not `https://` |

Useful logs:

```bash
docker logs portfolio
docker logs -f portfolio
docker inspect portfolio
```

---

## Key Learnings

- The difference between managed static hosting (GitHub Pages) and running your own web server (Nginx)
- How a Dockerfile builds a **portable image**: `COPY` moves files from the build context **into the image**, not onto the server
- How the official `nginx:alpine` image serves anything placed in `/usr/share/nginx/html`
- Port mapping (`-p host:container`) and how it connects the security group, the host, and the container
- `docker run` vs `docker create` + `docker start`, and restart policies
- Security groups are persistent, reusable resources with both **inbound** and **outbound** rules, and SSH working does not mean outbound access works
- A clean, pull-only deployment workflow: code lives on GitHub, the server only pulls and rebuilds

---

## Acknowledgments

Special thanks to **Pakistan Japan Centre**, **Plus W株式会社**, and **Hafiz Muhammad Umair Munir** for their support and guidance throughout this lab.

---

**Tags:** `AWS` `EC2` `Docker` `Nginx` `Containers` `GitHub` `Linux` `DevOps` `Cloud Engineering`
