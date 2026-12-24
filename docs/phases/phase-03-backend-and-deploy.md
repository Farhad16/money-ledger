# Phase 3 — Backend Skeleton and First Deploy

**Duration:** 5 evenings · **Week 3** · **11 steps**

An Express server with proper structure, real logging, and a live URL. You deploy something almost empty on purpose — deployment pain gets worse the longer you wait.

**Done when:** A public URL returns `{"status":"ok"}` from `/health`, and your deployed frontend displays that status.

**Tools introduced:** Express 5, Zod, pino, helmet, cors, Docker, Fly.io, Cloudflare Pages

---

## 3.1 Set up the API package

**Why:** `tsx` runs TypeScript directly in development with instant restarts. No build step while you work.

**Learn this:**

- `scripts` and `devDependencies` are different sections. A script is a command you run; a
  dependency is a package pnpm installs. Put `"test": "vitest run"` under `devDependencies`
  and pnpm tries to install a package called `test`.
- Unlike web, nothing generates a tsconfig for the api, so you write both. `NodeNext` makes
  TypeScript check imports the way Node runs them, which is why imports end in `.js`.
- `tsconfig.build.json` reuses everything and only switches output on, into `dist/`.

```bash
pnpm --filter @ledger/api add express@^5
# typescript@^6: same as the root; typescript-eslint does not support 7 yet
pnpm --filter @ledger/api add -D typescript@^6 tsx @types/express @types/node
```

**File:** `apps/api/package.json` (replace the whole file — keep any dependency versions pnpm already wrote)

```json
{
  "name": "@ledger/api",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc -p tsconfig.build.json",
    "start": "node dist/server.js",
    "typecheck": "tsc --noEmit",
    "test": "vitest run --passWithNoTests"
  },
  "dependencies": {
    "@ledger/shared": "workspace:*",
    "express": "^5"
  },
  "devDependencies": {
    "@types/express": "^5.0.6",
    "@types/node": "^24.13.3",
    "tsx": "^4.23.15",
    "typescript": "^6.0.3"
  }
}
```

**File:** `apps/api/tsconfig.json`

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "types": ["node"],
    "noEmit": true
  },
  "include": ["src"]
}
```

**File:** `apps/api/tsconfig.build.json`

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "noEmit": false,
    "rootDir": "src",
    "outDir": "dist"
  },
  "exclude": ["src/**/*.test.ts"]
}
```

**Check it works:** Both tsconfig files exist. `pnpm --filter @ledger/api typecheck` passes once
step 3.2 adds the source files

**Read:** https://expressjs.com/en/5x/api.html

---

## 3.2 Split app.ts from server.ts

**Why:** This tiny split is what makes your API testable. Tests import the app and never open a port.

**Learn this:** `app.ts` builds and returns the Express app. `server.ts` is the only file that
calls `listen()`. Supertest in Feature 01 imports `createApp()` directly.

The `: Express` return type is required: the base config sets `declaration: true`, and without
it TypeScript fails with "the inferred type of createApp cannot be named".

**File:** `apps/api/src/app.ts`

```ts
import express, { type Express } from "express";

export function createApp(): Express {
  const app = express();
  app.use(express.json({ limit: "100kb" }));
  return app;
}
```

**File:** `apps/api/src/server.ts`

```ts
import { createApp } from "./app.js";

const app = createApp();
const port = Number(process.env.PORT ?? 4000);

app.listen(port, () => {
  console.log(`listening on ${port}`);
});
```

```bash
pnpm --filter @ledger/api typecheck
pnpm --filter @ledger/api dev
```

**Check it works:** Typecheck passes and `dev` logs "listening on 4000". `curl localhost:4000`
returns 404 — correct, there are no routes yet

---

## 3.3 Load and validate configuration at startup

**Why:** A missing database URL should crash the server on boot with a clear message, not fail on the first request at 2am.

**Learn this:** This is the fail-fast rule from the Twelve-Factor App: config lives in environment
variables, and the program refuses to start if config is wrong. `.env.example` is committed and
lists the names with safe values. `.env` is your real copy and is never committed.

```bash
# dotenv reads apps/api/.env into process.env
pnpm --filter @ledger/api add zod dotenv
```

