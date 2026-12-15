# Phase 23 — Scale Out: Two Instances, Redis and a Worker

**Duration:** 6 evenings · **Week 28–29** · **11 steps**

One user will never need two API instances. You run two anyway, because a second instance is the cheapest way to find every place the code quietly assumes it is alone. Each tool in this phase arrives only after you have watched the problem it fixes (ADR 0004). You measure before and after every change.

**Done when:** k6 reports zero failed requests while a deploy rolls through two API instances, the rate limit holds at 120 a minute across both, scheduled jobs run once in a separate worker, and `docs/design/scale-1000x.md` exists.

**Implements:** NFR-1 (measured), NFR-5 (deploys without downtime), ADR 0004 (load balancing, Redis, worker; API gateway discussed), BACKLOG B1, B2, B12

**Tools introduced:** k6, Nginx upstream load balancing, Redis, `@nest-lab/throttler-storage-redis`, a worker process, PgBouncer (discussed), API gateway (discussed)

**Before you start:** B1 (five years of seed data) and B2 (pg-boss behind `enqueue()`) are done. ADR 0004 puts B2 before this phase.

---

## 23.1 Measure first: a k6 baseline on staging

**Why:** "It feels fast" is not a number. Without a baseline you cannot tell whether anything in this phase helped, hurt or did nothing.

**Learn this:**

- A **load test** sends many requests on purpose and records how the server copes. **k6** runs a script of **virtual users (VUs)**: loops that act like one person each.
- **Throughput** is requests per second. **p95** is the time 95% of requests beat. It shows the slow tail that an average hides. NFR-1 is a p95 target: a monthly report under 300 ms.
- Test **staging, never production**: a second Compose project on the VPS (`/opt/ledger-staging`, `name: ledger-staging`, its own database seeded by B1, `staging.yourdomain.com` in Nginx). Run it at a quiet hour, because it shares the CPU with production.
- Raise the staging rate limit first: add `THROTTLE_LIMIT: z.coerce.number().default(120)` to `config.ts`, use it as the `limit` in 21.9's `ThrottlerModule.forRoot`, and set it high in staging's `api.env`. Otherwise you are load-testing the rate limiter.

**File:** `load/baseline.js`

```js
import http from "k6/http";
import { check, sleep } from "k6";

const BASE = __ENV.BASE_URL; // https://staging.yourdomain.com/api
const VUS = Number(__ENV.VUS ?? 10);

export const options = {
  stages: [{ duration: "30s", target: VUS }, { duration: "2m", target: VUS }, { duration: "30s", target: 0 }],
  thresholds: { "http_req_duration{name:monthly}": ["p(95)<300"], http_req_failed: ["rate<0.01"] }, // NFR-1
};

export function setup() {
  const res = http.post(`${BASE}/auth/login`, JSON.stringify({ email: __ENV.EMAIL, password: __ENV.PASSWORD }), {
    headers: { "Content-Type": "application/json" },
  });
  return { token: res.json("data.accessToken") }; // every body is { data } (INTERFACES §2)
}

export default function ({ token }) {
  const params = { headers: { Authorization: `Bearer ${token}` } };
  const month = `2025-${String(1 + Math.floor(Math.random() * 12)).padStart(2, "0")}`;
  check(http.get(`${BASE}/accounts`, { ...params, tags: { name: "accounts" } }), { "200": (r) => r.status === 200 });
  check(http.get(`${BASE}/reports/monthly?month=${month}`, { ...params, tags: { name: "monthly" } }), {
    "200": (r) => r.status === 200,
  });
  sleep(1); // a person pauses between screens
}
```

```bash
# on the server, so Dhaka's internet is not part of the number. Copy load/ there first (scp)
docker run --rm -i --network host -e BASE_URL=https://staging.yourdomain.com/api \
  -e EMAIL=... -e PASSWORD=... -e VUS=10 grafana/k6 run - < load/baseline.js
docker stats --no-stream        # in a second terminal while it runs: CPU per container
```

Run it with `VUS=10`, then 50, then 100, until p95 or the error rate breaks. Write each run in `docs/perf/baseline.md`: VUs, requests per second, p95 for `accounts` and `monthly`, failure rate, CPU of `api` and `db`.

