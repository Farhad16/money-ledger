# Phase 14 — Logging and Monitoring

**Duration:** 3 evenings · **Week 15** · **7 steps**

Right now, if the app breaks at 2am you find out when you next open it. This phase means it tells you instead.

**Done when:** An error in production reaches you within a minute, carrying a request id that matches a line in your server logs.

**Implements:** NFR-8

**Tools introduced:** AsyncLocalStorage, Sentry, health vs ready, uptime alerts

---

## 14.1 Carry the request id through every layer

**Why:** One user action produces several log lines. Without a shared id you cannot tell which lines belong together.

**Learn this:** `AsyncLocalStorage` is Node's way of keeping a value available for the whole life of one request without passing it through every function argument. It is the right tool here and almost nowhere else.

**File:** `apps/api/src/context.ts`

```ts
import { AsyncLocalStorage } from "node:async_hooks";
import type { RequestHandler } from "express";
import { logger } from "./logger.js";

export const ctx = new AsyncLocalStorage<{ reqId: string; userId?: string }>();

/** Mount right after httpLogger, which sets req.id. requireAuth adds userId later. */
export const withContext: RequestHandler = (req, _res, next) => {
  ctx.run({ reqId: String(req.id) }, next);
};

// then anywhere, with no plumbing:
export const log = {
  info: (obj: object, msg: string) => logger.info({ ...ctx.getStore(), ...obj }, msg),
  warn: (obj: object, msg: string) => logger.warn({ ...ctx.getStore(), ...obj }, msg),
  error: (obj: object, msg: string) => logger.error({ ...ctx.getStore(), ...obj }, msg),
};
```

**File:** `apps/api/src/app.ts` — right after `app.use(httpLogger)`

```ts
app.use(withContext);
```

**File:** `apps/api/src/middleware/requireAuth.ts` — inside the `try`, right after `req.userId = ...`

```ts
const store = ctx.getStore();
if (store) store.userId = req.userId; // the user is known only from here on
```

**Check it works:** One API call produces several log lines that all carry the same `reqId`

---

## 14.2 Decide what to log, and at what level

**Why:** Logging everything is the same as logging nothing — you will never find the line that matters.

**Learn this:** Log the _decisions_ and the _edges_: a request finished, money was posted, auth failed, a job ran. Never log inside a loop, and never log a whole request body.

```
error   something broke and a user noticed
        unhandled exception, failed database write, failed job

warn    something is wrong but handled
        rate limit hit, parse failure, refresh reuse detected (Feature 13)

info    business events worth keeping
        user registered, transaction posted, rollup completed

debug   development only, off in production
        query shapes, cache decisions

NEVER LOG: request bodies, tokens, passwords, SMS text
```

**Check it works:** One minute of normal use produces maybe 20 log lines, not 2,000

---

## 14.3 Wire up Sentry

**Why:** Without it you only hear about errors the user bothers to report. With it you often fix a bug before anyone mentions it.

**Learn this:** Sentry groups identical stack traces into one issue with a count, so a hundred occurrences of the same bug is one item in your inbox. The free tier is generous enough for this project.

```bash
pnpm --filter @ledger/api add @sentry/node
pnpm --filter @ledger/web add @sentry/react
```

**File:** `apps/api/src/config.ts` — add to the schema. Optional, so dev and tests run without it (Sentry with no DSN sends nothing)

```ts
  SENTRY_DSN: z.url().optional(),
```

**File:** `apps/api/src/instrument.ts`

```ts
import * as Sentry from "@sentry/node";
import { config } from "./config.js";

Sentry.init({
  dsn: config.SENTRY_DSN,
  environment: config.NODE_ENV,
  beforeSend(event) {
    // never let a body or token reach a third party
    delete event.request?.data;
    delete event.request?.cookies;
    return event;
  },
});
```

**File:** `apps/api/src/server.ts` — first line, before every other import

```ts
import "./instrument.js";
```

This captures errors, which is what you need. Sentry's performance tracing would also need `node --import ./dist/instrument.js` in an ES module app; skip it.

**File:** `apps/api/src/middleware/errorHandler.ts` — in the 500 branch, next to `req.log.error(...)`, so logs and Sentry line up

```ts
Sentry.withScope((scope) => {
  scope.setTag("reqId", String(req.id));
  Sentry.captureException(err);
});
```

**File:** `apps/web/src/main.tsx` — before `createRoot(...)`

```ts
import * as Sentry from "@sentry/react";

Sentry.init({ dsn: import.meta.env.VITE_SENTRY_DSN, environment: import.meta.env.MODE });
```