**File:** `apps/api/src/config.ts`

```ts
import "dotenv/config";
import { z } from "zod";

const schema = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]).default("development"),
  PORT: z.coerce.number().default(4000),
  DATABASE_URL: z.string().min(1),
  WEB_ORIGIN: z.url(),
});

const parsed = schema.safeParse(process.env);
if (!parsed.success) {
  console.error(`Bad environment config:\n${z.prettifyError(parsed.error)}`);
  process.exit(1);
}

export const config = parsed.data;
```

**File:** `apps/api/.env.example`

```
NODE_ENV=development
PORT=4000
DATABASE_URL=postgres://ledger:ledger@localhost:5432/ledger
WEB_ORIGIN=http://localhost:5173
```

```bash
# your real config: a copy of the example, never committed (.gitignore has .env)
cp apps/api/.env.example apps/api/.env
```

`config.ts` only runs when something imports it. Make `server.ts` read the port from it, so
the check happens on boot.

**File:** `apps/api/src/server.ts` (replace the whole file)

```ts
import { createApp } from "./app.js";
import { config } from "./config.js";

const app = createApp();

app.listen(config.PORT, () => {
  console.log(`listening on ${config.PORT}`);
});
```

**Check it works:** Remove `DATABASE_URL` from `apps/api/.env` — the server exits immediately
with:

```text
Bad environment config:
✖ Invalid input: expected string, received undefined
  → at DATABASE_URL
```

Put the line back after.

**Read:** https://12factor.net/config

---

## 3.4 Add the health endpoint

**Why:** Every deploy platform pings this to decide whether your app is alive. It is also the first thing you will ever deploy.

**Learn this:** `currency` comes from `@ledger/shared`. It is the first value the api imports
from the shared package while running, not just as a type — step 3.9 needs that to work
inside Docker too.

**File:** `apps/api/src/app.ts` (the import at the top; the route inside `createApp`, before `return app`)

```ts
import { CURRENCY } from "@ledger/shared";

app.get("/health", (_req, res) => {
  res.json({ status: "ok", currency: CURRENCY, uptime: process.uptime() });
});
```

**Check it works:** `curl localhost:4000/health` returns JSON with `"status":"ok"` and
`"currency":"BDT"`

---

## 3.5 Build the error handler

**Why:** One place decides what the client sees. Without it, a thrown error leaks your stack trace to the internet.

**Learn this:** Express finds the error handler by its **four** arguments. Three arguments means normal middleware. Express 5 catches rejected promises in async handlers automatically — Express 4 did not.

**File:** `apps/api/src/errors.ts`

```ts
export class AppError extends Error {
  constructor(
    readonly status: number,
    readonly code: string,
    message: string,
    readonly details?: unknown,
  ) {
    super(message);
  }
}

export const notFound = (what: string) => new AppError(404, "not_found", `${what} not found`);
```

**File:** `apps/api/src/middleware/errorHandler.ts`

```ts
import type { ErrorRequestHandler } from "express";
import { AppError } from "../errors.js";
import { config } from "../config.js";

/** express.json() throws these (bad JSON 400, too large 413) before any route runs. */
const isBodyError = (err: unknown): err is { status: number; type: string } =>
  typeof err === "object" && err !== null && "type" in err && typeof err.type === "string" &&
  err.type.startsWith("entity.") && "status" in err && typeof err.status === "number";

export const errorHandler: ErrorRequestHandler = (err, _req, res, _next) => {
  if (err instanceof AppError) {
    res.status(err.status).json({
      error: { code: err.code, message: err.message, details: err.details },
    });
    return;
  }

  if (isBodyError(err)) {
    res.status(err.status).json({
      error: { code: "validation_failed", message: "Request body is not valid JSON" },
    });
    return;
  }

  console.error(err); // step 3.6 replaces this with the request's logger
  res.status(500).json({
    error: {
      code: "internal",
      message: config.NODE_ENV === "production" ? "Something went wrong" : String(err),
    },
  });
};
```

**File:** `apps/api/src/app.ts` — register it **last**, after every route

```ts
import { errorHandler } from "./middleware/errorHandler.js";

// ...routes above...
app.use(errorHandler);
```

**Check it works:**

