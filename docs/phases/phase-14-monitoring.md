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

export const ctx = new AsyncLocalStorage<{ reqId: string; userId?: string }>();

// middleware, right after the http logger:
app.use((req, _res, next) => {
  ctx.run({ reqId: req.id as string, userId: req.userId }, next);
});

// then anywhere, with no plumbing:
export const log = {
  info: (obj: object, msg: string) => logger.info({ ...ctx.getStore(), ...obj }, msg),
  error: (obj: object, msg: string) => logger.error({ ...ctx.getStore(), ...obj }, msg),
};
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
        rate limit hit, refresh reuse detected, parse failure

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

**File:** `apps/api/src/instrument.ts` (imported first, before anything else)

```ts
import * as Sentry from "@sentry/node";

Sentry.init({
  dsn: config.SENTRY_DSN,
  environment: config.NODE_ENV,
  tracesSampleRate: 0.1,
  beforeSend(event) {
    // never let a body or token reach a third party
    delete event.request?.data;
    delete event.request?.cookies;
    return event;
  },
});

// in the error handler, attach the request id so logs and Sentry line up:
Sentry.withScope((scope) => {
  scope.setTag("reqId", req.id);
  Sentry.captureException(err);
});
```

**Check it works:** Throw a deliberate error in production — it appears in Sentry within a minute, tagged with a `reqId` you can grep in your logs

**Read:** https://docs.sentry.io/platforms/javascript/guides/express/

---

## 14.4 Separate health from readiness

**Why:** These answer different questions, and confusing them causes restart loops.

**Learn this:** **Health** means the process is alive — if it fails, restart me. **Readiness** means I can actually serve requests, database included — if it fails, stop sending me traffic but do not restart me. A dead database should not cause an infinite restart loop.

**File:** `apps/api/src/http/routes/health.ts`

```ts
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

**Check it works:** Stop the database container — `/health` stays 200 and `/ready` returns 503

---

## 14.5 Add free uptime monitoring

**Why:** If the whole host is down, your app cannot tell you about it. Something outside has to watch.

**Learn this:** Point it at `/ready`, not `/health` — you want to know when the app cannot actually work, not merely when the process died.

**Where:** UptimeRobot or Better Stack, free tier

```
Monitor:   https://<your-app>.fly.dev/ready
Interval:  5 minutes
Alert:     email, and Telegram if you want it on your phone
Expect:    HTTP 200 and the text "ready"

Also add a second monitor on the frontend URL.
```

**Check it works:** Stop your app on purpose — you get an alert, and a recovery message when it comes back

---

## 14.6 Log slow requests and slow queries

**Why:** NFR-1 says a monthly report answers in under 300ms. You cannot hold yourself to that without measuring it.

**Learn this:** Do not add a metrics system yet. A log line when something exceeds a threshold gives you 90% of the value for 1% of the work.

**File:** `apps/api/src/middleware/timing.ts`

```ts
app.use((req, res, next) => {
  const start = performance.now();
  res.on("finish", () => {
    const ms = Math.round(performance.now() - start);
    if (ms > 300) {
      log.warn({ ms, route: req.route?.path, method: req.method }, "slow request");
    }
  });
  next();
});
```

**On the database** (`postgresql.conf`, or Neon's settings)

```
log_min_duration_statement = 200   # log any query slower than 200ms
```

**Check it works:** Load a year of data, open the yearly report, and see whether anything crosses the threshold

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
