# Phase 11 — Docker and Production Parity

**Duration:** 3 evenings · **Week 12** · **6 steps**

Make the thing that runs on your laptop identical to the thing that runs in production. Then "works on my machine" stops being a sentence you ever say.

**Done when:** `docker compose -f docker-compose.prod.yml up` runs the whole stack — database, API, frontend — and it behaves exactly like the deployed version.

**Tools introduced:** multi-stage builds, nginx, healthchecks, non-root containers

---

## 11.1 Finish the API image properly

**Why:** Your Phase 3 Dockerfile worked. This one is small, starts fast, and does not run as root.

**Learn this:** Three rules for a production image. Copy lockfiles before source so Docker can cache the install layer. Use a multi-stage build so no compiler ships. Never run as root — a container escape then gets a user with no privileges.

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
RUN pnpm --filter @ledger/api build
RUN pnpm deploy --filter @ledger/api --prod /out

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

**Check it works:** The image is under about 200 MB, and `docker inspect` shows the user is `node`, not root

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
RUN pnpm --filter @ledger/web build

FROM nginx:alpine
COPY apps/web/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /repo/apps/web/dist /usr/share/nginx/html
EXPOSE 8080
```

**Check it works:** Load the app, navigate to `/transactions`, press refresh — the page loads instead of 404ing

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

**File:** `docker-compose.prod.yml` (add this service)

```yaml
  migrate:
    build:
      context: .
      dockerfile: apps/api/Dockerfile
    command: ["node", "dist/db/migrate.js"]
    environment:
      DATABASE_URL: postgres://ledger:${DB_PASSWORD}@db:5432/ledger
    depends_on:
      db:
        condition: service_healthy
    restart: "no"

# then api depends_on migrate with condition: service_completed_successfully
```

**Check it works:** Wipe the volume, bring the stack up — migrations run once, then the API starts healthy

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