- Add a temporary route that throws — you get a clean 500 JSON body, not an HTML stack trace
- `curl -X POST localhost:4000/health -H 'content-type: application/json' -d '{oops'` returns
  **400** `validation_failed`, not 500. Bad JSON is the client's mistake, so it must not
  look like a server crash.

**Read:** https://expressjs.com/en/guide/error-handling.html

---

## 3.6 Add structured logging with a request id

**Why:** `console.log` is unsearchable. JSON logs with a request id let you follow one request through every layer.

**Learn this:** Structured logging means each line is JSON. A log platform can then filter by field — "show me every line for request abc-123".

```bash
pnpm --filter @ledger/api add pino pino-http
pnpm --filter @ledger/api add -D pino-pretty
```

Two details the compiler enforces:

- `import { pinoHttp }` with braces. pino-http is a CommonJS package; under `NodeNext` its
  default import is the whole module object, and TypeScript says "This expression is not callable".
- `exactOptionalPropertyTypes` (base tsconfig) forbids `transport: undefined`. Spread the key in
  only when you want it.

**File:** `apps/api/src/logger.ts`

```ts
import pino from "pino";
import { pinoHttp } from "pino-http";
import { randomUUID } from "node:crypto";
import { config } from "./config.js";

const isProduction = config.NODE_ENV === "production";

export const logger = pino({
  level: isProduction ? "info" : "debug",
  ...(isProduction ? {} : { transport: { target: "pino-pretty" } }),
  // Set-Cookie carries the refresh token from Feature 04 on. Redact it now, before it exists.
  redact: ["req.headers.authorization", "req.headers.cookie", 'res.headers["set-cookie"]'],
});

export const httpLogger = pinoHttp({
  logger,
  genReqId: (req) => (req.headers["x-request-id"] as string) ?? randomUUID(),
});
```

**File:** `apps/api/src/app.ts` — register it as the **first** middleware, so every request is
logged and has `req.log`

```ts
import { httpLogger } from "./logger.js";

// first line after `const app = express();`
app.use(httpLogger);
```

**File:** `apps/api/src/middleware/errorHandler.ts` — swap the `console.error` line

```ts
  req.log.error({ err }, "unhandled error"); // and rename _req back to req
```

`req.log` exists only once `httpLogger` runs, which is why 3.5 used `console.error`.

**Check it works:** `curl localhost:4000/health -H 'authorization: Bearer x'` makes the dev
server log a "request completed" entry with a `req.id`, and the auth header shows as
`[Redacted]`. (pino-pretty spreads it over several lines in dev; in production it is one JSON line.)

**Read:** https://getpino.io/

---

## 3.7 Add helmet and CORS

**Why:** helmet sets security headers. CORS decides which websites are allowed to call your API from a browser.

**Learn this:** CORS is enforced by the browser, not your server. `credentials: true` plus an exact origin is required for cookie auth in Feature 04 — a wildcard origin will not work.

```bash
pnpm --filter @ledger/api add helmet cors
pnpm --filter @ledger/api add -D @types/cors
```

**File:** `apps/api/src/app.ts` (right after `app.use(httpLogger)`, before `express.json`)

```ts
import helmet from "helmet";
import cors from "cors";
import { config } from "./config.js";

app.use(helmet());
app.use(cors({ origin: config.WEB_ORIGIN, credentials: true }));
```

**Check it works:** `curl -I localhost:4000/health` shows headers like `x-content-type-options`

**Read:** https://helmetjs.github.io/

---

## 3.8 Add a 404 handler and graceful shutdown

**Why:** When the platform stops your container it sends SIGTERM. Finish in-flight requests instead of cutting them off.

**Learn this:** Order matters in Express. The 404 handler goes after all routes; the error handler goes last of all.

**File:** `apps/api/src/app.ts` (at the very end of createApp — the 404 handler goes just
above the `app.use(errorHandler)` you added in 3.5)

```ts
app.use((_req, res) => {
  res.status(404).json({ error: { code: "not_found", message: "Route not found" } });
});
app.use(errorHandler);
```

Express 5 calls the `listen` callback with an error when the port is busy. Without the
`if (err) throw err` line it prints "listening on 4000" even when it is not listening — easy
to hit when an old `dev` or a container still holds port 4000.

