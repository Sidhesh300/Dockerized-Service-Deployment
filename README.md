# Dockerized Service Deployment

> **Push to `main`. A fresh container goes live on Azure. No manual deploy steps.**

A tiny Node.js + Express service, packaged with Docker and shipped to an Azure VM by GitHub Actions. It serves a public greeting and a Basic Auth-protected secret whose value is injected at runtime.

[Source code](https://github.com/Sidhesh300/Dockerized-Service-Deployment) · [roadmap.sh project](https://roadmap.sh/projects/dockerized-service-deployment) · [Deploy workflow](.github/workflows/deploy.yml)

| Layer | Choice |
| --- | --- |
| **Runtime** | Node.js 22 · Express 5 |
| **Packaging** | Docker · `node:22-alpine` |
| **Registry** | GitHub Container Registry (GHCR) |
| **Cloud** | Azure VM · Ubuntu 24.04 · South Central India |
| **Delivery** | GitHub Actions → SSH → Docker |

**Jump to:** [What you will build](#what-you-will-build) · [Architecture](#architecture-at-a-glance) · [Prerequisites](#prerequisites) · [Walkthrough](#step-by-step-walkthrough) · [Secrets and security](#secrets-and-security) · [Troubleshooting](#verification-and-troubleshooting) · [What you practiced](#what-you-practiced)

---

## What you will build

One repository, one workflow, one VM.

- **A containerized API** with two routes: a public greeting and a protected secret.
- **An Azure VM** running Ubuntu 24.04 with Docker installed and port `3000` open.
- **A CI/CD pipeline** that builds the image, publishes it to GHCR, and redeploys the VM on every push to `main`.
- **A clean secrets pattern** where `.env` never enters the image and credentials are compared with `crypto.timingSafeEqual`.

| Route | Auth | Response |
| --- | --- | --- |
| `GET /` | None | `Hello, world!` |
| `GET /secret` | Basic Auth | The value of `SECRET_MESSAGE` |
| `GET /secret` with missing or wrong credentials | — | `401` plus a `WWW-Authenticate: Basic` challenge |

---

## Architecture at a glance

Two flows share one VM: the **deploy path** from GitHub to Azure, and the **request path** from a browser to the container.

```mermaid
flowchart LR
    Dev["git push to main"] --> Actions["GitHub Actions"]
    Actions -->|"docker push"| GHCR[("GHCR<br/>node-service1:latest")]
    Actions -->|"SSH + docker run"| VM["Azure VM<br/>Ubuntu 24.04"]
    GHCR -->|"docker pull"| VM
    VM --> App["Container: node-service<br/>:3000"]
    Browser["Browser / curl"] -->|"HTTP :3000"| NSG["Azure NSG<br/>allow TCP 3000"]
    NSG --> App
    Secrets["GitHub Secrets"] -.->|"injected at runtime"| Actions
```

| Component | Responsibility |
| --- | --- |
| `index.js` | Express app on port `3000`; two routes; Basic Auth middleware with a timing-safe compare |
| `Dockerfile` | Builds a small production image from `node:22-alpine` using `npm ci --omit=dev` |
| `.dockerignore` | Keeps `.env`, `.git`, and `node_modules` out of the Docker build context |
| `.github/workflows/deploy.yml` | On push to `main`: push the image to GHCR, then SSH into the VM and replace the container |
| Azure VM + NSG | Runs the container; the network security group allows SSH (`22`) for admin and TCP `3000` for the app |

---

## Prerequisites

- [ ] **GitHub repository** with Actions enabled and admin access to add secrets.
- [ ] **Azure subscription** — this walkthrough uses **Azure for Students**.
- [ ] **SSH client** and a key pair — Azure can generate one during VM creation.
- [ ] **Docker Desktop** or Docker Engine if you want to test the container locally.
- [ ] **Node.js 22** if you want to run the service without Docker.
- [ ] **A region available on your subscription** — here, South Central India.

> **Cost and region:** The demo VM was created in **South Central India** because it was one of the regions available on the Azure for Students tier. Use the smallest VM your subscription permits, and delete the resource group when you finish.

---

## Step-by-step walkthrough

Ten small steps. Each ends with a **Checkpoint**, so you always know whether to move on.

### Step 1: Run the service locally (optional)

Create a `.env` file in the repo root. Never commit it.

```ini
SECRET_MESSAGE=replace-me
USERNAME=admin
PASSWORD=replace-me-too
```

Start the app with Node 22's built-in env-file loader.

```bash
npm ci
node --env-file=.env index.js
```

> **Checkpoint:** `curl http://localhost:3000/` returns `Hello, world!`, and `curl -u admin:replace-me-too http://localhost:3000/secret` returns your message.

### Step 2: Containerize and test with Docker

The image is intentionally small and boring — in a good way.

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY index.js .

EXPOSE 3000

CMD ["node", "index.js"]
```

Copying `package*.json` before the source lets Docker cache the dependency layer. `npm ci --omit=dev` installs only what runtime needs. `.dockerignore` keeps `.env`, `.git`, and local `node_modules` out of the build context.

Stop the local Node process so port `3000` is free, then build and run the container.

```bash
docker build -t node-service1:latest .
docker run -d --name node-service -p 3000:3000 --env-file .env node-service1:latest
```

`--env-file` injects the secrets at runtime; they are not inside the image.

<img src="docs/screenshots/building_docker_image.png" alt="Docker build completing in 2.4 seconds and naming node-service1:latest" width="700">

<img src="docs/screenshots/container_creation.png" alt="Container running from node-service1:latest with port 3000 published" width="700">

> **Checkpoint:** `docker ps` shows `node-service` with `0.0.0.0:3000->3000/tcp`, and `curl http://localhost:3000/` returns `Hello, world!`.

### Step 3: Create the Azure resource group

Put every Azure resource for this project in one group so cleanup is a single delete.

| Setting | Value used in the demo |
| --- | --- |
| Subscription | Azure for Students |
| Resource group | `node-project` |
| Region | South Central India |

<img src="docs/screenshots/creating_resource_group.png" alt="Creating the node-project resource group under the Azure for Students subscription" width="680">

> **Why South Central India?** It was one of the regions available on the Azure for Students tier, so the VM was created there. In the final resource list Azure labels it **India South Central**, which is why the VNet is named `vnet-indiasouthcentral-1`. If your subscription offers a different region, any available region works — just keep the resource group and VM together.
>
> **Checkpoint:** `node-project` appears under **Resource groups**.

### Step 4: Create the Ubuntu VM

Create a Linux virtual machine with these choices.

- **Image:** Ubuntu Server 24.04 LTS (x64, Gen 2)
- **Authentication:** SSH public key; let Azure generate a new key pair (RSA, `node-server-key` in the demo)
- **Username:** `azureuser`
- **Inbound ports:** SSH (`22`) only — port `3000` comes later
- **Size:** any small size available on your student tier; this workload is tiny

| Basics | SSH key | Inbound ports |
| --- | --- | --- |
| <img src="docs/screenshots/creating_vm_config1.png" alt="VM basics: Ubuntu Server 24.04 LTS, x64, and an available region" width="250"> | <img src="docs/screenshots/creating_vm_config2.png" alt="SSH public key authentication with azureuser and a generated key pair" width="250"> | <img src="docs/screenshots/creating_vm_config3.png" alt="Inbound port rules allowing SSH on port 22" width="250"> |

When provisioning finishes, download the generated private key (saved as `node-project-VM_key.pem` in the demo) and copy the VM's public IP from the **Overview** page.

| Deployment complete | VM in the resource list |
| --- | --- |
| <img src="docs/screenshots/vm-deployed.png" alt="Azure deployment complete for node-project-VM" width="330"> | <img src="docs/screenshots/vm_created.png" alt="node-project-VM listed in the node-project resource group" width="330"> |

<img src="docs/screenshots/vm_overview.png" alt="VM overview showing the public IP address, Ubuntu 24.04, networking, and size" width="700">

> **Checkpoint:** Azure reports **Your deployment is complete**, and the VM's Overview page shows a public IP address and agent status **Ready**.
>
> `172.198.163.220` in the screenshots is the demo VM's IP. Yours will be different — use your own wherever you see `<VM_PUBLIC_IP>`.
>
> **Warning:** The downloaded `.pem` file is the private key to your server. Store it safely. Never commit it or paste it into the repository.

### Step 5: Open port 3000 in the network security group

Azure's NSG only allows SSH so far. Add one inbound rule for the app.

| Field | Value |
| --- | --- |
| Source | `Any` |
| Destination port ranges | `3000` |
| Protocol | `Any` (or `TCP`) |
| Action | `Allow` |
| Priority | `310` |
| Name | `portdestination` |

| Adding the rule | SSH and app rules in place |
| --- | --- |
| <img src="docs/screenshots/adding_destination_port.png" alt="Adding an inbound security rule for destination port 3000 with priority 310" width="300"> | <img src="docs/screenshots/port_destination_added.png" alt="Inbound rules showing SSH on port 22 and portdestination on port 3000" width="430"> |

> **Checkpoint:** The NSG's inbound rules list **SSH** on port `22` (priority `300`) and **portdestination** on port `3000` (priority `310`).
>
> **Tip:** Allowing port `3000` from `Any` is fine for a short-lived demo. For production, restrict the source or expose only HTTPS (`443`) through a reverse proxy.

### Step 6: Prepare the VM with SSH and Docker

From your laptop, lock down the key and connect.

```bash
chmod 400 ~/Downloads/node-project-VM_key.pem
ssh -i ~/Downloads/node-project-VM_key.pem azureuser@<VM_PUBLIC_IP>
```

Then run these commands on the VM.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io
sudo usermod -aG docker $USER
newgrp docker
docker --version
```

`usermod` adds `azureuser` to the `docker` group so Docker can be used without `sudo`. `newgrp docker` applies the new group to the current shell; future SSH sessions pick it up automatically.

<img src="docs/screenshots/ssh_into_vm.png" alt="SSH login to node-project-VM as azureuser after setting key permissions" width="680">

<img src="docs/screenshots/updating_upgrading_vm.png" alt="Updating and upgrading Ubuntu packages on the VM" width="680">

<img src="docs/screenshots/installing-docker.png" alt="Installing Docker on the VM with apt install docker.io" width="680">

<img src="docs/screenshots/docker_installed_perms.png" alt="Docker version check succeeding after adding azureuser to the docker group" width="680">

> **Checkpoint:** `docker --version` prints a version (Docker `29.1.3` in the demo) **without** `sudo`. If you still get a permission error, open a fresh SSH session.

### Step 7: Add GitHub Actions permissions and secrets

Two repository settings make the pipeline possible.

**1. Workflow permissions.** Go to **Settings → Actions → General → Workflow permissions** and select **Read and write permissions**. The workflow also declares its own narrower scopes: `contents: read` and `packages: write`.

<img src="docs/screenshots/editing_workflow_perms.png" alt="GitHub workflow permissions set to Read and write permissions" width="680">

**2. Repository secrets.** Go to **Settings → Secrets and variables → Actions** and add six secrets.

| Secret | Value | Used as |
| --- | --- | --- |
| `AZURE_HOST` | VM public IP address (or DNS name) | SSH target |
| `AZURE_USER` | `azureuser` | SSH user |
| `AZURE_SSH_KEY` | Entire private key contents, including the `BEGIN` and `END` lines | SSH authentication |
| `SECRET_MESSAGE` | Message returned by `/secret` | Runtime env `SECRET_MESSAGE` |
| `BASIC_USER` | Basic Auth username | Runtime env `USERNAME` |
| `BASIC_PASS` | Basic Auth password | Runtime env `PASSWORD` |

<img src="docs/screenshots/creating_secrets.png" alt="GitHub repository secrets list showing AZURE_HOST, AZURE_SSH_KEY, AZURE_USER, BASIC_PASS, BASIC_USER, and SECRET_MESSAGE" width="680">

> **Name check:** The app reads `process.env.USERNAME` and `process.env.PASSWORD` (`index.js:30`). The workflow maps the `BASIC_USER` and `BASIC_PASS` secrets onto those variables when it starts the container. If you inject `BASIC_USER` directly, `/secret` will keep returning `401`.
>
> **Checkpoint:** All six secrets appear under **Repository secrets**, and workflow permissions are set to **Read and write**. GitHub never shows a saved secret value again, so keep your own copy in a password manager.

### Step 8: Push to `main` and watch the pipeline deploy

The workflow in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) runs on every push to `main`. It has one job with two important steps.

1. **Build and push image** — logs in to GHCR with `GITHUB_TOKEN`, builds the image, and pushes `ghcr.io/sidhesh300/node-service1:latest`.
2. **Deploy to Azure VM** — uses `appleboy/ssh-action` to connect over SSH, pull the new image, remove the old container, and start a fresh one with runtime environment variables.

> **Using your own fork?** Replace `ghcr.io/sidhesh300/node-service1:latest` with your own image path (lowercase, for example `ghcr.io/<your-username>/node-service:latest`) in both the build step and the deploy script.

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

Trigger a deployment with a push to `main`.

```bash
git push origin main
```

Open **Actions → Deploy to Azure** and watch the run. The demo run finished in **36 seconds**.

<img src="docs/screenshots/github_actions_success.png" alt="GitHub Actions deploy job succeeded with Build and push image and Deploy to Azure VM steps passing" width="360">

> **Checkpoint:** `Build and push image` and `Deploy to Azure VM` both show green check marks, and the job says **succeeded**.
>
> **Tip:** Updating a secret alone does not trigger a workflow. Re-run the workflow or push another commit to `main`.
>
> **Trade-off:** `docker rm -f` followed by `docker run` causes a few seconds of downtime during replacement. That is acceptable here; see [Production upgrades worth mentioning](#production-upgrades-worth-mentioning) for a zero-downtime approach.

### Step 9: Verify the live service

Visit the VM's public IP on port `3000`, or test it from the terminal.

```bash
BASE="http://<VM_PUBLIC_IP>:3000"
curl "$BASE/"
curl -i "$BASE/secret"
curl -u "<BASIC_USER>:<BASIC_PASS>" "$BASE/secret"
```

In a browser, `/` answers immediately. `/secret` triggers the browser's Basic Auth prompt and reveals the message only after a valid sign-in.

<img src="docs/screenshots/final_page.png" alt="Browser showing Hello, world! at the VM public IP on port 3000" width="680">

<img src="docs/screenshots/final_page_accessing_secret.png" alt="Browser Basic Auth sign-in prompt when opening the /secret route" width="560">

<img src="docs/screenshots/final_secret_msg.png" alt="Browser showing the injected secret message after signing in to /secret" width="680">

> **Checkpoint:** `/` returns `Hello, world!`; `/secret` returns `401` without credentials and your `SECRET_MESSAGE` with them.
>
> **Note:** The browser labels the page **Not Secure** because the demo serves plain HTTP. That is expected — adding TLS is the first production upgrade.

### Step 10: Clean up

All project resources live in `node-project`, so one delete removes the VM, public IP, NIC, NSG, and VNet. The separate `NetworkWatcherRG` is created by Azure for network monitoring and is not part of this project.

<img src="docs/screenshots/cleaning_up.png" alt="Azure resource group node-project showing the VM, public IP, NSG, NIC, SSH key, and VNet in India South Central" width="700">

In the portal, open **Resource groups → node-project → Delete resource group**. Or use the CLI:

```bash
az group delete --name node-project --yes --no-wait
```

Delete the GHCR package as well if you do not want to keep the image.

> **Checkpoint:** `node-project` is gone and `http://<VM_PUBLIC_IP>:3000/` no longer responds.
>
> **Cost tip:** If you want to keep the VM for later, stop (deallocate) it. You still pay for the OS disk and public IP, so deleting the resource group is the cleanest way to stop all charges.

---

## Secrets and security

Secrets never travel inside the image. They are injected into the container when it starts.

### How a secret travels

1. Stored encrypted as a **GitHub repository secret**.
2. Read by the workflow at run time through `${{ secrets.* }}`.
3. Passed over the SSH session into `docker run -e`.
4. Read by the app from `process.env` inside the container.

Nothing is written into `index.js`, the Dockerfile, or an image layer.

| Concern | How this project handles it |
| --- | --- |
| Keep `.env` out of the image | `.dockerignore` excludes `.env`, `.git`, and `node_modules`; the Dockerfile copies only `package*.json` and `index.js` |
| Keep secrets out of Git | `.env` stays local; deployment values live in GitHub Secrets |
| Avoid timing attacks | `safeCompare()` checks lengths, then calls `crypto.timingSafeEqual()` |
| Least-privilege workflow | `permissions: contents: read` and `packages: write` |
| Gate the secret route | `/secret` returns `401` with `WWW-Authenticate: Basic realm="Restricted Area"` until credentials match |

### Why `.env` is never baked into the image

Image layers are immutable and pushed to a registry. A `.env` copied during `docker build` would be readable by anyone who can pull or inspect the image, and rotating a credential would mean rebuilding and republishing.

Runtime injection keeps one image portable across local, staging, and production. Only the environment changes.

> **Warning:** The `.env` file is excluded from the Docker build context, not from Git by default. Keep it untracked and never force-add it. If you fork this project, add `.env` to `.gitignore` before making your first commit.

### Timing-safe credential checks

```js
function safeCompare(a, b) {
  const bufA = Buffer.from(a);
  const bufB = Buffer.from(b);
  if (bufA.length !== bufB.length) return false;
  return crypto.timingSafeEqual(bufA, bufB);
}
```

`timingSafeEqual` compares equal-length buffers without returning early at the first mismatched byte. Response time therefore does not reveal how many characters were correct.

### Production upgrades worth mentioning

- **Add HTTPS.** Basic Auth over HTTP is only Base64-encoded. Terminate TLS at Caddy, Nginx, or Azure Application Gateway and redirect HTTP to HTTPS.
- **Stop passing secrets with `-e`.** Anyone with host access can read them through `docker inspect`. Use Docker secrets, Azure Key Vault, or another secret manager.
- **Tag immutable images.** Push `:${{ github.sha }}` alongside `:latest` so every deploy maps to a commit and rollback is a single pull away.
- **Deploy without a gap.** Run two replicas or a blue-green swap behind a health endpoint instead of `docker rm -f`.
- **Harden the container and app.** Run as a non-root user, pin base image digests, and fail fast at startup when `USERNAME` or `PASSWORD` is empty.

---

## Verification and troubleshooting

### Quick verification

| Check | Command | Expected |
| --- | --- | --- |
| Local container | `docker ps` | `node-service` is `Up` with `0.0.0.0:3000->3000/tcp` |
| Public route | `curl -i http://<VM_PUBLIC_IP>:3000/` | `200 OK` and `Hello, world!` |
| Locked route | `curl -i http://<VM_PUBLIC_IP>:3000/secret` | `401 Unauthorized` with a Basic Auth challenge |
| Unlocked route | `curl -u "<BASIC_USER>:<BASIC_PASS>" http://<VM_PUBLIC_IP>:3000/secret` | `200 OK` and your secret message |

### Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Actions fails logging in to or pushing to GHCR | The workflow token lacks package write access | Set **Workflow permissions** to **Read and write** and keep `packages: write` in the workflow. |
| SSH step fails with `Permission denied (publickey)` | Wrong host, user, or private key | Use the VM's public IP for `AZURE_HOST`, `azureuser` for `AZURE_USER`, and paste the full private key into `AZURE_SSH_KEY`. |
| SSH step times out | VM stopped or port `22` blocked | Start the VM and confirm the NSG still allows SSH (`22`) from GitHub's runner. |
| Workflow is green, but the browser times out | Port `3000` is blocked or the container is not running | Add the NSG rule for `3000`, then check `docker ps` and `docker logs node-service` on the VM. |
| `docker: permission denied` on the VM | `azureuser` is not in the `docker` group yet | Run `sudo usermod -aG docker $USER`, then open a new SSH session or run `newgrp docker`. |
| `/secret` returns `401` with the right password | Credentials do not match the secrets | Check `BASIC_USER` and `BASIC_PASS`; the app reads `USERNAME` and `PASSWORD` inside the container. Redeploy. |
| `/secret` returns an empty body | `SECRET_MESSAGE` is missing from the container | Add the `SECRET_MESSAGE` secret and re-run the workflow. |
| A code change is not live | The workflow did not run or the deploy failed | Check the latest **Deploy to Azure** run, push to `main`, and inspect `docker ps` on the VM. |

On the VM, these three commands answer most questions.

```bash
docker ps -a
docker logs --tail 50 node-service
curl -i http://localhost:3000/
```

---

## What you practiced

- **Containerization** — writing a cache-friendly Dockerfile, trimming dev dependencies, and keeping secrets out of the build context with `.dockerignore`.
- **Cloud provisioning** — resource groups, an Ubuntu VM, SSH key authentication, and an NSG rule that opens only what the app needs.
- **Linux operations** — package updates, installing Docker, and fixing group permissions for non-root use.
- **CI/CD** — a GitHub Actions pipeline that builds, publishes to GHCR, and redeploys over SSH on every push to `main`.
- **Secrets management** — encrypted GitHub Secrets, runtime environment injection, and a timing-safe credential check.
- **Debugging across boundaries** — tracing a request from browser → NSG → VM → container → Express, and a deploy from commit → Actions → registry → container.

### Interview talk track

| Prompt | Your 20-second answer |
| --- | --- |
| "Walk me through what happens on `git push`." | GitHub Actions builds the image, pushes it to GHCR, then SSHes into the Azure VM to pull `latest` and replace the `node-service` container with secrets injected as env vars. |
| "Why isn't `.env` in the image?" | Image layers are stored in the registry. Baking secrets in would expose them to anyone who can pull or inspect the image and force a rebuild to rotate them. Runtime injection keeps the image portable. |
| "How is `/secret` protected?" | An Express middleware checks the Basic Auth header and compares username and password with `crypto.timingSafeEqual`. Missing or wrong credentials get a `401` with a Basic challenge. |
| "What would you improve for production?" | HTTPS termination, immutable image tags tied to commits, a zero-downtime rollout with health checks, a non-root container, and a managed secret store instead of `-e`. |

---

**Reference project:** [Dockerized Service Deployment on roadmap.sh](https://roadmap.sh/projects/dockerized-service-deployment)  
**Source code:** [Sidhesh300/Dockerized-Service-Deployment](https://github.com/Sidhesh300/Dockerized-Service-Deployment)
