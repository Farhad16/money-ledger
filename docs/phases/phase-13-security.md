# Phase 13 — Security Hardening

**Duration:** 3 evenings · **Week 14** · **8 steps**

You already did the important one in Feature 04 — user scoping. This phase closes the rest of the ordinary holes, in the order they actually matter.

**Done when:** You have gone through the OWASP Top 10 against your own API and can say what you did about each item.

**Tools introduced:** helmet, CSP, Dependabot, log redaction, OWASP Top 10

---

## 13.1 Review every security header

**Why:** helmet sets about a dozen headers. Knowing what each one does is the difference between security and cargo cult.

**Learn this:** The important ones — `Content-Security-Policy` controls what the browser may load, `Strict-Transport-Security` forces HTTPS for future visits, `X-Content-Type-Options` stops the browser guessing file types. An API serving only JSON can have a very strict CSP.

**File:** `apps/api/src/app.ts`

```ts
app.use(
  helmet({
    // the API returns JSON only: it never needs to load anything
    contentSecurityPolicy: {
      directives: { defaultSrc: ["'none'"], frameAncestors: ["'none'"] },
    },
    hsts: { maxAge: 31536000, includeSubDomains: true },
    crossOriginResourcePolicy: { policy: "same-site" },
  }),
);
```

```bash
curl -I https://<your-app>.fly.dev/health
```

**Check it works:** Run your URL through securityheaders.com — aim for an A

**Read:** https://owasp.org/www-project-secure-headers/

---

## 13.2 Lock CORS to exact origins

**Why:** A permissive CORS setting lets any website make authenticated requests as your logged-in user.

**Learn this:** `origin: "*"` and `credentials: true` cannot be combined — browsers refuse it. If you ever feel tempted to reflect the request's origin back, that is the same hole with extra steps.

**File:** `apps/api/src/app.ts`

```ts
const allowed = new Set([config.WEB_ORIGIN, config.PREVIEW_ORIGIN].filter(Boolean));

app.use(
  cors({
    origin: (origin, cb) => {
      // no origin = curl, Bruno, server-to-server: allow
      if (!origin || allowed.has(origin)) return cb(null, true);
      cb(new AppError(403, "forbidden", "Origin not allowed"));
    },
    credentials: true,
    methods: ["GET", "POST", "PATCH", "DELETE"],
  }),
);
```

**Check it works:** A fetch from any other origin fails in the browser console with a CORS error

---

## 13.3 Rate limit the whole API, not just auth

**Why:** Feature 04 protected login. Everything else is still open to a script.

**Learn this:** Two tiers — a generous global limit only a bot would hit, and tight limits on expensive or sensitive routes. Key the limit by user id when authenticated, by IP when not, otherwise everyone behind one office IP shares a bucket.

**File:** `apps/api/src/middleware/limits.ts`

```ts
export const globalLimiter = rateLimit({
  windowMs: 60_000,
  limit: 120,
  keyGenerator: (req) => req.userId ?? ipKeyGenerator(req),
  standardHeaders: "draft-7",
});

export const writeLimiter = rateLimit({ windowMs: 60_000, limit: 30 });
export const reportLimiter = rateLimit({ windowMs: 60_000, limit: 20 });
```

**Check it works:** A loop of 200 requests in a minute starts getting 429 with your error shape

---

## 13.4 Cap the size of everything

**Why:** Without limits, one huge request body can exhaust your server's memory.

**Learn this:** Every input needs a ceiling — body size, array length, string length, page size. Zod already caps strings and arrays if you told it to. Go back and check that you did.

**File:** `apps/api/src/app.ts` and the schemas

```ts
app.use(express.json({ limit: "100kb" }));

// and in the schemas:
legs: z.array(legSchema).min(2).max(20),      // a 500-leg transaction is an attack
description: z.string().min(1).max(200),
limit: z.coerce.number().int().min(1).max(100).default(20),   // page size
```

**Check it works:** Posting a 1 MB body returns 413, and a 500-leg transaction is rejected by the schema

---

## 13.5 Get every secret out of the repository

**Why:** A secret in git history stays there forever, even after you delete the line.

**Learn this:** Three places secrets live — `.env` locally (gitignored), GitHub Secrets for CI, and the host's own secret store for production. A committed `.env.example` lists the _names_ with fake values, never real ones.

```bash
# check your history for anything that leaked:
git log -p | grep -iE "secret|password|api[_-]?key" | head -40

# rotate anything you find, then:
fly secrets set JWT_SECRET="$(openssl rand -base64 32)"
```

**Check it works:** Cloning the repo fresh gives you no way to reach any real environment

---

## 13.6 Watch your dependencies

**Why:** Most real-world compromises come through a dependency, not through your own code.

**Learn this:** Dependabot opens a PR when a package has a known vulnerability. Because you have CI and tests, merging those PRs is usually safe and takes a minute.

**File:** `.github/dependabot.yml`

```yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: "/"
    schedule: { interval: weekly }
    open-pull-requests-limit: 5
    groups:
      minor-and-patch:
        update-types: ["minor", "patch"]
```

**File:** `.github/workflows/ci.yml` (add to the check job)

```yaml
- run: pnpm audit --audit-level high
```

**Check it works:** Dependabot opens its first PR, CI runs on it, and you merge it

---

## 13.7 Make sure nothing sensitive reaches the logs

**Why:** Logs get shipped to third parties, kept for months, and read by whoever has access. A password in a log is a password leaked.

**Learn this:** Redact at the logger, not at each call site. If you rely on remembering to redact, you will forget exactly once — and once is enough.

**File:** `apps/api/src/logger.ts`

```ts
export const logger = pino({
  redact: {
    paths: [
      "req.headers.authorization",
      "req.headers.cookie",
      "res.headers['set-cookie']",
      "*.password",
      "*.passwordHash",
      "*.token",
      "*.accessToken",
      "*.body", // SMS bodies in Phase 16
    ],
    censor: "[redacted]",
  },
});
```

```bash
# prove it:
docker compose logs api | grep -iE "password|bearer |authorization" | head
```

**Check it works:** Log in while watching the logs — no password, no token, no cookie appears anywhere

---

## 13.8 Walk the OWASP Top 10 against your own API

**Why:** A checklist you actually apply beats a vague feeling that it is probably fine.

**Learn this:** Most of these you have already handled. The point of the exercise is to know _which_ ones, and to find the one or two you have not.

**File:** `docs/SECURITY.md`

```
A01 Broken access control    BR-7 user scoping + the 404-not-403 test    (7.6, 7.7)
A02 Cryptographic failures   argon2id, HTTPS only, httpOnly Secure       (F04.4.5, F04.4.8)
A03 Injection                Kysely parameterises everything; no raw
                             string SQL anywhere                          (4.3)
A04 Insecure design          append-only ledger, reversals not edits      (BR-4)
A05 Misconfiguration         helmet, strict CORS, no stack traces in prod (13.1)
A06 Vulnerable components    Dependabot + pnpm audit in CI                (13.6)
A07 Auth failures            rate limits, refresh rotation, short tokens  (F04.4.8, F04.4.9)
A08 Data integrity           lockfile committed, CI builds the image      (12.4)
A09 Logging failures         structured logs, redaction, Sentry           (13.7, 14.3)
A10 SSRF                     the API makes no outbound requests at all
```

**Check it works:** Every line has either a step number or a written reason why it does not apply here

**Read:** https://owasp.org/www-project-top-ten/