**Check it works:** You have a table with at least three rows, and you can say which container hit 100% CPU first

**Read:** https://grafana.com/docs/k6/latest/using-k6/thresholds/

---

## 23.2 Run two API instances behind an Nginx upstream

**Why:** Two instances prove the API is **stateless**, and they are what makes a deploy without downtime possible (23.6).

**Learn this:**

- **Stateless** means an instance keeps nothing between requests that another instance would need. Your API already is: the access token is a JWT the client sends every time, and refresh tokens live in Postgres (F04.4.8). So you need no **sticky sessions** — the trick of always sending one user to the same instance, which apps that keep sessions in memory depend on.
- An Nginx **upstream** is a named group of servers. Nginx **load balances**: it spreads requests across them, round-robin by default.
- `max_fails=3 fail_timeout=10s` is a **passive health check**: after three failures, Nginx skips that instance for 10 seconds. Free Nginx has no **active** checks (calling `/ready` on a timer); that is an NGINX Plus feature. Docker's healthcheck and the deploy script do the active part.
- Honest expectation: Node runs your code on one CPU core. Two instances on a 2-vCPU box can almost double throughput if the API was the bottleneck, and change nothing if Postgres was. Your baseline tells you which.

**File:** `/opt/ledger/compose.yml` (replace the `api` service)

```yaml
x-api: &api
  image: ghcr.io/${GH_OWNER}/ledger-api:${IMAGE_TAG}
  env_file: api.env
  depends_on: { migrate: { condition: service_completed_successfully } }
  healthcheck: # /ready, not /health: "can serve requests", database included (14.4)
    test: ["CMD", "node", "-e", "fetch('http://localhost:4000/ready').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
    interval: 5s
    retries: 6
  stop_grace_period: 15s # SIGTERM, then 15 s to finish in-flight requests (3.8)
  restart: unless-stopped
  logging: { driver: json-file, options: { max-size: "10m", max-file: "5" } }

services:
  api1: { <<: *api, ports: ["127.0.0.1:4001:4000"] }
  api2: { <<: *api, ports: ["127.0.0.1:4002:4000"] }
```

**File:** `/etc/nginx/sites-available/ledger` (add at the top; change `location /api/`)

```nginx
upstream ledger_api {
  server 127.0.0.1:4001 max_fails=3 fail_timeout=10s;
  server 127.0.0.1:4002 max_fails=3 fail_timeout=10s;
  keepalive 16;                          # reuse connections to the instances
}

  location /api/ {
    proxy_pass http://ledger_api/;
    proxy_http_version 1.1;
    proxy_set_header Connection "";      # needed for keepalive
    # ...the four proxy_set_header lines from 22.6 stay...
    proxy_next_upstream error timeout http_502 http_503;
    proxy_next_upstream_tries 2;
  }
```

In `deploy.sh` (22.8), change `api` to `api1 api2` in both `docker compose` lines. Step 23.6 replaces them.

**Check it works:** Re-run the k6 baseline at the VUs where one instance broke, and add the row. `docker compose logs api1 api2 | grep "request completed" | awk '{print $1}' | sort | uniq -c` shows both instances serving

**Read:** https://nginx.org/en/docs/http/load_balancing.html

---

## 23.3 Find what breaks with two instances

**Why:** Nothing crashed in 23.2. The bugs of a second instance are silent: things happen twice, or not at all, or limits stop holding.

**Learn this:** Look for **state that lives in process memory**. Each instance has its own copy, so the instances disagree.

| Where | What goes wrong | Fix |
| --- | --- | --- |
| Throttler counters (21.9) | Each instance counts alone: the 120/min limit becomes about 240 | Shared counters in Redis (23.4) |
| `@Cron` in `JobQueue` (21.10) | Both instances fire the nightly rollup. Harmless for a rebuildable rollup; a double email (B5) is not | pg-boss schedules, run by the worker (23.5) |
| Any module-level `Map` or memoised value | Instance A updates it, instance B serves the old one | Delete it, or move it to Redis or Postgres |

