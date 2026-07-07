# Self-Hosting FreshRSS on AWS Behind Cloudflare

Deployment notes for running a personal FreshRSS instance on AWS, containerized with Docker, reverse-proxied by Nginx, and served over HTTPS at `feed.j4xx3n.com` through Cloudflare (domain registered at Porkbun).

---

## Overview

| Component | Choice |
|-----------|--------|
| Registrar | Porkbun (`j4xx3n.com`) |
| DNS / Edge | Cloudflare (proxied) |
| Host | AWS (Lightsail or EC2) |
| OS | Ubuntu Server |
| App runtime | Docker + Docker Compose (`linuxserver/freshrss`) |
| Database | SQLite (embedded, single-user) |
| Reverse proxy | Nginx (host, port 80) |
| Public TLS | Terminated at Cloudflare edge |

### Request flow

```
Browser ──HTTPS──▶ Cloudflare (SSL termination)
                        │
                        ▼  HTTP :80
                   AWS instance
                        │
                        ▼
                   Nginx reverse proxy
                        │
                        ▼  proxy_pass :8080
                   Docker container (:80 internal)
                        │
                        ▼
                   FreshRSS + SQLite
```

---

## Prerequisites

- AWS account
- `j4xx3n.com` managed in Cloudflare (nameservers already delegated from Porkbun to Cloudflare)
- SSH access to the instance

---

## Step 1 — Launch the AWS instance

FreshRSS is lightweight; a minimal instance is plenty for single-user use.

**Option A — Lightsail (simplest)**
- Blueprint: **OS Only → Ubuntu**
- Smallest tier (512 MB–1 GB RAM) is sufficient
- Static IP is free and assigned from the Networking tab

**Option B — EC2**
- `t3.micro` or `t4g.micro`, latest Ubuntu Server AMI
- **Attach an Elastic IP** — otherwise the public IP changes on every stop/start and breaks the DNS record

### Open firewall ports

In the Lightsail firewall / EC2 Security Group inbound rules:

| Port | Protocol | Purpose |
|------|----------|---------|
| 22 | TCP | SSH |
| 80 | TCP | HTTP (Cloudflare → origin) |
| 443 | TCP | HTTPS (reserved for future Full-strict setup) |

---

## Step 2 — Install Docker and Docker Compose

SSH in, then:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io docker-compose -y
sudo systemctl enable --now docker
```

---

## Step 3 — Deploy FreshRSS with Docker Compose

```bash
mkdir ~/freshrss && cd ~/freshrss
nano docker-compose.yml
```

`docker-compose.yml`:

```yaml
version: "3.8"
services:
  freshrss:
    image: lscr.io/linuxserver/freshrss:latest
    container_name: freshrss
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/Chicago   # adjust to your timezone
    volumes:
      - ./config:/config
    ports:
      - 8080:80              # host:container
    restart: unless-stopped
```

Bring it up:

```bash
sudo docker-compose up -d
```

The container now listens on `127.0.0.1:8080` on the host. SQLite is selected later in the web wizard, avoiding a separate DB container.

---

## Step 4 — Nginx reverse proxy

```bash
sudo apt install nginx -y
sudo nano /etc/nginx/sites-available/freshrss
```

> **Note:** Certbot is **not** needed here because Cloudflare terminates TLS at the edge. See the final config in Step 7 — it includes the redirect-loop fix and is the version to actually deploy.

Enable the site and reload:

```bash
sudo ln -s /etc/nginx/sites-available/freshrss /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## Step 5 — Cloudflare DNS record

Cloudflare Dashboard → `j4xx3n.com` → **DNS → Records → Add record**:

| Field | Value |
|-------|-------|
| Type | `A` |
| Name | `feed` (→ `feed.j4xx3n.com`) |
| IPv4 address | Instance public IP / Elastic IP |
| Proxy status | **Proxied** (orange cloud) |

---

## Step 6 — Cloudflare SSL/TLS mode

SSL/TLS → Overview. The instance ended up on **Flexible** mode (Cloudflare ↔ origin over plain HTTP :80).

