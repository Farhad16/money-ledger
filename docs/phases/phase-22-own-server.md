# Phase 22 — Your Own Server

**Duration:** 6 evenings · **Week 26–27** · **10 steps**

Fly.io and Cloudflare Pages did quiet work for you: a machine, a firewall, certificates, restarts, routing. Here you rent one plain Linux machine and do each of those jobs yourself, once, so you know what a platform is selling. The app code barely changes. Almost everything is configuration.

**Done when:** `https://app.yourdomain.com` serves the PWA and `/api` from your VPS with an A on securityheaders.com, a merge to main deploys there by itself, and you have restored last night's off-server backup into a scratch database.

**Implements:** NFR-2, NFR-3, NFR-5, NFR-6, ADR 0004 (Linux VPS, Nginx, TLS)

**Tools introduced:** Ubuntu LTS, SSH keys, ufw, unattended-upgrades, systemd timers, GitHub Container Registry (GHCR), Nginx reverse proxy, Let's Encrypt (certbot), age, rclone

---

## 22.1 Rent a VPS and lock it down

**Why:** The free host hides the server (ADR 0004). And the moment a server has a public IP, bots try to log in as root, all day.

**Learn this:**

- A **VPS** (virtual private server) is a slice of a real machine, rented by the month. You get an operating system and full control — and nothing else: no firewall, no backups, no deploys.
- Pick the region nearest Dhaka (usually Singapore), an **x86** machine (CI builds `amd64` images), 2 GB RAM, and the newest **Ubuntu LTS** (26.04 when written; LTS = five years of security patches). Hetzner, DigitalOcean and Vultr sell this for about $5/month (NFR-6; prices unverified — check current docs).
- **SSH** is an encrypted remote terminal. A **key pair** replaces the password: the private key stays on your laptop, the public key goes on the server. **Least privilege:** each user or program gets only the power it needs. You log in as yourself and use `sudo`. A second user, `deploy`, exists only for CI (22.8).
- SSH uses the **first** value it reads for each setting, so name your file `10-…` to win over a `50-cloud-init.conf` that may turn passwords back on. Keep the root session open while you test.
- **ufw** (uncomplicated firewall) decides which ports the internet may reach. **The Docker trap:** Docker writes its own firewall rules that skip ufw, so a container published as `5432:5432` is open to the world. Every port in this phase is published on `127.0.0.1` only. **unattended-upgrades** installs security patches nightly. (**fail2ban** is optional: with passwords off, it only quietens the logs.)

```bash
ssh-keygen -t ed25519 -C "laptop"   # on your laptop; paste the .pub into the provider's form
ssh root@<server-ip>                # then, on the server:
adduser you && usermod -aG sudo you && rsync --archive --chown=you:you ~/.ssh /home/you
adduser --disabled-password --gecos "" deploy
cat > /etc/ssh/sshd_config.d/10-hardening.conf <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
AllowUsers you deploy
EOF
sshd -t && systemctl restart ssh
ufw default deny incoming && ufw allow OpenSSH && ufw allow 80,443/tcp && ufw enable
apt install unattended-upgrades && dpkg-reconfigure -plow unattended-upgrades
```

**Check it works:** From a new terminal, `ssh root@<ip>` and `ssh -o PubkeyAuthentication=no you@<ip>` both fail; `ssh you@<ip>` works. `sudo ufw status` lists only 22, 80, 443

**Read:** https://docs.docker.com/engine/network/packet-filtering-firewalls/

---

## 22.2 Publish images to a registry from CI

**Why:** The server should run the exact image CI built and tested, not build its own copy.

**Learn this:** A **registry** stores Docker images, like npm stores packages. GHCR is GitHub's. Tag every image with the **git commit sha**, never only `latest`: a sha is one exact build, so a rollback is "run the old sha again". The web image is step 11.2's, built with `VITE_API_URL=/api` (22.7 says why).

**File:** `.github/workflows/deploy.yml` (replaces the Fly job from 12.7)

```yaml
name: Deploy
on: { push: { branches: [main] } }
concurrency: deploy-production # never two deploys at once

jobs:
  images:
    runs-on: ubuntu-latest
    permissions: { contents: read, packages: write }
    steps:
      - uses: actions/checkout@v7
      - uses: docker/login-action@v3
        with: { registry: ghcr.io, username: "${{ github.actor }}", password: "${{ secrets.GITHUB_TOKEN }}" }
      - run: |
          owner="${GITHUB_REPOSITORY_OWNER,,}"   # image names must be lowercase
          docker build -f apps/api/Dockerfile -t "ghcr.io/$owner/ledger-api:$GITHUB_SHA" .
          docker build -f apps/web/Dockerfile --build-arg VITE_API_URL=/api \
            -t "ghcr.io/$owner/ledger-web:$GITHUB_SHA" .
          docker push "ghcr.io/$owner/ledger-api:$GITHUB_SHA"
          docker push "ghcr.io/$owner/ledger-web:$GITHUB_SHA"
```