```bash
grep -rnE "new Map\(|new Set\(|memo|cache" apps/api/src --include=*.ts | grep -v test
# the throttler, shown with numbers:
for i in $(seq 1 200); do curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Authorization: Bearer $TOKEN" https://staging.yourdomain.com/api/accounts; done | sort | uniq -c
```

**Check it works:** With the normal limit of 120, the loop shows 200 × `200` and **no** `429`. That is the bug, proven. Every `grep` hit is either fixed below or written down as safe

---

## 23.4 Share rate-limit counters in Redis

**Why:** The rate limit must count every request from one user, whichever instance served it.

**Learn this:**

- **Redis** is an in-memory key-value server. Every instance talks to the same one, so a counter there is shared. `INCR` adds one **atomically**: two instances incrementing at the same moment never lose a count. A key can expire by itself, which is exactly a rate-limit window.
- Counters can be lost on restart without harm, so Redis runs with no disk writes and a memory cap.
- Why not Nginx `limit_req`? One Nginx does see every request, but it only knows IPs. Your limits are per **user** (21.9), and only the app knows the user.
- Decide what happens when Redis is down. With this storage, requests fail. Rate limits protect; they are not correctness. For this app, **failing open** (allow the request, log a warning) is the better trade. Add it once you have watched it fail.

```bash
pnpm --filter @ledger/api add @nest-lab/throttler-storage-redis ioredis
```

`@nest-lab/throttler-storage-redis` 1.2.0 lists Nest up to 11 as peers (checked 2026-12-14), so
pnpm warns about Nest 12. It only calls `@nestjs/throttler` 6, which supports Nest 12. If it
fails at startup, write the storage yourself: one class with an `increment()` that runs Redis
`INCR` and `PEXPIRE` — about 15 lines, the same choice as `nestjs-zod` in 21.5.

`REDIS_URL` is **optional** in `config.ts` (`z.url().optional()`). Tests, CI, local dev and
the Phase 24 lab have no Redis: without it, keep the default in-memory storage.

**File:** `apps/api/src/app.module.ts` (the throttler import from 21.9)

```ts
ThrottlerModule.forRoot({
  throttlers: [{ ttl: 60_000, limit: config.THROTTLE_LIMIT }],
  // ADR 0004: shared by all instances. No REDIS_URL: in-memory, as in 21.9
  storage: config.REDIS_URL ? new ThrottlerStorageRedisService(new Redis(config.REDIS_URL)) : undefined,
}),
```

