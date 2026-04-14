# Setting up Traefik, Dockhand and CF Companion

A step-by-step guide to running a secure reverse proxy stack with automatic SSL certificates, automatic Cloudflare DNS records, and a Docker management UI — all without exposing the Docker socket directly to any container.

---

## Prerequisites

- Ubuntu 22.04 LTS VPS (see [1. Setting up a Ubuntu VPS](../1.%20Setting%20up%20a%20Ubuntu%20VPS/README.md))
- Docker and Docker Compose installed (see [2. Setting up Docker and Docker Compose](../2.%20Setting%20up%20Docker%20and%20Docker-Compose/README.md))
- A domain managed in Cloudflare
- A scoped Cloudflare API token with `Zone → DNS → Edit` permission for your domain

---

## Architecture

```
Internet
    │
    ▼
 Traefik  ──── socket-proxy ◄──── CF Companion
 (80/443)           │
    │               └──────────── Dockhand
    │
    ├──► Dockhand (proxied)
    └──► Traefik Dashboard (proxied)
```

- **socket-proxy** — sits between the Docker socket and every container that needs Docker API access. Only exposes the endpoints each service actually needs.
- **Traefik** — receives all inbound traffic, terminates TLS, routes to services. Uses the CF DNS-01 challenge to issue Let's Encrypt certificates — no port 80 verification needed.
- **CF Companion** — watches Docker events and automatically creates/updates Cloudflare DNS records when containers with Traefik labels come up.
- **Dockhand** — Docker management UI, accessible only through Traefik over HTTPS.

---

## 1. Directory Structure

Create a home for this stack on your server:

```bash
mkdir -p ~/docker/traefik/data
cd ~/docker/traefik
```

You will end up with:

```
~/docker/traefik/
├── docker-compose.yml
├── .env
└── data/
    ├── traefik.yml      # static Traefik config
    └── acme.json        # Let's Encrypt certificate storage
```

---

## 2. Create the Shared Traefik Network

Containers on other stacks that need to be exposed through Traefik join this external network. Create it once:

```bash
docker network create traefik-public
```

---

## 3. Prepare the ACME Certificate File

Let's Encrypt certificates are stored in `acme.json`. Traefik requires this file to exist and be readable only by its owner:

```bash
touch ~/docker/traefik/data/acme.json
chmod 600 ~/docker/traefik/data/acme.json
```

---

## 4. Traefik Static Configuration

Create `~/docker/traefik/data/traefik.yml`:

```yaml
api:
  dashboard: true

entryPoints:
  web:
    address: ":80"
    http:
      redirections:
        entryPoint:
          to: websecure
          scheme: https
          permanent: true

  websecure:
    address: ":443"

certificatesResolvers:
  letsencrypt:
    acme:
      email: your@email.com
      storage: /acme.json
      dnsChallenge:
        provider: cloudflare
        resolvers:
          - "1.1.1.1:53"
          - "8.8.8.8:53"

providers:
  docker:
    endpoint: "tcp://socket-proxy:2375"
    exposedByDefault: false
    network: traefik-public

log:
  level: INFO

accessLog: {}
```

Key points:
- All HTTP traffic is permanently redirected to HTTPS.
- `exposedByDefault: false` — containers are only routed if they have `traefik.enable=true`.
- The Docker provider talks to **socket-proxy**, not the raw socket.
- `resolvers` tells Traefik to use Cloudflare's DNS servers to verify the DNS challenge propagated.

---

## 5. Create the Base DNS Record (Once)

Instead of pointing every service directly at your server's IP, you create a single A record manually and have CF Companion create CNAME records pointing to it. When your server IP changes, you update one record.

In your Cloudflare dashboard, create this A record:

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | `server` | `your.server.ip` | DNS only (grey cloud) |

This gives you `server.yourdomain.com → 1.2.3.4`. Every other record CF Companion creates will CNAME to this.

> Keep this record **unproxied** (grey cloud). CNAMEs pointing to it will pick up their own proxy setting.

---

## 6. Environment Variables

Create `~/docker/traefik/.env`:

```env
# Cloudflare
CF_DNS_API_TOKEN=your_scoped_cloudflare_api_token
CF_ZONE_ID=your_cloudflare_zone_id

# Your domain
DOMAIN=yourdomain.com

# Base hostname CF Companion uses as CNAME target (the record you created in step 5)
SERVER_HOSTNAME=server.yourdomain.com

# Traefik dashboard basic auth (generate with: htpasswd -nb admin yourpassword)
TRAEFIK_DASHBOARD_AUTH=admin:$$apr1$$xxxx$$xxxx
```

> **Find your Zone ID:** Cloudflare dashboard → select your domain → right sidebar under "API" → Zone ID.

Generate a hashed password for the Traefik dashboard:

**Linux / macOS:**

```bash
sudo apt install -y apache2-utils
htpasswd -nb admin yourpassword
```

**Windows** (uses Docker to run `htpasswd`):

```powershell
docker run --rm httpd:2.4-alpine htpasswd -nb admin yourpassword
```

