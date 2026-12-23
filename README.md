# Dockerized Service Deployment

A minimal Node.js + Express service containerized with Docker and deployed to an Azure VM via GitHub Actions and GitHub Container Registry (GHCR). Every push to `main` builds a new image, pushes it to GHCR, and redeploys the container with secrets injected at runtime.

Based on the [roadmap.sh Dockerized Service Deployment](https://roadmap.sh/projects/dockerized-service-deployment) project.

**Sections:** [Tech Stack](#tech-stack) · [API](#api) · [Architecture](#architecture) · [Prerequisites](#prerequisites) · [Local Development](#local-development) · [Azure Setup](#azure-setup) · [CI/CD Pipeline](#cicd-pipeline) · [Verification](#verification) · [Security Notes](#security-notes) · [Troubleshooting](#troubleshooting) · [Cleanup](#cleanup)

---

## Tech Stack

| Component | Technology | Why it's used |
| --- | --- | --- |
| **Runtime** | Node.js 22 | Lightweight JS runtime with built-in `--env-file` support for local runs and `node:crypto` (`timingSafeEqual`) for credential checks |
| **Web framework** | Express 5 | Minimal HTTP routing and middleware for the `/` and `/secret` endpoints |
| **Container** | Docker (`node:22-alpine`) | Packages the app and dependencies into a small, reproducible image that runs the same locally and on the VM |
| **Registry** | GitHub Container Registry (GHCR) | Integrated with the GitHub repo, authenticating via `GITHUB_TOKEN` with no separate registry setup |
| **Hosting** | Azure VM (Ubuntu Server 24.04 LTS) | Gives full control over Docker on a standard Linux server and is available through Azure for Students |
| **Firewall** | Azure NSG | Exposes only the required inbound ports (SSH `22` and app `3000`) |
| **CI/CD** | GitHub Actions | Automates build, push, and deploy on every push to `main` without external CI tools |
| **Remote deploy** | SSH (`appleboy/ssh-action`) | Securely runs container pull/restart commands on the VM using key-based authentication |

---

## API

| Endpoint | Auth | Response |
| --- | --- | --- |
| `GET /` | None | `200 OK` — `Hello, world!` |
| `GET /secret` | Basic Auth | `200 OK` — value of `SECRET_MESSAGE` |
| `GET /secret` | Missing / invalid | `401 Unauthorized` with `WWW-Authenticate: Basic realm="Restricted Area"` |

---

## Architecture

```mermaid
flowchart LR
    Dev["git push main"] --> Actions["GitHub Actions"]
    Actions -->|"docker push"| GHCR[("GHCR<br/>node-service1:latest")]
    Actions -->|"SSH + docker run"| VM["Azure VM<br/>Ubuntu 24.04"]
    GHCR -->|"docker pull"| VM
    VM --> App["Container: node-service<br/>:3000"]
    Client["Browser / curl"] -->|"HTTP :3000"| NSG["Azure NSG<br/>Allow TCP 3000"]
    NSG --> App
    Secrets["GitHub Secrets"] -.->|"runtime env vars"| Actions
```

| File | Purpose |
| --- | --- |
| [`index.js`](index.js) | Express server on port `3000` with `/` and Basic Auth-protected `/secret` (uses `crypto.timingSafeEqual`) |
| [`Dockerfile`](Dockerfile) | Production image from `node:22-alpine` using cached `npm ci --omit=dev` |
| [`.dockerignore`](.dockerignore) | Excludes `.env`, `.git`, and `node_modules` from the build context |
| [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) | Builds and pushes the image to GHCR, then redeploys the container on the VM over SSH |

---

## Prerequisites

- GitHub repository with Actions enabled and permission to manage repository secrets
- Azure subscription (this setup uses **Azure for Students**)
- SSH client and key pair (generated during VM creation)
- Docker Desktop or Docker Engine (for local container testing)
- Node.js 22 (optional, for running without Docker)

---

## Local Development

### Run with Node.js

Create a `.env` file in the project root (do not commit it):

```ini
SECRET_MESSAGE=This is a secret message
USERNAME=admin
PASSWORD=******
```

```bash
npm ci
node --env-file=.env index.js
```

### Run with Docker

Stop any local Node process on port `3000`, then build and start the container:

```bash
docker build -t node-service1:latest .
docker run -d --name node-service -p 3000:3000 --env-file .env node-service1:latest
```

`Dockerfile` copies `package*.json` before `index.js` so Docker can cache the `npm ci --omit=dev` layer. `.env` is passed at runtime via `--env-file` and never baked into the image.

<img src="docs/screenshots/building_docker_image.png" alt="Docker build completing for node-service1:latest" width="700">

<img src="docs/screenshots/container_creation.png" alt="Container running from node-service1:latest on port 3000" width="700">

Test locally:

```bash
curl http://localhost:3000/
curl -u admin:replace-me-too http://localhost:3000/secret
```

---

## Azure Setup

### 1. Create a resource group

Group all project resources together so cleanup is a single delete.

| Setting | Value |
| --- | --- |
| Subscription | Azure for Students |
| Resource group | `node-project` |
| Region | South Central India (labeled **India South Central** in the resource list) |

<img src="docs/screenshots/creating_resource_group.png" alt="Creating the node-project resource group" width="680">

> South Central India was selected based on region availability in Azure for Students. Any region available on your subscription works.

### 2. Create the Ubuntu VM

- **Image:** Ubuntu Server 24.04 LTS (x64, Gen 2)
- **Authentication:** SSH public key (generated RSA pair `node-server-key`, downloaded as `node-project-VM_key.pem`)
- **Username:** `azureuser`
- **Inbound ports:** SSH (`22`) only
- **Size:** smallest available size on your subscription

| Basics | SSH key | Inbound ports |
| --- | --- | --- |
| <img src="docs/screenshots/creating_vm_config1.png" alt="VM basics configuration" width="250"> | <img src="docs/screenshots/creating_vm_config2.png" alt="VM SSH public key configuration" width="250"> | <img src="docs/screenshots/creating_vm_config3.png" alt="VM inbound port rule for SSH" width="250"> |

Save the downloaded `.pem` private key securely (never commit it) and note the public IP from the VM's **Overview** page. Screenshots below use `<VM_PUBLIC_IP>` from the original deployment (`172.198.163.220`).

| Deployment complete | Resource list |
| --- | --- |
| <img src="docs/screenshots/vm-deployed.png" alt="Azure VM deployment complete" width="330"> | <img src="docs/screenshots/vm_created.png" alt="VM listed in the resource group" width="330"> |

<img src="docs/screenshots/vm_overview.png" alt="Azure VM overview page" width="700">

### 3. Open port 3000 in the NSG

Add an inbound security rule to the VM's Network Security Group (NSG):

| Field | Value |
| --- | --- |
| Source | `Any` |
| Destination port ranges | `3000` |
| Protocol | `Any` (or `TCP`) |
| Action | `Allow` |
| Priority | `310` |
| Name | `portdestination` |

| Add inbound rule | Rules configured |
| --- | --- |
| <img src="docs/screenshots/adding_destination_port.png" alt="Adding inbound rule for port 3000" width="300"> | <img src="docs/screenshots/port_destination_added.png" alt="Inbound rules showing ports 22 and 3000" width="430"> |

### 4. Install Docker on the VM

Connect over SSH:

```bash
chmod 400 ~/Downloads/node-project-VM_key.pem
ssh -i ~/Downloads/node-project-VM_key.pem azureuser@<VM_PUBLIC_IP>
```

Update packages, install Docker, and grant `azureuser` access without `sudo`:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io
sudo usermod -aG docker $USER
newgrp docker
docker --version
```

<img src="docs/screenshots/ssh_into_vm.png" alt="SSH into the Azure VM" width="680">

<img src="docs/screenshots/updating_upgrading_vm.png" alt="Updating and upgrading VM packages" width="680">

<img src="docs/screenshots/installing-docker.png" alt="Installing Docker on Ubuntu" width="680">

<img src="docs/screenshots/docker_installed_perms.png" alt="Verifying Docker without sudo" width="680">

---

## CI/CD Pipeline

### 1. Workflow permissions

In GitHub, go to **Settings → Actions → General → Workflow permissions** and select **Read and write permissions**. The workflow file also explicitly sets `contents: read` and `packages: write`.

<img src="docs/screenshots/editing_workflow_perms.png" alt="GitHub Actions workflow permissions set to read and write" width="680">

### 2. Repository secrets

Go to **Settings → Secrets and variables → Actions** and add:

| Secret | Value | Container env var |
| --- | --- | --- |
| `AZURE_HOST` | VM public IP address (or DNS name) | — (SSH host) |
| `AZURE_USER` | `azureuser` | — (SSH user) |
| `AZURE_SSH_KEY` | Full contents of the `.pem` file (including `BEGIN`/`END` lines) | — (SSH key) |
| `SECRET_MESSAGE` | Message returned by `GET /secret` | `SECRET_MESSAGE` |
| `BASIC_USER` | Basic Auth username | `USERNAME` |
| `BASIC_PASS` | Basic Auth password | `PASSWORD` |

> `index.js` reads `process.env.USERNAME` and `process.env.PASSWORD`. The workflow maps `BASIC_USER` and `BASIC_PASS` onto those names at `docker run`.

<img src="docs/screenshots/creating_secrets.png" alt="Repository secrets configured in GitHub" width="680">

### 3. Deploy workflow

[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) runs on every push to `main`:

1. Logs in to GHCR with `GITHUB_TOKEN`, builds the image, and pushes `ghcr.io/sidhesh300/node-service1:latest`.
2. Connects to the VM via `appleboy/ssh-action@v1.2.0`, pulls the latest image, removes the old `node-service` container, and starts a new one with secrets injected as environment variables.

> If you fork this repo, replace `ghcr.io/sidhesh300/node-service1:latest` with your own lowercase GHCR path (`ghcr.io/<username>/<image>:latest`) in both steps.

```yaml
- name: Deploy to Azure VM
  uses: appleboy/ssh-action@v1.2.0
  with:
    host: ${{ secrets.AZURE_HOST }}
    username: ${{ secrets.AZURE_USER }}
    key: ${{ secrets.AZURE_SSH_KEY }}
    script: |
      IMAGE="ghcr.io/sidhesh300/node-service1:latest"
      echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u ${{ github.actor }} --password-stdin
      docker pull $IMAGE
      docker rm -f node-service || true
      docker run -d --name node-service -p 3000:3000 \
        -e SECRET_MESSAGE="${{ secrets.SECRET_MESSAGE }}" \
        -e USERNAME="${{ secrets.BASIC_USER }}" \
        -e PASSWORD="${{ secrets.BASIC_PASS }}" \
        $IMAGE
```

Push to `main` to trigger a deployment (updating a secret alone does not trigger a run — re-run the workflow manually if needed):

```bash
git push origin main
```

<img src="docs/screenshots/github_actions_success.png" alt="GitHub Actions deploy workflow passing" width="360">

---

## Verification

```bash
BASE="http://<VM_PUBLIC_IP>:3000"
curl "$BASE/"                                       # Hello, world!
curl -i "$BASE/secret"                              # 401 Unauthorized
curl -u "<BASIC_USER>:<BASIC_PASS>" "$BASE/secret"  # SECRET_MESSAGE
```

<img src="docs/screenshots/final_page.png" alt="Browser showing Hello, world! from the deployed VM" width="680">

<img src="docs/screenshots/final_page_accessing_secret.png" alt="Browser Basic Auth prompt on /secret" width="560">

<img src="docs/screenshots/final_secret_msg.png" alt="Browser showing the secret message after authenticating" width="680">

---

## Security Notes

- **Secrets stay out of the image:** `.dockerignore` excludes `.env`, `.git`, and `node_modules`. Credentials are injected only at container start via `--env-file` (local) or `-e` (CI/CD).
- **Keep `.env` out of Git:** Add `.env` (and `node_modules/`, `.DS_Store`) to a `.gitignore` so secrets are never committed accidentally.
- **Timing-safe comparison:** `safeCompare()` in `index.js` checks buffer lengths and compares credentials with `crypto.timingSafeEqual()`.
- **HTTP only:** Port `3000` serves plain HTTP, so Basic Auth credentials are only Base64-encoded in transit. Terminate TLS behind a reverse proxy (e.g., Caddy or Nginx) for any real deployment.
- **Secret handling in CI/CD:** On a real server, avoid passing secrets directly through `-e` (visible via `docker inspect`) or interpolating secrets inline in shell scripts; prefer `envs:` / a secret manager, and consider `--restart unless-stopped` and `set -e` in the SSH script.

---

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| GHCR login or push fails in Actions | Missing package write scope | Set **Workflow permissions** to **Read and write** and keep `packages: write`. |
| SSH fails with `Permission denied (publickey)` | Wrong host, user, or key | Verify `AZURE_HOST`, `AZURE_USER` (`azureuser`), and full contents of `AZURE_SSH_KEY`. |
| SSH times out | VM stopped or port `22` blocked | Start the VM and check that the NSG allows port `22`. |
| Workflow passes, browser times out | Port `3000` blocked or container crashed | Confirm the NSG allows TCP `3000` and inspect `docker ps` / `docker logs` on the VM. |
| `docker: permission denied` on VM | User not in `docker` group | Run `sudo usermod -aG docker $USER`, then run `newgrp docker` or reconnect. |
| `/secret` returns `401` with valid credentials | Secret mismatch | Confirm `BASIC_USER` / `BASIC_PASS` (mapped to `USERNAME` / `PASSWORD`) and redeploy. |
| `/secret` returns an empty `200` | `SECRET_MESSAGE` not set | Add the `SECRET_MESSAGE` secret and re-run the workflow. |

Useful commands on the VM:

```bash
docker ps -a
docker logs --tail 50 node-service
curl -i http://localhost:3000/
```

---

## Cleanup

Delete the `node-project` resource group to remove the VM, public IP, NIC, NSG, VNet, and SSH key resource (`NetworkWatcherRG` is managed by Azure):

<img src="docs/screenshots/cleaning_up.png" alt="Resources inside the node-project resource group" width="700">

```bash
az group delete --name node-project --yes --no-wait
```

You can also delete the `node-service1` package from GHCR if no longer needed.
