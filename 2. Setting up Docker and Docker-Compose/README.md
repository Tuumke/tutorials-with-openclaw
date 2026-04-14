# Setting Up Docker and Docker Compose

A step-by-step guide to installing Docker Engine and Docker Compose on Ubuntu, and getting a container running.

---

## Prerequisites

- Ubuntu 22.04 LTS VPS (see [1. Setting up a Ubuntu VPS](../1.%20Setting%20up%20a%20Ubuntu%20VPS/README.md))
- A non-root user with `sudo` privileges
- Internet access from the server

---

## 1. Install Docker Engine

Ubuntu's default `apt` repos ship an older version of Docker. Use Docker's official repo instead.

### 1.1 Remove Old Versions

```bash
sudo apt remove docker docker-engine docker.io containerd runc
```

### 1.2 Add Docker's Official APT Repository

Install dependencies:

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
```

Add Docker's GPG key:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

Add the repository:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### 1.3 Install Docker

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin
```

### 1.4 Verify the Installation

```bash
sudo docker run hello-world
```

You should see a message confirming Docker is working.

---

## 2. Run Docker Without Sudo

By default, Docker requires `sudo`. Add your user to the `docker` group to avoid that.

```bash
sudo usermod -aG docker $USER
```

Apply the group change without logging out:

```bash
newgrp docker
```

Verify:

```bash
docker run hello-world
# Should work without sudo now
```

> **Note:** Members of the `docker` group have effective root-level access to the host. Only add trusted users.

---

## 3. Configure Docker to Start on Boot

```bash
sudo systemctl enable docker
sudo systemctl enable containerd
```

Check the service is running:

```bash
sudo systemctl status docker
```

---

## 4. Install Docker Compose

Docker Compose V2 ships as a Docker CLI plugin (`docker compose`) rather than a standalone binary.

```bash
sudo apt install -y docker-compose-plugin
```

Verify:

```bash
docker compose version
# Docker Compose version v2.x.x
```

---

## 5. Basic Docker Concepts

Before writing a Compose file, understand the core building blocks:

| Term | What it is |
|------|-----------|
| **Image** | Read-only blueprint for a container (e.g. `nginx:latest`) |
| **Container** | Running instance of an image |
| **Volume** | Persistent storage that survives container restarts |
| **Network** | Isolated virtual network containers communicate over |
| **Registry** | Storage for images (Docker Hub, GHCR, self-hosted) |

---

## 6. Your First Docker Compose File

Create a working directory:

```bash
mkdir ~/my-app && cd ~/my-app
```

Create a `docker-compose.yml`:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    restart: unless-stopped
```

Create a simple HTML file to serve:

```bash
mkdir html
echo "<h1>Hello from Docker</h1>" > html/index.html
```

Start the stack:

```bash
docker compose up -d
```

The `-d` flag runs containers in the background (detached mode).

Check it's running:

```bash
docker compose ps
```

Visit `http://YOUR_SERVER_IP` in a browser — you should see your HTML page.

---

## 7. Essential Docker Compose Commands

```bash
# Start all services in the background
docker compose up -d

# Stop all services (containers remain)
docker compose stop

# Stop and remove containers, networks
docker compose down

# Stop and remove containers, networks, AND volumes
docker compose down -v

# View logs (follow mode)
docker compose logs -f

# View logs for a specific service
docker compose logs -f web

# Restart a single service
docker compose restart web

# Pull latest images and recreate containers
docker compose pull && docker compose up -d

# Run a one-off command in a service container
docker compose exec web sh
```

---

## 8. Essential Docker Commands

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# List downloaded images
docker images

# Pull an image
docker pull nginx:alpine

# Remove a stopped container
docker rm <container_id>

# Remove an image
docker rmi <image_id>

# Remove all stopped containers, unused networks, dangling images
docker system prune

# Remove everything including unused images (frees the most space)
docker system prune -a
```

---

## 9. Persisting Data with Volumes

Containers are ephemeral — data inside is lost when removed. Use volumes for anything that needs to survive.

**Named volume** (managed by Docker):

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - db_data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  db_data:
```

**Bind mount** (maps a host directory directly):

```yaml
volumes:
  - ./data:/var/lib/postgresql/data
```

Use named volumes for databases and bind mounts for config files or code you want to edit on the host.

---

## 10. Environment Variables

Never hardcode secrets in `docker-compose.yml`. Use a `.env` file instead.

Create `.env` alongside `docker-compose.yml`:

```bash
POSTGRES_PASSWORD=supersecret
POSTGRES_DB=myapp
```

Reference it in `docker-compose.yml`:

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
```

Add `.env` to `.gitignore`:

```bash
echo ".env" >> .gitignore
```

---

## 11. Networking Between Services

Services in the same Compose file can reach each other by service name — no need to expose ports between them.

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"

  app:
    image: my-node-app
    # No ports exposed to host — only reachable by other services

  db:
    image: postgres:16-alpine
    # No ports exposed to host
```

The `app` service connects to the database at `db:5432`. The `web` service proxies to `app` at `app:3000`. Only port 80 is exposed to the internet.

---

## 12. Firewall: Open Only What You Need

Docker bypasses UFW by default — it writes its own `iptables` rules. To keep UFW in control, only publish ports in Compose that you actually want exposed, and bind to `127.0.0.1` for internal-only services:

```yaml
ports:
  - "127.0.0.1:5432:5432"  # Only accessible locally, not from the internet
```

For public-facing ports, UFW rules still apply:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

---

## 13. Final Checklist

| Step | Done |
|------|------|
| Old Docker packages removed | ✓ |
| Docker Engine installed from official repo | ✓ |
| Docker runs without sudo | ✓ |
| Docker starts on boot | ✓ |
| Docker Compose V2 installed | ✓ |
| Test container runs successfully | ✓ |
| `.env` file used for secrets | ✓ |
| Sensitive ports not exposed to internet | ✓ |

---

## Next Steps

- **[3. Setting up Traefik, Dockhand and CF Companion](../3.%20Setting%20up%20Traefik%2C%20Dockhand%20and%20CF%20Companion/README.md)** — set up a reverse proxy with automatic HTTPS, automatic DNS records, and a Docker management UI
