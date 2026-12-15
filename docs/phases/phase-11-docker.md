# Phase 11 — Docker and Production Parity

**Duration:** 3 evenings · **Week 12** · **6 steps**

Make the thing that runs on your laptop identical to the thing that runs in production. Then "works on my machine" stops being a sentence you ever say.

**Done when:** `docker compose -f docker-compose.prod.yml up` runs the whole stack — database, API, frontend — and it behaves exactly like the deployed version.

**Tools introduced:** multi-stage builds, nginx, healthchecks, non-root containers

---

## 11.1 Finish the API image properly

**Why:** Your Phase 3 Dockerfile worked. This one is small, starts fast, and does not run as root.

**Learn this:** Three rules for a production image. Copy lockfiles before source so Docker can cache the install layer. Use a multi-stage build so no compiler ships. Never run as root — a container escape then gets a user with no privileges.

Two fixes the Phase 3 file needs by now:

- Node refuses to run `.ts` files inside `node_modules` (`ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING`). Since step 3.9, `@ledger/shared` has an `exports` map: development reads `src/`, production reads `dist/`. `pnpm --filter "@ledger/api..." build` builds shared's `dist/` first, then the API.
- pnpm 10 refuses `pnpm deploy` for a package with workspace dependencies (`ERR_PNPM_DEPLOY_NONINJECTED_WORKSPACE`). `--legacy` keeps the old behaviour.

Create `.dockerignore` from step 11.3 first, so your local `node_modules` is not copied in by `COPY . .`.

**File:** `apps/api/Dockerfile`

```dockerfile
FROM node:22-alpine AS build
WORKDIR /repo
RUN corepack enable
# lockfiles first: this layer is cached unless dependencies change
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json ./
COPY packages/shared/package.json packages/shared/
COPY apps/api/package.json apps/api/
RUN pnpm install --frozen-lockfile
COPY . .
# "...": build @ledger/api and what it depends on (@ledger/shared → dist), see step 3.9
RUN pnpm --filter "@ledger/api..." build
# --legacy: pnpm 10 otherwise refuses a package with workspace dependencies
RUN pnpm deploy --legacy --filter @ledger/api --prod /out

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build --chown=node:node /out ./
USER node
EXPOSE 4000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s \
  CMD node -e "fetch('http://localhost:4000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
CMD ["node", "dist/server.js"]
```

```bash
docker build -f apps/api/Dockerfile -t ledger-api .
docker image ls ledger-api
```