Copy the output into `TRAEFIK_DASHBOARD_AUTH`. In the `.env` file, escape `$` as `$$`.

---

## 7. Docker Compose

Create `~/docker/traefik/docker-compose.yml`:

```yaml
services:

  socket-proxy:
    image: tecnativa/docker-socket-proxy:latest
    container_name: socket-proxy
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    environment:
      # Read access — needed by Traefik and CF Companion
      CONTAINERS: 1
      NETWORKS: 1
      SERVICES: 1
      TASKS: 1
      INFO: 1
      # Write access — needed by Dockhand to manage containers
      POST: 1
    networks:
      - socket-proxy

  traefik:
    image: traefik:v3.3
    container_name: traefik
    restart: unless-stopped
    depends_on:
      - socket-proxy
    environment:
      CF_DNS_API_TOKEN: ${CF_DNS_API_TOKEN}
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./data/traefik.yml:/traefik.yml:ro
      - ./data/acme.json:/acme.json
    networks:
      - socket-proxy
      - traefik-public
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.traefik-dashboard.rule=Host(`traefik.${DOMAIN}`)"
      - "traefik.http.routers.traefik-dashboard.entrypoints=websecure"
      - "traefik.http.routers.traefik-dashboard.tls.certresolver=letsencrypt"
      - "traefik.http.routers.traefik-dashboard.service=api@internal"
      - "traefik.http.routers.traefik-dashboard.middlewares=dashboard-auth"
      - "traefik.http.middlewares.dashboard-auth.basicauth.users=${TRAEFIK_DASHBOARD_AUTH}"

  cf-companion:
    image: tiredofit/traefik-cloudflare-companion:latest
    container_name: cf-companion
    restart: unless-stopped
    depends_on:
      - socket-proxy
    environment:
      DOCKER_HOST: tcp://socket-proxy:2375
      CF_TOKEN: ${CF_DNS_API_TOKEN}
      TARGET_DOMAIN: ${SERVER_HOSTNAME}
      DOMAIN1: ${DOMAIN}
      DOMAIN1_ZONE_ID: ${CF_ZONE_ID}
      DOMAIN1_PROXIED: "false"
    networks:
      - socket-proxy

  dockhand:
    image: ghcr.io/productiveops/dockhand:latest
    container_name: dockhand
    restart: unless-stopped
    depends_on:
      - socket-proxy
      - traefik
    environment:
      DOCKER_HOST: tcp://socket-proxy:2375
    networks:
      - socket-proxy
      - traefik-public
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dockhand.rule=Host(`dockhand.${DOMAIN}`)"
      - "traefik.http.routers.dockhand.entrypoints=websecure"
      - "traefik.http.routers.dockhand.tls.certresolver=letsencrypt"

networks:
  socket-proxy:
    internal: true      # no outbound internet access from this network
  traefik-public:
    external: true      # created manually in step 2
```

---

## 8. Open Firewall Ports

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

---

## 9. Start the Stack

```bash
cd ~/docker/traefik
docker compose up -d
```

Watch the logs to confirm Traefik picks up the CF challenge and issues certificates:

```bash
docker compose logs -f traefik
```

You should see lines like:

```
Certificates obtained for domains: [traefik.yourdomain.com]
```

This can take up to 2 minutes the first time.

---

## 10. Verify

| URL | Expected |
|-----|---------|
| `http://yourdomain.com` | Redirects to HTTPS |
| `https://traefik.yourdomain.com` | Traefik dashboard (password prompt) |
| `https://dockhand.yourdomain.com` | Dockhand UI |

Check that CF Companion created DNS records in your Cloudflare dashboard — you should see CNAME records for `traefik.yourdomain.com` and `dockhand.yourdomain.com` pointing to `server.yourdomain.com`.

---

## 11. Exposing Other Containers Through Traefik

For any container on another stack, attach it to the `traefik-public` network and add labels:

```yaml
services:
  my-app:
    image: my-app:latest
    networks:
      - traefik-public
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.my-app.rule=Host(`app.yourdomain.com`)"
      - "traefik.http.routers.my-app.entrypoints=websecure"
      - "traefik.http.routers.my-app.tls.certresolver=letsencrypt"
      - "traefik.http.services.my-app.loadbalancer.server.port=3000"

networks:
  traefik-public:
    external: true
```

CF Companion will automatically create the DNS record. Traefik will automatically issue a certificate. No manual steps needed.

---

## 12. Final Checklist

| Step | Done |
|------|------|
| `server.yourdomain.com` A record created manually in Cloudflare | ✓ |
| `traefik-public` network created | ✓ |
| `acme.json` created with `chmod 600` | ✓ |
| `.env` filled in (token, zone ID, domain, server hostname) | ✓ |
| Ports 80 and 443 open in UFW | ✓ |
| Stack started and certificates issued | ✓ |
| Traefik dashboard accessible over HTTPS | ✓ |
| Dockhand accessible over HTTPS | ✓ |
| CF Companion created DNS records automatically | ✓ |

---

## Next Steps

- Deploy your first application behind Traefik
- Add middleware (rate limiting, IP allowlists, auth) to sensitive services
