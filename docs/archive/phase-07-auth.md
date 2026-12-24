# Phase 7 — Authentication

> **Being replaced by feature files.** After the foundation (Phases 0–5) the app is built
> one feature at a time — see [`docs/features/README.md`](../features/README.md), which
> lists which feature takes over which step here. Steps already moved: all → Feature 04.
> Steps not yet moved: build from this file until their feature is written.

**Duration:** 5 evenings · **Week 7** · **9 steps**

Registration, login, sessions that survive a refresh, and the rule that matters most in a solo project: one user can never see another user's money.

**Done when:** A test proving user A cannot read user B's transaction passes, and your session survives a page reload without storing a token where JavaScript can steal it.

**Implements:** FR-1.1, FR-7.1, FR-7.2, FR-7.3, BR-7

**Tools introduced:** argon2, jose, express-rate-limit, httpOnly cookies

---

## 7.1 Hash passwords with argon2

**Why:** If your database leaks, plain passwords are a disaster and weak hashes are barely better. argon2id is the current recommended choice.

**Learn this:** Hashing is one-way — you can check a password but never read it back. It is deliberately slow, so guessing millions of passwords is expensive. Never use SHA-256 for passwords: it is fast, which is exactly wrong here.

```bash
pnpm --filter @ledger/api add argon2
```

**File:** `apps/api/src/services/passwords.ts`

```ts
import argon2 from "argon2";

export const hashPassword = (plain: string) => argon2.hash(plain, { type: argon2.argon2id });

export const verifyPassword = (hash: string, plain: string) => argon2.verify(hash, plain);
```

**Check it works:** Hashing the same password twice gives two different strings, and both verify correctly

**Read:** https://github.com/ranisalt/node-argon2

---

## 7.2 Register a user with their starting accounts

**Why:** FR-1.1. A new user who sees an empty screen has nothing to do. Give them a working chart of accounts immediately.

**Learn this:** Creating the user and their 15 accounts happens in one database transaction. A half-created user with no accounts would be a broken state you would have to clean up by hand.

**File:** `apps/api/src/services/authService.ts`

```ts
async register(email: string, password: string) {
  const existing = await userRepo.byEmail(email);
  if (existing) throw new AppError(409, "conflict", "Email already registered");

  return db.transaction().execute(async (trx) => {
    const user = await trx
      .insertInto("users")
      .values({ email, password_hash: await hashPassword(password) })
      .returning(["id", "email", "timezone"])
      .executeTakeFirstOrThrow();

    await trx
      .insertInto("account")
      .values(DEFAULT_ACCOUNTS.map((a) => ({
        user_id: user.id,
        name: a.name,
        type: a.type,
        is_savings: a.isSavings ?? false,
      })))
      .execute();

    return user;
  });
}
```

**Check it works:** Registering creates exactly 15 accounts. Registering the same email twice returns 409

---

## 7.3 Issue an access token

**Why:** The browser needs to prove who it is on every request without sending the password again.

**Learn this:** A JWT is three base64 parts: header, payload, signature. The payload is readable by anyone — **never put a secret in it**. The signature only proves the server issued it and nobody edited it. Keep it short-lived (15 minutes) because you cannot un-issue one.

```bash
pnpm --filter @ledger/api add jose
```

**File:** `apps/api/src/services/tokens.ts`

```ts
import { SignJWT, jwtVerify } from "jose";
import { config } from "../config.js";

const secret = new TextEncoder().encode(config.JWT_SECRET);

export const signAccessToken = (userId: string) =>
  new SignJWT({ sub: userId })
    .setProtectedHeader({ alg: "HS256" })
    .setIssuedAt()
    .setExpirationTime("15m")
    .sign(secret);

export const verifyAccessToken = async (token: string) => {
  const { payload } = await jwtVerify(token, secret);
  return payload.sub as string;
};
```

**Check it works:** Paste a token into jwt.io — you can read the payload, and changing one character makes verification fail

**Read:** https://github.com/panva/jose

---

## 7.4 Add refresh tokens with rotation

**Why:** A 15-minute access token would log you out constantly. A refresh token quietly gets you a new one.

**Learn this:** Two rules make this safe. **httpOnly** means JavaScript cannot read the cookie, so a script injection cannot steal the session. **Rotation** means each refresh issues a new token and kills the old one — if a stolen token is ever used, the real user's next refresh fails and you know something is wrong.

**File:** `apps/api/migrations/004_refresh_token.ts`

```ts
await db.schema
  .createTable("refresh_token")
  .addColumn("id", "uuid", (c) => c.primaryKey().defaultTo(sql`gen_random_uuid()`))
  .addColumn("user_id", "uuid", (c) => c.notNull().references("users.id").onDelete("cascade"))
  .addColumn("token_hash", "text", (c) => c.notNull().unique())
  .addColumn("expires_at", "timestamptz", (c) => c.notNull())
  .addColumn("revoked_at", "timestamptz")
  .addColumn("created_at", "timestamptz", (c) => c.notNull().defaultTo(sql`now()`))
  .execute();
```