**File:** `apps/api/src/server.ts` (replace the whole file)

```ts
import { createApp } from "./app.js";
import { config } from "./config.js";
import { logger } from "./logger.js";

const app = createApp();

const server = app.listen(config.PORT, (err) => {
  if (err) throw err;
  logger.info(`listening on ${config.PORT}`);
});

const shutdown = (signal: string) => {
  logger.info({ signal }, "shutting down");
  server.close(() => process.exit(0));
  setTimeout(() => process.exit(1), 10_000).unref();
};

process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));
```

**Check it works:** `curl localhost:4000/nope` returns a JSON 404; pressing Ctrl+C logs "shutting down"

---

## 3.9 Write the API Dockerfile and run it locally

**Why:** The same image runs on your machine and in production. "Works on my laptop" stops being a thing.

**Learn this:** A multi-stage build compiles in a big image and copies only the result into a small one. Your final image ships no compiler and no dev dependencies.

- `.dockerignore` stops `COPY . .` from copying your Mac's `node_modules` over the ones
  installed in the image, and from baking `apps/api/.env` — your secrets — into it.
- `pnpm deploy` copies one package and its production dependencies into `/out`. Since pnpm 10
  it needs `--legacy` here; without it the build stops with `ERR_PNPM_DEPLOY_NONINJECTED_WORKSPACE`.

**Shared must be JavaScript in production.** `@ledger/shared` points at `src/index.ts`. That
is fine in dev: tsx and Vite run TypeScript. In the image, `pnpm deploy` puts shared inside
`node_modules`, and Node refuses to run `.ts` there — the container dies with
`ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING`.

The fix is an `exports` map with three entries. Each tool picks the first one it understands:

- `types` — TypeScript and your editor read the source. Change a type in shared and the
  api and web see it at once, with no build.
- `development` — tsx (with `--conditions=development`), Vite's dev server and Vitest run the
  source. Still no build while you work.
- `default` — everything else, like plain `node dist/server.js` and `vite build`, gets the
  compiled `dist/index.js`. So shared now needs a `build` script, and shared must be built
  before the api.

`--filter "@ledger/api..."` means "the api and everything it depends on". pnpm builds them in
order: shared first, then the api.

**File:** `packages/shared/package.json` (replace the whole file)

```json
{
  "name": "@ledger/shared",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "exports": {
    ".": {
      "types": "./src/index.ts",
      "development": "./src/index.ts",
      "default": "./dist/index.js"
    }
  },
  "scripts": {
    "build": "tsc -p tsconfig.build.json",
    "typecheck": "tsc --noEmit"
  }
}
```