```bash
# DSNs: Sentry > Settings > Projects > (one Node project, one React project) > Client Keys
fly secrets set SENTRY_DSN=<the Node project's DSN>
# Cloudflare Pages > Settings > Environment variables > Production: VITE_SENTRY_DSN=<the React project's DSN>
```

**Check it works:** Throw a deliberate error in production — it appears in Sentry within a minute, tagged with a `reqId` you can grep in your logs

**Read:** https://docs.sentry.io/platforms/javascript/guides/express/

---

## 14.4 Separate health from readiness

**Why:** These answer different questions, and confusing them causes restart loops.

**Learn this:** **Health** means the process is alive — if it fails, restart me. **Readiness** means I can actually serve requests, database included — if it fails, stop sending me traffic but do not restart me. A dead database should not cause an infinite restart loop.

**File:** `apps/api/src/app.ts` — replace the `/health` route from step 3.4

```ts
import { sql } from "kysely";
import { db } from "./db/index.js";

// liveness: no dependencies, must be instant
app.get("/health", (_req, res) => {
  res.json({ status: "ok", uptime: process.uptime(), version: process.env.GIT_SHA });
});

// readiness: checks the things it needs
app.get("/ready", async (_req, res) => {
  try {
    await sql`select 1`.execute(db);
    res.json({ status: "ready" });
  } catch {
    res.status(503).json({ status: "not_ready", reason: "database" });
  }
});
```

`GIT_SHA` tells you which commit is live. Nothing sets it yet, so pass it in at build time:

**File:** `apps/api/Dockerfile` — in the final stage, just before `CMD`

```dockerfile
ARG GIT_SHA=dev
ENV GIT_SHA=$GIT_SHA
```

**File:** `.github/workflows/ci.yml` — in the `deploy-api` job (12.7)

```yaml
      - run: flyctl deploy --remote-only --build-arg GIT_SHA=${{ github.sha }}
```

**Check it works:** `docker compose stop db` — `/health` stays 200 and `/ready` returns 503 (after up to 5 seconds, the pool's connection timeout). After the next deploy, the live `/health` shows the commit's `version`

---

## 14.5 Add free uptime monitoring

**Why:** If the whole host is down, your app cannot tell you about it. Something outside has to watch.

**Learn this:** Point it at `/ready`, not `/health` — you want to know when the app cannot actually work, not merely when the process died.

**Where:** UptimeRobot or Better Stack, free tier

```
Monitor:   https://<your-app>.fly.dev/ready
Interval:  5 minutes
Alert:     email, and Telegram if you want it on your phone
Expect:    HTTP 200 and the text "status":"ready"   (plain "ready" also matches "not_ready")

Also add a second monitor on the frontend URL.
```

**Check it works:** Stop your app on purpose — you get an alert, and a recovery message when it comes back

---

## 14.6 Log slow requests and slow queries

**Why:** NFR-1 says a monthly report answers in under 300ms. You cannot hold yourself to that without measuring it.

**Learn this:** Do not add a metrics system yet. A log line when something exceeds a threshold gives you 90% of the value for 1% of the work.

**File:** `apps/api/src/middleware/timing.ts`

```ts
import type { RequestHandler } from "express";
import { log } from "../context.js";

/** NFR-1: one warn line for any request slower than 300 ms. */
export const timing: RequestHandler = (req, res, next) => {
  const start = performance.now();
  res.on("finish", () => {
    const ms = Math.round(performance.now() - start);
    if (ms > 300) {
      log.warn({ ms, route: req.route?.path, method: req.method }, "slow request");
    }
  });
  next();
};
```

**File:** `apps/api/src/app.ts` — right after `app.use(withContext)` (14.1)

```ts
app.use(timing);
```

**On the database:** locally, add this to the `db` service in `docker-compose.yml`, then `docker compose up -d` and watch `docker compose logs -f db`. Neon's free plan does not show you server logs, so do this check locally.

```yaml
    command: ["postgres", "-c", "log_min_duration_statement=200"] # log any query slower than 200ms
```

**Check it works:** Load a year of data into your local database, open the monthly report (Feature 07), and see whether anything crosses either threshold

---

## 14.7 Make the alerts reach you

**Why:** An alert in a dashboard you do not open is not an alert.

**Learn this:** Alert only on things you would act on right now. Everything else is a log you read when you choose to. An alert that fires and is ignored trains you to ignore all of them.

```
ALERT NOW
  the site is down (uptime monitor)
  error rate spike in Sentry
  the nightly rollup job failed

JUST LOG IT
  a single 400 or 404
  one rate limit hit
  one slow request

Nightly job failures matter because they are silent:
nobody notices a rollup that did not run until a report looks wrong.
```

**Check it works:** You have received one real alert on your phone and know how it reads