**File:** `/opt/ledger/compose.yml` (add it; add `redis: { condition: service_healthy }` to the anchor's `depends_on`; put `REDIS_URL=redis://redis:6379` in `api.env`)

```yaml
redis:
  image: redis:8-alpine
  command: ["redis-server", "--save", "", "--appendonly", "no", "--maxmemory", "64mb", "--maxmemory-policy", "allkeys-lru"]
  healthcheck: { test: ["CMD", "redis-cli", "ping"], interval: 5s }
  restart: unless-stopped
```

**Check it works:** The 23.3 loop now shows 120 × `200` and 80 × `429`. `docker compose exec redis redis-cli --scan | head` shows throttler keys

**Read:** https://redis.io/docs/latest/develop/data-types/strings/

---

## 23.5 Move jobs into a worker process

**Why:** Jobs and requests compete for the same CPU and memory. A heavy SMS reprocess or CSV import (B4) slows every page, and a crash in a job takes the API down with it.

**Learn this:** A **worker** is the same codebase started from a different **entry point**: `node dist/worker.js` instead of `dist/main.js`. It has no HTTP server. It only takes jobs from pg-boss and runs the schedules. ADR 0004 calls this the first thing worth running as a separate process. It is not a microservice: it shares the code, the database and the BR-1 transaction. Note: pg-boss already makes each job run once, even with two API instances. The worker split is about isolation, not correctness.

**File:** `apps/api/src/worker.ts`

```ts
import "./instrument.js"; // Sentry first (14.3): job errors must reach you too
import { NestFactory } from "@nestjs/core";
import { WorkerModule } from "./worker.module.js";

// ADR 0004: same code, different entry point. No HTTP server, so no controllers.
const app = await NestFactory.createApplicationContext(WorkerModule);
app.enableShutdownHooks(); // SIGTERM: stop taking jobs, finish the current one
```

`WorkerModule` imports `DatabaseModule`, the services the handlers need, and one provider that calls pg-boss `work()` for each job name and `schedule()` for the nightly rollup. A pg-boss schedule fires once even if you later run two workers, so `@nestjs/schedule` and every `@Cron` (21.10) are deleted. `AppModule` keeps only `JobQueue.enqueue()` (pg-boss `send`).

**File:** `/opt/ledger/compose.yml` (add)

```yaml
worker: { <<: *api, command: ["node", "dist/worker.js"], healthcheck: { disable: true } }
```

**Check it works:** Set the rollup schedule to every minute on staging. Exactly one `rollup completed` line appears per minute, from `worker`, never from `api1` or `api2`. Kill the worker mid-job: pg-boss retries it when the worker comes back

**Read:** https://docs.nestjs.com/standalone-applications

---

## 23.6 Roll a deploy through the instances with zero downtime

**Why:** Phase 22 dropped requests for a few seconds on every deploy. With two instances, one can serve while the other restarts.

**Learn this:**

- A **rolling deploy** replaces instances one at a time and waits for each to be healthy before moving on. Old and new code run side by side for a minute. That is why every migration must be backwards compatible (12.6).
- On SIGTERM the instance stops taking new connections and finishes the ones in flight (3.8). Nginx sees "connection refused" and sends the request to the other instance. The request never reached the stopping one, so the retry is safe.
- `proxy_next_upstream` leaves out `non_idempotent` on purpose. A POST that reached an instance is **never** sent again, so a transaction is never posted twice.

**File:** `/opt/ledger/deploy.sh` (replace the two `docker compose` lines)

```bash
docker compose pull
docker compose run --rm migrate                  # once, before any new code serves
for svc in api1 api2; do
  docker compose up -d --no-deps --wait "$svc"   # the other instance serves meanwhile
done
docker compose up -d --no-deps worker
```

**Check it works:** Start the k6 baseline against staging, run a staging deploy in the middle of it, and k6 ends with `http_req_failed` at `0.00%`

**Read:** https://nginx.org/en/docs/http/ngx_http_upstream_module.html#upstream

---

## 23.7 Compare BullMQ with pg-boss, and decide

**Why:** Redis is in the stack now, and BullMQ is the most popular Node queue. "We already have Redis" is how a second queue sneaks in. Decide on purpose.

**Learn this:** The deciding row is the first one. A **transactional enqueue** puts the job in the same database transaction as the ledger write: both happen, or neither. With a queue in another system, a crash between the commit and the enqueue loses the job. To prevent it you build an **outbox** table, which is pg-boss again, by hand.

| | pg-boss (Postgres) | BullMQ (Redis) |
| --- | --- | --- |
| Job saved with the ledger write | Yes, same transaction | No: needs an outbox |
| Durability | Postgres, already backed up (22.4) | Needs Redis persistence and `noeviction`; your Redis has neither |
| Throughput | Roughly hundreds of jobs a second | Roughly thousands or more |
| Looking at jobs | SQL | A dashboard (Bull Board) |
| New moving parts | None | Redis becomes critical |

**Exercise:** in a branch, port the `rollup` job to BullMQ and time 10,000 jobs both ways. Then write `docs/adr/0006-keep-pg-boss.md` with the numbers, and delete the branch.

**Check it works:** The ADR names the deciding row, and says what would change the decision: thousands of jobs a second, which one user never sends

**Read:** https://docs.bullmq.io/

---

## 23.8 Measure a cache for one slow report — only if the numbers say so

**Why:** B12 says do not cache until you have measured the need. Your 23.1 table either shows a report missing NFR-1 after B1's index and rollup work, or it does not.

**Learn this:**

- **Cache-aside:** read the cache; on a miss, compute the answer, store it, return it. The hard part is **invalidation**: knowing when a stored answer is wrong.
- **BR-3 makes this dangerous.** A stale report shows wrong money. So the key holds a per-user **version** that every ledger write bumps. Old entries are never read again, and they expire by themselves.
- The bump must sit on **every** write path: post, reverse, count adjustment, category change, SMS import, schedule posting. Forget one, and the report lies. That list is the real cost of a cache.

**File:** `apps/api/src/services/reportService.ts` (in a branch)

```ts
// B12 experiment. BR-3: never serve a report older than the latest ledger write.
async monthlyCached(userId: string, month: string): Promise<MonthlyReport> {
  const version = (await this.redis.get(`ledger:v:${userId}`)) ?? "0";
  const key = `report:monthly:${userId}:${version}:${month}`;
  const hit = await this.redis.get(key);
  if (hit) return JSON.parse(hit); // same JSON the API sends: money stays strings (BR-2)
  const report = await this.monthly(userId, month);
  await this.redis.set(key, JSON.stringify(report), "EX", 3600);
  return report;
}
// in every write path, AFTER the database transaction commits:
await this.redis.incr(`ledger:v:${userId}`);
```

**Check it works:** k6 before and after. Keep the cache only if `monthly` p95 drops clearly **and** NFR-1 fails without it. The likely result is "not needed": write the numbers in `docs/perf/baseline.md` and delete the branch. That is a good outcome

---

## 23.9 Count your database connections

**Why:** Every instance you add opens its own connections. Postgres has a hard limit, and each connection costs memory.

**Learn this:** Postgres starts one process per connection, a few MB each. `max_connections` defaults to 100. Now add up api1 + api2 + worker (each with its own pool, plus pg-boss's pool), migrate, and your `psql`. **PgBouncer** is a **connection pooler**: many app connections share a few real ones. In transaction mode it breaks anything that lives on a connection between transactions: session `SET`, session advisory locks, `LISTEN/NOTIFY`. Check pg-boss's needs before you add it.

```sql
select client_addr, state, count(*) from pg_stat_activity
where datname = 'ledger' group by 1, 2 order by 3 desc;
```

**Decision:** no PgBouncer. Set each pool's `max` explicitly (5 per instance is plenty) and keep the total under half of `max_connections`. Revisit when instances × pool size gets near the limit.

**Check it works:** Under the 23.1 load, the query shows a total under 50, and you can name the container behind each `client_addr`

**Read:** https://www.pgbouncer.org/features.html

---

## 23.10 Understand the API gateway, and do not build one

**Why:** ADR 0004 lists the API gateway as "discussed, not built". It comes up in every system design interview, so know exactly why you skip it.

**Learn this:** An **API gateway** is one front door for many backend services. On top of what Nginx does, it adds: an API key and quota per client, auth checked before any service sees the request, routing across many services owned by different teams, request reshaping, and usage analytics. Kong and AWS API Gateway are common ones. You have one service, one client (your PWA), and auth that must stay in the app (BR-7). Nginx already gives you TLS, routing, a body size cap, and rate limiting if you want it. A gateway here adds a hop, a config language and an outage risk, and solves nothing.

**Check it works:** You can say in three sentences when a gateway **would** earn its place: several services, outside API consumers with keys, or per-customer quotas

---

## 23.11 Write down what you would do at 1000× traffic

**Why:** This is the system design question, answered with your own numbers instead of buzzwords. It is written, not built.

**File:** `docs/design/scale-1000x.md`

```markdown
## Starting point (from docs/perf/baseline.md)
One VPS: N req/s at p95 X ms. 1000× = N×1000 req/s. The bottleneck at 2× was: ...

## In the order I would do it, each only when measured
1. Postgres first: bigger machine, query plans, rollups for every report
2. API: more instances behind a managed load balancer; still stateless
3. Read replica for reports. Replication lag means a replica can be seconds behind,
   so a user's own reads right after a write, and every balance (BR-3), go to the primary
4. Partition ledger_entry by month (range on occurred_at): old months stay small and
   cold. The primary key must include the date; every query must filter on it
5. PgBouncer, now justified by connection counts
6. Shard by user_id: BR-7 already scopes every query by user, and a transaction never
   spans users, so BR-1 still holds inside one shard
7. First real service split: SMS ingestion, which scales with message volume, not users

## What I would not do
Microservices for accounts, entries and transactions: BR-1 needs one transaction (ADR 0004)
```

**Check it works:** Every item names the measurement that would trigger it. Nothing in the list is "because big companies do it"