**Check it works:** After a merge, your GitHub profile → Packages shows `ledger-api` and `ledger-web` tagged with the merge commit's sha

**Read:** https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry

---

## 22.3 Run the stack with Compose, and decide where Postgres lives

**Why:** Compose already runs the whole stack the same way everywhere (Phase 11). Now it runs it on the server.

**Learn this:** The real decision is the database.

| | Postgres in Compose on the VPS | Keep managed Neon |
| --- | --- | --- |
| Cost | Inside the $5 | Free tier, with limits |
| Speed | Same machine: under 1 ms a query | Other region: often 30–80 ms a query |
| Backups, upgrades | **Yours** (22.4) | Theirs |

Choose **Postgres on the VPS**. Latency decides it: a report that runs five queries pays the network five times. The price is that backups become your job. **systemd** is the Linux program that starts services at boot. Docker is a systemd service, and `restart: unless-stopped` brings your containers back after a reboot. Docker's logs fill the disk unless you cap them.

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker deploy                       # read the warning in 22.8
sudo mkdir /opt/ledger && sudo chown deploy:deploy /opt/ledger
sudo -u deploy docker login ghcr.io -u <you>         # a token with read:packages only
```

**File:** `/opt/ledger/compose.yml` — copy `docker-compose.prod.yml` (11.4, 11.5) and change four things:

- `migrate` and `api`: `image: ghcr.io/${GH_OWNER}/ledger-api:${IMAGE_TAG}` instead of `build:`, and `env_file: api.env` instead of inline variables.
- `api.ports`: `"127.0.0.1:4000:4000"` — loopback only, because of the Docker trap (22.1). `db` gets no `ports:` at all.
- `api.logging`: `{ driver: json-file, options: { max-size: "10m", max-file: "5" } }`.
- Delete the `web` service: Nginx serves those files (22.6). Next to the file, with `chmod 600`: `.env` (`GH_OWNER`, `DB_PASSWORD`, `IMAGE_TAG` = a full sha from 22.2) and `api.env` (what `fly secrets` held, with `DATABASE_URL=postgres://ledger:<password>@db:5432/ledger`).

Check that `migrate`'s `command` runs `dist/db/migrate-cli.js` (21.12): `dist/db/migrate.js` only defines a function and migrates nothing.

**Check it works:** In `/opt/ledger`, `sudo -u deploy docker compose up -d --wait api` ends healthy and `curl 127.0.0.1:4000/ready` says `ready`. After `sudo reboot`, the same curl works without you starting anything

**Read:** https://docs.docker.com/compose/how-tos/production/

---

## 22.4 Back up off the server, and restore once

**Why:** The database now lives on one disk you own. A backup on that disk dies with it. The Phase 15 backup workflow cannot reach this database — delete it.

