# Tutorials with OpenClaw

A collection of self-contained, practical tutorials for setting up and running production-ready server infrastructure.

---

## Tutorials

### [1. Setting Up a Ubuntu VPS](./1.%20Setting%20up%20a%20Ubuntu%20VPS/README.md)
Provision and harden a fresh Ubuntu VPS from scratch. Covers user management, SSH key authentication, firewall configuration, Fail2Ban, and automatic security updates.

### [2. Setting Up Docker and Docker Compose](./2.%20Setting%20up%20Docker%20and%20Docker-Compose/README.md)
Install Docker Engine and Docker Compose on Ubuntu. Covers core concepts, writing Compose files, managing volumes, environment variables, inter-service networking, and firewall considerations.

### [3. Setting up Traefik, Dockhand and CF Companion](./3.%20Setting%20up%20Traefik%2C%20Dockhand%20and%20CF%20Companion/README.md)
Set up a reverse proxy stack with automatic HTTPS via Cloudflare DNS challenge, automatic DNS record creation, a Docker management UI, and a hardened socket proxy so no container touches the Docker socket directly.

---

## About

These tutorials are written to be followed in order — each one builds on the previous. All guides target Ubuntu 22.04 LTS.
