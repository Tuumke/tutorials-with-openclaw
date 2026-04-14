# Setting Up a Ubuntu VPS

A step-by-step guide to provisioning, securing, and hardening a fresh Ubuntu VPS.

---

## Prerequisites

- A VPS running Ubuntu 22.04 LTS (DigitalOcean, Hetzner, Linode, etc.)
- Root access via SSH or a web console
- A local machine with an SSH client

---

## 1. First Login as Root

Connect to your VPS using the IP address and root credentials provided by your hosting provider.

```bash
ssh root@YOUR_SERVER_IP
```

Update all packages before doing anything else:

```bash
apt update && apt upgrade -y
```

---

## 2. Create a Non-Root User

Running as root is dangerous — one bad command and it's over. Create a dedicated user instead.

```bash
adduser deploy
```

You will be prompted to set a password and fill in some optional info (just press Enter to skip).

Grant the user `sudo` privileges:

```bash
usermod -aG sudo deploy
```

Verify it worked:

```bash
groups deploy
# deploy : deploy sudo
```

---

## 3. Set Up SSH Key Authentication

Password-based SSH login is a liability. Switch to key-based auth.

### 3.1 Generate a Key Pair (on your local machine)

If you don't have a key yet, generate one locally:

```bash
ssh-keygen -t ed25519 -C "your@email.com"
```

This creates two files:
- `~/.ssh/id_ed25519` — private key (never share this)
- `~/.ssh/id_ed25519.pub` — public key (goes on the server)

### 3.2 Copy the Public Key to the Server

**Linux / macOS:**

```bash
ssh-copy-id deploy@YOUR_SERVER_IP
```

**Windows** (`ssh-copy-id` is not available — use PowerShell instead):

```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" | ssh deploy@YOUR_SERVER_IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Or manually — paste the contents of `~/.ssh/id_ed25519.pub` into the server:

```bash
# On the server, as root or deploy
mkdir -p /home/deploy/.ssh
chmod 700 /home/deploy/.ssh
nano /home/deploy/.ssh/authorized_keys
# Paste your public key, save and exit
chmod 600 /home/deploy/.ssh/authorized_keys
chown -R deploy:deploy /home/deploy/.ssh
```

### 3.3 Test the Connection

Open a new terminal and verify login works before changing anything else:

```bash
ssh deploy@YOUR_SERVER_IP
```

You should be logged in without a password prompt.

---

## 4. Harden SSH Configuration

Edit the SSH daemon config:

```bash
sudo nano /etc/ssh/sshd_config
```

Apply these settings:

```ini
# Disable root login
PermitRootLogin no

# Disable password authentication (keys only)
PasswordAuthentication no

# Disable empty passwords
PermitEmptyPasswords no

# Only allow specific users (optional but recommended)
AllowUsers deploy

# Change the default port (optional, reduces noise in logs)
Port 2222

# Disable unused authentication methods
ChallengeResponseAuthentication no
UsePAM no

# Limit authentication attempts
MaxAuthTries 3

# Disconnect idle sessions after 5 minutes
ClientAliveInterval 300
ClientAliveCountMax 0
```

Restart SSH to apply changes:

```bash
sudo systemctl restart sshd
```

> **Warning:** If you changed the port, open a new terminal and confirm you can connect on the new port before closing your current session:
> ```bash
> ssh -p 2222 deploy@YOUR_SERVER_IP
> ```

---

## 5. Configure the Firewall (UFW)

Ubuntu ships with `ufw` (Uncomplicated Firewall). Enable it and allow only the ports you need.

```bash
# Allow SSH (use your custom port if you changed it)
sudo ufw allow 2222/tcp

# Allow HTTP and HTTPS if you're hosting a web server
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Enable the firewall
sudo ufw enable

# Check status
sudo ufw status verbose
```

Default policy is to deny all incoming traffic not explicitly allowed — good.

---

## 6. Disable Root Login Completely

Even with SSH key auth, belt-and-suspenders: lock the root account password.

```bash
sudo passwd -l root
```

This prevents any `su -` or direct root login using a password.

---

## 7. Enable Automatic Security Updates

Keep the OS patched without manual intervention:

```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

When prompted, select **Yes** to enable automatic updates.

Verify the config:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Expected output:

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

---

## 8. Install Fail2Ban

Fail2Ban monitors logs and temporarily bans IPs that show malicious behavior (e.g. brute-force attempts).

```bash
sudo apt install fail2ban -y
```

Create a local config so upgrades don't overwrite your settings:

```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```

Find the `[sshd]` section and configure it:

```ini
[sshd]
enabled = true
port    = 2222
filter  = sshd
maxretry = 5
bantime  = 1h
findtime = 10m
```

Start and enable Fail2Ban:

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

Check active jails:

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

---

## 9. Set the Hostname and Timezone

Clean up defaults:

```bash
# Set a meaningful hostname
sudo hostnamectl set-hostname my-server

# Set your timezone (see https://en.wikipedia.org/wiki/List_of_tz_database_time_zones for all valid values)
sudo timedatectl set-timezone Europe/Amsterdam

# Verify
timedatectl
```

---

## 10. Final Checklist

| Step | Done |
|------|------|
| System packages updated | ✓ |
| Non-root user created with sudo | ✓ |
| SSH key authentication working | ✓ |
| Root SSH login disabled | ✓ |
| Password authentication disabled | ✓ |
| SSH port changed (optional) | ✓ |
| UFW firewall enabled | ✓ |
| Root account locked | ✓ |
| Automatic security updates enabled | ✓ |
| Fail2Ban installed and configured | ✓ |

---

## Next Steps

- **[2. Setting up Docker and Docker Compose](../2.%20Setting%20up%20Docker%20and%20Docker-Compose/README.md)** — install Docker Engine and Docker Compose, run your first container stack