**Learn this:** NFR-3 asks for a **daily** backup. A **systemd timer** runs it. Better than cron here: output lands in the system log (`journalctl`), and `Persistent=true` runs a missed backup when the server comes back. **age** encrypts the dump before it leaves. Only the public key is on the server; the private key stays on your laptop and in your password manager. A stolen bucket or server cannot read your money history. **rclone** copies files to object storage (Cloudflare R2's free tier is plenty).

**File:** `/opt/ledger/backup.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /opt/ledger
file="backups/ledger-$(date -u +%F).dump.age"
docker compose exec -T db pg_dump -U ledger --format=custom ledger \
  | age -r "$(cat backup-recipient.txt)" > "$file"
rclone copy "$file" r2:ledger-backups/
find backups -name '*.dump.age' -mtime +7 -delete
```

**File:** `/etc/systemd/system/ledger-backup.service` and `ledger-backup.timer`

```ini
# ledger-backup.service
[Unit]
After=network-online.target docker.service
[Service]
Type=oneshot
User=deploy
ExecStart=/opt/ledger/backup.sh

# ledger-backup.timer — 02:30 Dhaka time
[Timer]
OnCalendar=*-*-* 20:30:00 UTC
Persistent=true
[Install]
WantedBy=timers.target
```

```bash
age-keygen -o ~/ledger-backup.key        # ON YOUR LAPTOP. Copy the "age1..." public key
# server, as deploy (it owns /opt/ledger): public key -> /opt/ledger/backup-recipient.txt
sudo -u deploy mkdir /opt/ledger/backups && sudo chmod +x /opt/ledger/backup.sh
sudo apt install age rclone && sudo -u deploy rclone config   # an "r2" S3 remote (unverified — check current docs)
sudo systemctl daemon-reload && sudo systemctl enable --now ledger-backup.timer
sudo systemctl start ledger-backup.service && journalctl -u ledger-backup -n 20

# the drill, on your laptop
rclone copy r2:ledger-backups/ledger-2026-12-20.dump.age .
age -d -i ~/ledger-backup.key ledger-2026-12-20.dump.age > restore.dump
docker run -d --name restore -e POSTGRES_PASSWORD=x -p 55432:5432 postgres:17-alpine
pg_restore --no-owner -d postgres://postgres:x@localhost:55432/postgres restore.dump
psql postgres://postgres:x@localhost:55432/postgres \
  -c "select count(*) from transaction" -c "select sum(amount_minor) from ledger_entry"
docker rm -f restore
```

**Check it works:** `systemctl list-timers` shows the next run. The restored count matches production and the sum is exactly `0`

**Read:** https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html

---

## 22.5 Point a name at the server and get a TLS certificate

**Why:** NFR-2: all traffic over HTTPS. Fly got certificates for you. Now your server must prove it owns the name.

**Learn this:**

- A **DNS A record** maps a name to an IPv4 address. **TTL** (time to live) is how long others may cache that answer. Lower it to 300 seconds a day before any move.
- **TLS** is the "S" in HTTPS. In the **handshake** the server shows a **certificate**: a signed statement that this public key belongs to this name. The browser checks the signature against authorities it trusts, then both sides agree on a key to encrypt the rest.
- **Let's Encrypt** gives free 90-day certificates; **certbot** asks for them. In the **HTTP-01 challenge**, Let's Encrypt fetches a file certbot placed under `/.well-known/acme-challenge/` on port 80. That proves you control the server. `certonly --nginx` lets certbot place it through Nginx without editing your config.
- In Cloudflare, set records to **DNS only** (grey cloud), so your server does the TLS. Test on a spare name first: an A record `vps` → the server IP. Until the cutover (22.9), read `app.yourdomain.com` in this phase as `vps.yourdomain.com`.

```bash
sudo apt install nginx certbot python3-certbot-nginx
sudo certbot certonly --nginx -d vps.yourdomain.com \
  --deploy-hook "systemctl reload nginx"     # so Nginx loads each renewed certificate
```

**Check it works:** `dig +short vps.yourdomain.com` prints the server IP. `sudo certbot renew --dry-run` succeeds; the `certbot.timer` systemd timer renews for real

**Read:** https://letsencrypt.org/how-it-works/

---

## 22.6 Put Nginx in front: one origin for the app and the API

**Why:** Something must own port 443, hold the certificate, serve the PWA files and pass API calls to the container. That is Nginx's whole job.

**Learn this:**

- A **reverse proxy** takes the browser's request and forwards it to a program behind it. The browser only talks to Nginx; the API never faces the internet. `proxy_pass http://127.0.0.1:4000/;` ends in `/`, so Nginx cuts `/api`: `/api/accounts` reaches the API as `/accounts`. No route changes.
- **HSTS** (`Strict-Transport-Security`) tells the browser "HTTPS only here, for a year". **gzip** compresses text; on mobile data that saves real seconds.
- **The `add_header` trap:** a location with its own `add_header` drops every header from the level above. So each static location includes the headers file. `/api/` adds none: helmet sets them (13.1). The CSP starts as Report-Only: fix what the console reports for a week, then drop `-Report-Only`. `http2 on;` needs Nginx 1.25.1+; on Nginx 1.24 write `listen 443 ssl http2;`.

The site's files live in `/var/www/ledger`, written by `deploy` (22.8). Create the folder now:

```bash
sudo mkdir -p /var/www/ledger/releases && sudo chown -R deploy:deploy /var/www/ledger
```

**File:** `/etc/nginx/snippets/ledger-headers.conf`

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy-Report-Only "default-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline'; connect-src 'self' https://*.sentry.io; frame-ancestors 'none'" always;
```

**File:** `/etc/nginx/sites-available/ledger` (then link it into `sites-enabled/` and delete `default` there)

```nginx
server {
  listen 80;
  server_name app.yourdomain.com;
  location / { return 301 https://$host$request_uri; }   # certbot's challenge path still wins
}

server {
  listen 443 ssl;
  http2 on;
  server_name app.yourdomain.com;
  ssl_certificate     /etc/letsencrypt/live/app.yourdomain.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/app.yourdomain.com/privkey.pem;
  ssl_protocols       TLSv1.2 TLSv1.3;
  root /var/www/ledger/current;          # a symlink to one release folder (22.8)
  client_max_body_size 1m;
  gzip on;
  gzip_types text/css application/javascript application/json image/svg+xml application/manifest+json;

  location /api/ {
    proxy_pass http://127.0.0.1:4000/;
    proxy_set_header Host              $host;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Request-Id      $request_id;   # one id in Nginx and API logs (14.1)
  }
  location /assets/ {                    # hashed names never change: cache a year
    include snippets/ledger-headers.conf;
    add_header Cache-Control "public, max-age=31536000, immutable";
  }
  location = /sw.js {                    # never cache the service worker
    include snippets/ledger-headers.conf;
    add_header Cache-Control "no-cache";
  }
  location / {
    include snippets/ledger-headers.conf;
    add_header Cache-Control "no-cache";
    try_files $uri $uri/ /index.html;    # SPA fallback (11.2)
  }
}
```

**Check it works:** `sudo nginx -t` passes. `curl -I https://vps.yourdomain.com/` shows `strict-transport-security` (a 404 for now: no release exists until the first deploy in 22.8). `/api/health` returns `"status":"ok"`. After 22.8's first deploy: an `/assets/*.js` file fetched with `-H "Accept-Encoding: gzip"` shows `content-encoding: gzip`

**Read:** https://nginx.org/en/docs/http/ngx_http_proxy_module.html

---

## 22.7 Change what one origin makes simpler

**Why:** Feature 04 needed three exact settings to send a cookie between two origins. The app and the API now share one origin, so most of that goes away.

**Learn this:** An **origin** is scheme + host + port. `https://app.yourdomain.com` calling `https://app.yourdomain.com/api` is **same-origin**: no CORS rules, cookies sent normally.

- **Cookie:** `sameSite: "lax"`, no more `"none"`. `path` becomes `"/api/auth"`, the path the browser sees. Left as `/auth`, the browser silently stops sending the refresh cookie.
- **Frontend:** `VITE_API_URL=/api`. Step 2's `z.url()` rejects a relative path; allow `z.string().startsWith("/")` too. Phase 18's service worker rule is built from `VITE_API_URL` (18.5), so the new build matches `/api/` by itself. The Android app (Phase 19) keeps an absolute URL, `https://app.yourdomain.com/api`: inside it, `/api` would mean the phone. **Dev mirrors prod** with a Vite proxy: `server.proxy: { "/api": { target: "http://localhost:4000", rewrite: (p) => p.replace(/^\/api/, "") } }`. Same paths, same cookie in dev and prod.
- **CORS:** shrink the allow-list in `configure-app.ts` to preview origins you still use. The Phase 19 Android app is still another origin; keep its entry if you built it.
- **Client IP:** every request now arrives from Nginx. `configureApp` already trusts one proxy hop in production (21.8); Nginx is now that hop. Without it `req.ip` is the Docker gateway for everyone, and the IP-keyed rate limit (21.9) puts every logged-out user in one bucket.

**Check it works:** DevTools → Application → Cookies: `rt` is `SameSite=Lax`, `Path=/api/auth`, HttpOnly, Secure. A refresh keeps you signed in. The API log shows your real IP

**Read:** https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy

---

## 22.8 Deploy from GitHub Actions over SSH

**Why:** NFR-5: deploy on merge, roll back with one command. A short script on the server replaces `fly deploy`.

**Learn this:** The `docker` group is **root-equivalent**: anyone who can run any `docker` command can take over the machine. So the CI key may run **one** command. In `authorized_keys`, `command="…"` runs that script whatever the client asks, and `restrict` turns off forwarding and terminals. The website switch is a symlink replaced with `mv`. A rename is **atomic** — all at once — so no request sees half a release. The API still restarts in place, so a deploy drops requests for a few seconds; Phase 23 closes that gap.

**File:** `/home/deploy/.ssh/authorized_keys`

```
restrict,command="/opt/ledger/deploy.sh" ssh-ed25519 AAAA... ci-deploy
```

**File:** `/opt/ledger/deploy.sh`

```bash
#!/usr/bin/env bash
# Usage: deploy.sh <git sha>. Rollback = run it again with an older sha.
set -euo pipefail
sha="${SSH_ORIGINAL_COMMAND:-${1:-}}"
[[ "$sha" =~ ^[0-9a-f]{40}$ ]] || { echo "usage: deploy.sh <40-char git sha>" >&2; exit 2; }
cd /opt/ledger
sed -i "s/^IMAGE_TAG=.*/IMAGE_TAG=$sha/" .env
owner="$(grep '^GH_OWNER=' .env | cut -d= -f2)"
docker compose pull migrate api
docker compose up -d --wait api        # migrate runs first (depends_on), then waits for healthy
rel="/var/www/ledger/releases/$sha"
if [[ ! -d "$rel" ]]; then
  cid="$(docker create "ghcr.io/$owner/ledger-web:$sha")"
  docker cp "$cid:/usr/share/nginx/html" "$rel" && docker rm "$cid" >/dev/null
fi
touch "$rel"
ln -sfn "$rel" /var/www/ledger/current.tmp && mv -T /var/www/ledger/current.tmp /var/www/ledger/current
ls -1dt /var/www/ledger/releases/* | tail -n +6 | xargs -r rm -rf   # keep five
echo "deployed $sha"
```

**File:** `.github/workflows/deploy.yml` (add after `images`)

```yaml
deploy:
  needs: images
  runs-on: ubuntu-latest
  steps:
    - env:
        SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
        KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }} # output of: ssh-keyscan <server-ip>
        HOST: ${{ secrets.DEPLOY_HOST }}
      run: |
        mkdir -p ~/.ssh && echo "$KNOWN_HOSTS" > ~/.ssh/known_hosts
        echo "$SSH_KEY" > ~/.ssh/id_ed25519 && chmod 600 ~/.ssh/id_ed25519
        ssh "deploy@$HOST" "$GITHUB_SHA"
    - run: curl -fsS https://app.yourdomain.com/api/ready
```

**Check it works:** Merge a small change: the workflow goes green and the change is live. Then roll back by hand: `ssh you@<ip> sudo -u deploy /opt/ledger/deploy.sh <previous full sha>`

**Read:** https://man.openbsd.org/sshd.8#AUTHORIZED_KEYS_FILE_FORMAT

---

## 22.9 Move the data and cut over from Fly

**Why:** So far the VPS ran test data. Production moves once, in a planned order, with the old setup kept as the way back.

**Learn this:** A **cutover** is three moves: freeze writes, copy data, switch DNS. You are the only user, so "freeze" means "add nothing for 20 minutes". The Phase 15 check is the gate: if the sum is not `0`, stop. The browser may show a certificate warning for a few minutes while DNS catches up; for one user that is fine. Keep Fly and Neon one week as the rollback, then delete them, and point the uptime monitor (14.5) at `/api/ready`.

```bash
# a day before: Cloudflare TTL on "app" -> 300 seconds
pg_dump "$NEON_URL" --no-owner --format=custom -f cutover.dump && scp cutover.dump you@<ip>:/tmp/
# on the server, in /opt/ledger:
sudo -u deploy docker compose stop api
sudo -u deploy docker compose exec -T db \
  pg_restore --no-owner --clean --if-exists -U ledger -d ledger < /tmp/cutover.dump
sudo -u deploy docker compose up -d --wait api
# counts match and sum(amount_minor) = 0? Then: "app" A record -> VPS IP, DNS only, and
sudo certbot certonly --nginx -d app.yourdomain.com --deploy-hook "systemctl reload nginx"
# Nginx: server_name and certificate paths -> app.yourdomain.com; nginx -t; reload
```

**Check it works:** The installed PWA on your phone shows yesterday's balances and saves a new transaction, and Fly shows no traffic

---

## 22.10 Update the runbook, and compare PaaS with VPS

**Why:** Every runbook command still says `fly`. At 2am you need the commands for the server you actually run.

**File:** `docs/RUNBOOK.md` (replace the Fly sections)

```markdown
## Site is down
1. curl https://app.yourdomain.com/api/ready -> Nginx, app or database?
2. cd /opt/ledger; sudo docker compose ps; sudo docker compose logs --tail 100 api
3. sudo tail /var/log/nginx/error.log; df -h (a full disk breaks everything)
4. bad deploy? sudo -u deploy ./deploy.sh <previous full sha>
5. data lost? the 22.4 restore drill. Scratch database first, always.
```

**Learn this:** an honest comparison, after living with both.

| | PaaS (Fly.io + Pages) | Your VPS |
| --- | --- | --- |
| Cost | Free tier, then per use | Flat, about $5/month |
| TLS, restarts, routing | Done for you | Yours: certbot, systemd, Nginx |
| Patches, backups | Theirs | Yours, only as good as your last drill |
| The machine dies | It moves | You rebuild by hand (until Phase 24) |

A PaaS sells you time. A VPS sells you control and a lower bill. At work, the deciding question is who gets paged at 2am.

**Check it works:** Stop the API container on purpose, then follow "Site is down" and get it back using only the runbook