**Check it works:** The image is under about 200 MB, `docker inspect` shows the user is `node`, not root, and `docker run --rm ledger-api ls node_modules/@ledger/shared/dist` lists `index.js` (step 3.9's `exports` sends production to it)

**Read:** https://docs.docker.com/build/building/best-practices/

---

## 11.2 Build the frontend image with nginx

**Why:** A built React app is just static files. nginx serves them far better than Node ever will.

**Learn this:** Single-page apps need one nginx rule: any unknown path falls back to `index.html`, so refreshing on `/transactions` does not 404. This is the SPA fallback, and forgetting it is the classic deploy bug.

**File:** `apps/web/nginx.conf`

```nginx
server {
  listen 8080;
  root /usr/share/nginx/html;

  # hashed asset filenames never change: cache them hard
  location /assets/ {
    expires 1y;
    add_header Cache-Control "public, immutable";
  }

  # index.html must never be cached, or users get an old app
  location / {
    try_files $uri $uri/ /index.html;
    add_header Cache-Control "no-cache";
  }
}
```

**File:** `apps/web/Dockerfile`

```dockerfile
FROM node:22-alpine AS build
WORKDIR /repo
RUN corepack enable
COPY . .
RUN pnpm install --frozen-lockfile
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL
RUN pnpm --filter "@ledger/web..." build

FROM nginx:alpine
COPY apps/web/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /repo/apps/web/dist /usr/share/nginx/html
EXPOSE 8080
```

```bash
docker build -f apps/web/Dockerfile --build-arg VITE_API_URL=http://localhost:4000 -t ledger-web .
docker run --rm -p 8080:8080 ledger-web
```

**Check it works:** Open `http://localhost:8080`, navigate to `/transactions`, press refresh — the page loads instead of 404ing

---

## 11.3 Add .dockerignore and shrink the image

**Why:** Without it, Docker copies your entire `node_modules` and `.git` into the build context. Builds get slow and images get fat.

**Learn this:** The build context is everything Docker sends to the daemon before building. A 500 MB context makes every build slow, even when nothing changed.

**File:** `.dockerignore`

```
node_modules
**/node_modules
dist
**/dist
coverage
.git
.github
*.md
.env
.env.*
Dockerfile
docker-compose*.yml
```

```bash
docker build -f apps/api/Dockerfile -t ledger-api . 2>&1 | grep "transferring context"
```

**Check it works:** The build context is a few MB, not hundreds

---

## 11.4 Write the production compose file

**Why:** One command brings up the whole system exactly as it runs in production. Priceless for debugging something you cannot reproduce.

**Learn this:** `depends_on` with `condition: service_healthy` waits for the database to actually accept connections, not just for the container to exist. Without it your API starts, fails to connect, and crash-loops.

`${DB_PASSWORD}` and `${JWT_SECRET}` come from a `.env` file next to the compose file. Without it both are empty: PostgreSQL refuses to start with no password, and the API refuses a `JWT_SECRET` shorter than 32 characters. `.gitignore` (1.1) and `.dockerignore` (11.3) already keep `.env` out.

```bash
# repo root .env: real random values, never committed
printf 'DB_PASSWORD=%s\nJWT_SECRET=%s\n' "$(openssl rand -hex 16)" "$(openssl rand -base64 48)" > .env
```

**File:** `docker-compose.prod.yml`

```yaml
services:
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: ledger
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ledger
    volumes:
      - ledger-prod:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ledger"]
      interval: 5s
      retries: 10

  api:
    build:
      context: .
      dockerfile: apps/api/Dockerfile
    environment:
      NODE_ENV: production
      DATABASE_URL: postgres://ledger:${DB_PASSWORD}@db:5432/ledger
      WEB_ORIGIN: http://localhost:8080
      JWT_SECRET: ${JWT_SECRET}
    depends_on:
      db:
        condition: service_healthy
    ports: ["4000:4000"]
    restart: unless-stopped

  web:
    build:
      context: .
      dockerfile: apps/web/Dockerfile
      args:
        VITE_API_URL: http://localhost:4000
    ports: ["8080:8080"]
    depends_on: [api]
    restart: unless-stopped

volumes:
  ledger-prod:
```

**Check it works:** `docker compose -f docker-compose.prod.yml up --build` brings all three up with no crash loop

---

## 11.5 Run migrations on start, safely

**Why:** A new container with an old database schema breaks instantly. Migrations must run before the app serves traffic.

**Learn this:** Run migrations as a separate step, not inside the app's startup. If two containers start at once they would both migrate, and racing migrations corrupt the schema version table.

The CLI from step 4.4 compiles to `dist/db/migrate-cli.js`. (`dist/db/migrate.js` only exports a function: running it does nothing and exits 0.) It imports `config.ts`, so it needs the same environment as the API, or config validation stops it.

**File:** `docker-compose.prod.yml` — add the `migrate` service under `services:`, and make `api` wait for it

```yaml
services:
  # db: unchanged

  migrate:
    build:
      context: .
      dockerfile: apps/api/Dockerfile
    command: ["node", "dist/db/migrate-cli.js"]
    environment:
      NODE_ENV: production
      DATABASE_URL: postgres://ledger:${DB_PASSWORD}@db:5432/ledger
      WEB_ORIGIN: http://localhost:8080
      JWT_SECRET: ${JWT_SECRET}
    depends_on:
      db:
        condition: service_healthy
    restart: "no"

  api:
    # build, environment, ports, restart: unchanged
    depends_on:
      migrate:
        condition: service_completed_successfully
```

The migrations in `apps/api/migrations/` stay `.ts` files. Node 22 runs them directly (type stripping) because they are not inside `node_modules`.

**Check it works:** `docker compose -f docker-compose.prod.yml down -v`, then `up --build` — the `migrate` log shows one `Success:` line per migration and exits 0, then the API starts healthy

---

## 11.6 Use the production stack for a day

**Why:** The only way to find the gap between dev and prod is to live in prod for a bit.

**Learn this:** Things that only break here: a missing environment variable, a CORS origin hardcoded to `localhost:5173`, a cookie without `Secure`, a build-time variable you assumed was runtime.

```bash
docker compose -f docker-compose.prod.yml up --build -d
docker compose -f docker-compose.prod.yml logs -f api
```

**Check it works:** Log in, add a transaction, see the balance change — all against the production build

**Next:** Write down every difference you had to fix. That list is your deploy checklist for Phase 15.