**File:** `packages/shared/tsconfig.build.json`

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "rootDir": "src",
    "outDir": "dist"
  },
  "exclude": ["src/**/*.test.ts"]
}
```

```bash
# tsx must ask for the development entry, or it looks for dist/ that does not exist in dev
npm pkg set scripts.dev="tsx watch --conditions=development src/server.ts" --prefix apps/api
pnpm --filter "@ledger/api..." build
```

`pnpm dev` keeps working with no `dist/` at all, and `curl localhost:4000/health` still shows
`"currency":"BDT"`. After the build, `cd apps/api && node dist/server.js` serves the same
answer from compiled JavaScript.

**File:** `.dockerignore` (repo root — the build context)

```
**/node_modules
**/dist
**/.env
**/.env.*
!**/.env.example
.git
```

**File:** `apps/api/Dockerfile`

```dockerfile
FROM node:22-alpine AS build
WORKDIR /repo
RUN corepack enable
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json ./
COPY packages/shared/package.json packages/shared/
COPY apps/api/package.json apps/api/
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm --filter "@ledger/api..." build
RUN pnpm deploy --filter @ledger/api --prod --legacy /out

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /out ./
USER node
EXPOSE 4000
CMD ["node", "dist/server.js"]
```

Stop `pnpm dev` first — the container needs port 4000.

`-e NODE_ENV=production` matters: your `.env` says `development`, and `--env-file` would
override the Dockerfile's `ENV`. In development the logger loads `pino-pretty`, which is a
dev dependency and is not in the image, so the container crashes with
`unable to determine transport target for "pino-pretty"`.

```bash
docker build -f apps/api/Dockerfile -t ledger-api .
docker run --rm -p 4000:4000 --env-file apps/api/.env -e NODE_ENV=production ledger-api
```

**Check it works:** `curl localhost:4000/health` against the container returns
`"currency":"BDT"` — proof that shared runs as compiled JavaScript — and the container logs
plain JSON lines

**Read:** https://docs.docker.com/reference/dockerfile/

---

## 3.10 Deploy the API to a free host

**Why:** Get the first deploy done while there is nothing to break. Every later deploy is then a small change, not a leap.

**Learn this:** Free tiers usually sleep after idle time, so the first request can take a few seconds. That is fine for this project. Paid plans exist mainly to remove that cold start and add backups and support.

> **Check the price first.** Fly.io dropped its free tier for new accounts in 2024 and reportedly
> added a Free plan again in November 2026 (a card is required). Read https://fly.io/pricing
> before signing up. Free fallback: Render's free web service (no card; sleeps after 15 minutes
> idle) — the same Dockerfile works there.

```bash
# install flyctl, then from the repo root:
fly auth signup
fly launch --dockerfile apps/api/Dockerfile --no-deploy
# no database until Phase 4, but config.ts refuses to boot without these two;
# WEB_ORIGIN must be a full URL — step 3.11 replaces it with the real one
fly secrets set DATABASE_URL=postgres://placeholder WEB_ORIGIN=https://example.com
fly deploy
```

**Check it works:** `https://<your-app>.fly.dev/health` returns `{"status":"ok"}` from anywhere

**Read:** https://fly.io/docs/launch/

---

## 3.11 Deploy the frontend and point it at the live API

**Why:** Now both halves are live and talking. Everything after this is filling them in.

**Learn this:** Nothing on screen calls the API yet, so first add a small component that does.
It is your first `useQuery`: React Query calls `fetchHealth`, and gives you `isPending`,
`isError` and `data` instead of a `useEffect` and three `useState`s.

**File:** `apps/web/src/components/ApiStatus.tsx`

```tsx
import { useQuery } from "@tanstack/react-query";
import { env } from "@/env";

async function fetchHealth(): Promise<{ status: string }> {
  const res = await fetch(`${env.VITE_API_URL}/health`);
  if (!res.ok) throw new Error(`GET /health failed: ${res.status}`);
  return res.json();
}

export function ApiStatus() {
  const health = useQuery({ queryKey: ["health"], queryFn: fetchHealth });

  if (health.isPending) return <span>API: checking…</span>;
  if (health.isError) return <span>API: unreachable</span>;
  return <span>API: {health.data.status}</span>;
}
```

**File:** `apps/web/src/components/Layout.tsx` — show it in the header

```tsx
import { Outlet } from "react-router-dom";
import { ApiStatus } from "./ApiStatus";
import styles from "./Layout.module.css";

export function Layout() {
  return (
    <>
      <header className={styles.header}>
        Money Ledger · <ApiStatus />
      </header>
      <main className={styles.content}>
        <Outlet />
      </main>
    </>
  );
}
```

Check it locally first: run `pnpm dev` and open `http://localhost:5173` — the header says
`API: ok`. Commit and push, then:

The build command uses `"@ledger/web..."` for the same reason as the Dockerfile: `vite build`
reads shared's `default` entry, `dist/`, so shared must be built first once the web app
imports it.

```
# Cloudflare Pages > Connect to Git > repo: money-ledger
# Build command:      pnpm --filter "@ledger/web..." build
# Build output:       apps/web/dist
# Environment:        VITE_API_URL=https://<your-app>.fly.dev
#                     NODE_VERSION=22      (Vite 8 needs Node 20.19+ or 22.12+)
```

CORS only lets your own site call the API. Once Pages gives you a URL, tell the API about it:

```bash
fly secrets set WEB_ORIGIN=https://<your-project>.pages.dev
```

**Check it works:** Your deployed site shows `API: ok` in the header. `API: unreachable` plus
a CORS error in the browser console means `WEB_ORIGIN` does not match the Pages URL exactly.

**Read:** https://developers.cloudflare.com/pages/framework-guides/deploy-a-vite-site/