> ⚠️ **Security caveat:** Flexible mode leaves the Cloudflare-to-origin hop unencrypted. This is fine for a quick personal setup but is not ideal. See [Hardening](#hardening-recommended-next-steps) to move to **Full (strict)** with a Cloudflare Origin Certificate.

---

## Step 7 — Final Nginx config (with redirect-loop fix)

This is the working config after troubleshooting. The key line is hardcoding `X-Forwarded-Proto https`, which stops FreshRSS from issuing an endless HTTP→HTTPS redirect when it sees plain HTTP arriving from Cloudflare's Flexible mode.

```nginx
server {
    listen 80;
    server_name feed.j4xx3n.com;

    location / {
        proxy_pass http://127.0.0.1:8080;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;   # tells FreshRSS the edge is secure
    }
}
```

Apply:

```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

## Step 8 — Complete setup + feed automation

1. Browse to `https://feed.j4xx3n.com` and run the FreshRSS install wizard.
2. Choose **SQLite** as the database type.
3. Create the admin account.

### Feed refresh cron (host-side)

The linuxserver image runs internal cron, but a host-side trigger guarantees regular refreshes:

```bash
sudo crontab -e
```

Add:

```cron
*/20 * * * * docker exec --user abc freshrss php /app/FreshRSS/app/actualize_script.php >/dev/null 2>&1
```

Refreshes all feeds every 20 minutes.

---

## Troubleshooting log

Issues hit during this build and how they were resolved.

### Error 522 — Connection Timed Out

Cloudflare reached the origin but got no answer. Causes checked, in order:

1. **SSL mode vs. listening port mismatch.** Full/Full-strict makes Cloudflare talk to the origin on **443**, but Nginx was only listening on **80** → timeout. Switching Cloudflare to **Flexible** (edge encrypts to browser, plain HTTP to origin on :80) resolved it.
2. **AWS firewall.** Confirmed port 80 allowed from anywhere (or from Cloudflare IP ranges) in the Lightsail firewall / EC2 Security Group.
3. **Nginx health.** Verified the service and container:
   ```bash
   sudo systemctl status nginx          # expect: active (running)
   curl -I http://127.0.0.1:8080        # container: expect 200 / 302
   curl -I http://localhost             # nginx: hang = server_name mismatch
   ```
4. **Host UFW.** Checked Ubuntu's own firewall wasn't silently blocking:
   ```bash
   sudo ufw status
   sudo ufw allow 80/tcp && sudo ufw reload   # only if active and 80 missing
   ```

### "The page isn't redirecting properly" — infinite redirect loop

After switching to Flexible, the site looped. FreshRSS saw plain HTTP arriving at the origin and kept issuing `301 → HTTPS`, which Cloudflare bounced back forever.

**Fix:** hardcode `proxy_set_header X-Forwarded-Proto https;` in the Nginx `location` block (see [Step 7](#step-7--final-nginx-config-with-redirect-loop-fix)). Clear browser cache or test in a private window to bypass cached redirects.

---

## Hardening (recommended next steps)

The current setup works but runs on Flexible SSL. To close the unencrypted origin hop:

1. **Move to Full (strict).** Generate a **Cloudflare Origin Certificate** (SSL/TLS → Origin Server), install it on the box, and add a `listen 443 ssl;` server block in Nginx pointing at the cert/key. Then set Cloudflare SSL mode to **Full (strict)**. Once TLS terminates at the origin, drop the hardcoded `X-Forwarded-Proto https` and let `$scheme` report correctly again.
2. **Lock the origin to Cloudflare.** Restrict inbound 80/443 in the AWS Security Group to [Cloudflare's published IP ranges](https://www.cloudflare.com/ips/) so the box can't be hit directly, bypassing the proxy.
3. **Enable Cloudflare "Authenticated Origin Pulls"** (mTLS) for defense in depth, so Nginx only accepts connections presenting Cloudflare's client cert.
4. **Restrict SSH.** Scope port 22 to your own IP rather than `0.0.0.0/0`.

---

## Quick reference

```bash
# Container lifecycle
cd ~/freshrss
sudo docker-compose up -d          # start
sudo docker-compose down           # stop
sudo docker-compose pull && sudo docker-compose up -d   # update image
sudo docker logs freshrss          # logs

# Nginx
sudo nginx -t                      # test config
sudo systemctl restart nginx

# Manual feed refresh
docker exec --user abc freshrss php /app/FreshRSS/app/actualize_script.php
```

| Path | Purpose |
|------|---------|
| `~/freshrss/docker-compose.yml` | Container definition |
| `~/freshrss/config/` | FreshRSS data + SQLite DB (persistent volume) |
| `/etc/nginx/sites-available/freshrss` | Reverse proxy config |