**File:** `apps/api/src/http/routes/auth.ts`

```ts
const cookieOptions = {
  httpOnly: true,
  secure: config.NODE_ENV === "production",
  sameSite: config.NODE_ENV === "production" ? ("none" as const) : ("lax" as const),
  path: "/auth",
  maxAge: 30 * 24 * 60 * 60 * 1000,
};

authRoutes.post("/refresh", async (req, res) => {
  const old = req.cookies.rt;
  const { userId, token } = await authService.rotateRefresh(old); // revokes the old one
  res.cookie("rt", token, cookieOptions);
  res.json({ data: { accessToken: await signAccessToken(userId) } });
});
```

**Check it works:** Refresh twice with the same old cookie — the second attempt fails with 401

---

## 7.5 Write the auth middleware

**Why:** One place decides whether a request is authenticated, and attaches `userId` for everything downstream.

**Learn this:** After this middleware, `req.userId` is guaranteed to exist. Every route and service below can rely on it without re-checking.

**File:** `apps/api/src/middleware/requireAuth.ts`

```ts
import type { RequestHandler } from "express";
import { verifyAccessToken } from "../services/tokens.js";
import { AppError } from "../errors.js";

declare module "express-serve-static-core" {
  interface Request {
    userId: string;
  }
}

export const requireAuth: RequestHandler = async (req, _res, next) => {
  const header = req.headers.authorization;
  if (!header?.startsWith("Bearer ")) {
    next(new AppError(401, "unauthenticated", "Sign in to continue"));
    return;
  }
  try {
    req.userId = await verifyAccessToken(header.slice(7));
    next();
  } catch {
    next(new AppError(401, "unauthenticated", "Session expired"));
  }
};
```

**Check it works:** Every route except `/health` and `/auth/*` returns 401 without a token

---

## 7.6 Audit every repository method for user scoping

**Why:** BR-7. This is the single most common serious bug in a solo project, and it is invisible until someone finds it.

**Learn this:** The rule is mechanical: every repository method takes `userId` first and every query filters on it. Add an ESLint comment or a code review checklist so you cannot forget.

```bash
# go through every file and confirm each query has a user filter:
grep -rn "selectFrom\|updateTable\|deleteFrom" apps/api/src/repositories/
```

**Check it works:** Every query you find either filters on `user_id` directly or joins a table that does. No exceptions

---

## 7.7 Write the security test that proves it

**Why:** A rule you have not tested is a rule you hope is true.

**Learn this:** It returns **404, not 403**. A 403 would confirm that the row exists, which leaks information about another user. "Not yours" and "not there" must look identical.

**File:** `apps/api/tests/security.test.ts`

```ts
describe("FR-7.3 cross-user access", () => {
  it("cannot read another user's transaction", async () => {
    const alice = await registerAndLogin("alice@x.com");
    const bob = await registerAndLogin("bob@x.com");

    const tx = await postTransaction(alice, lunchBody);

    const res = await request(app)
      .get(`/transactions/${tx.id}`)
      .set("Authorization", `Bearer ${bob.accessToken}`);

    expect(res.status).toBe(404); // never 403
  });

  it("cannot post a transaction against another user's account", async () => {
    const res = await request(app)
      .post("/transactions")
      .set("Authorization", `Bearer ${bob.accessToken}`)
      .send(bodyUsingAlicesAccounts);

    expect(res.status).toBe(404);
  });
});
```

**Check it works:** Both tests pass. Deliberately remove a `user_id` filter and watch one fail — then put it back

---

## 7.8 Rate limit the auth routes

**Why:** Without a limit, someone can try thousands of passwords per minute.

**Learn this:** Limit by IP on the login and register routes only. Limiting everything would block your own frontend during normal use.

```bash
pnpm --filter @ledger/api add express-rate-limit
```

**File:** `apps/api/src/http/routes/auth.ts`

```ts
import rateLimit from "express-rate-limit";

const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,
  standardHeaders: "draft-7",
  legacyHeaders: false,
  message: { error: { code: "rate_limited", message: "Too many attempts. Try again later." } },
});

authRoutes.post("/login", authLimiter, ...);
authRoutes.post("/register", authLimiter, ...);
```

**Check it works:** Eleven wrong logins in a row returns 429 with your error shape

**Read:** https://github.com/express-rate-limit/express-rate-limit

---

## 7.9 Log out and revoke

**Why:** Logging out must actually end the session, not just forget the token on the client.

**Learn this:** You cannot un-issue a JWT, so the access token stays valid until it expires — that is why 15 minutes matters. What you _can_ do is revoke the refresh token, so no new access token is ever issued.

**File:** `apps/api/src/http/routes/auth.ts`

```ts
authRoutes.post("/logout", async (req, res) => {
  if (req.cookies.rt) await authService.revokeRefresh(req.cookies.rt);
  res.clearCookie("rt", { path: "/auth" });
  res.status(204).end();
});
```

**Check it works:** After logout, calling `/auth/refresh` with the old cookie returns 401
