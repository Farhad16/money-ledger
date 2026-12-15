# Feature 04 — Register, log in, log out

**Duration:** 6–8 evenings · **8 steps** (F04.1–F04.8)

A visitor creates an account, logs in, stays logged in across a reload, and logs out.
Every route from Features 01–03 moves from the fixed dev user to a real login.

> **Read this first — what changed since this file was written.**
> This was written when login was the first feature. It now comes fourth.
>
> - **Already done in Feature 01** (accounts): the validation middleware (F04.4.2), the
>   one error shape (F04.4.3), tests against a real PostgreSQL (F04.4.4), translations
>   (F04.5.1) and the API client's base (F04.5.3). Read those steps as review and keep
>   only what is new for auth.
> - **New here:** replace the `devUser` middleware with `requireAuth` on every route
>   from Features 01–03 (F04.4.9), and add the *no login 401* test to each of them.
> - **First pass only.** Skip refresh-token *reuse detection* in F04.4.8 (the
>   `kind: "reused"` branch and its test) and the *cross-tab lock* in F04.5.2 (keep the
>   one-refresh-per-tab `refreshing ??=` part). Known limit until then: with two tabs
>   open, one may log out. Feature 13 adds both back.

Auth is also the hardest seam in the app. Cookies, CORS and token refresh fail without an
error message. You meet all of them here, once, with a table of fixes.

**Done when:** you register on your phone, reload and are still logged in, log out from
the menu, a protected page sends you back to log in, and the `devUser` middleware is gone.

**Prototype:** the target screens are listed in `docs/PROTOTYPE.md` under F04.

**Implements:** FR-1.1, FR-7.1, FR-7.2, FR-7.3, BR-7. Also NFR-2 (no token in logs) and
seam S6 (every string through `t()`).

**Replaces:** archived steps 7.1–7.9 and 8.3–8.6 (`docs/archive/`).

**Prerequisites:** Phases 0–5. Used here, not redone: `createApp` (3.2), `config` (3.3),
`AppError` and `errorHandler` (3.5), pino (3.6), helmet and CORS (3.7), the `users`
table (4.4), `userRepo` (4.7), Vitest (5.1), `DEFAULT_ACCOUNTS` (5.3), `account` (5.7).

**Tools introduced** (checked with `npm view`, 2026-12-11): argon2 0.45.2, jose 6.3.1,
cookie-parser 1.4.7, express-rate-limit 8.7.6, @testcontainers/postgresql 12.2.2,
supertest 7.3.2, i18next 27.2.11, react-i18next 18.0.3, react-hook-form 7.93.0,
@hookform/resolvers 7.0.13, @playwright/test 1.66.0.

> **Imports** are left out of most code blocks — your editor adds them. They are shown
> where they teach something (a moved path, a named export).

> **Where the money domain lives.** `packages/shared/src/domain/` (Phase 5). This file
> imports `DEFAULT_ACCOUNTS` from `@ledger/shared`.

---

## F04.1 Spec and UI

Two screens, plus the rules for the logged-in frame around every later screen.

### The user flow

```
                  open the app at any URL
                            │
                            ▼
             ┌──────────────────────────┐  network error  ┌─────────────┐
             │ checking                 │ ──────────────▶ │ unreachable │
             │ POST /auth/refresh       │ ◀── Try again ─ └─────────────┘
             └──────────────────────────┘
                │ 200              │ 401
                ▼                  ▼
     the page you asked for     /login ◀── "Have an account?" ── /register
                ▲                  │   ── "No account yet?" ──▶     │
                │    200 log in    │               201 register     │
                └──────────────────┴────────────────────────────────┘

 logged in ── Menu ▸ Log out ── POST /auth/logout ──▶ /login
 logged in ── any 401 ──▶ refresh ── 200 ──▶ retry once (the user notices nothing)
                                  └─ 401 ──▶ /login with "Your session expired"
```

### Screen: Register            route: /register        serves: FR-7.1, FR-1.1

```
Purpose      Create an account. You land on Home, logged in, with 15 starting accounts.

Wireframe    ┌────────────────────────────────────┐
             │                            বাংলা   │
             │ Create your account                │
             │ Email                              │
             │ [ you@example.com                ] │
             │ Enter a valid email address.       │  ← only when invalid
             │ Password                           │
             │ [ ●●●●●●●●●●●●●●●●●●      ] [Show] │
             │ At least 15 characters. A short    │
             │ sentence is easiest to remember.   │
             │ [ form-level error, if any ]       │
             │ [        Create account          ] │
             │ Already have an account? Log in    │
             └────────────────────────────────────┘
             Desktop: the same column, max 400px wide, centred.

Fields       email    · email    · trimmed, lower-cased, valid, ≤254 · validation.email
             password · password · 15–128 characters, nothing else   · validation.passwordTooShort,
                                                                       validation.passwordTooLong

States       idle            empty form, button enabled
             invalid         on submit each bad field shows its error; focus moves to the first
             submitting      button disabled, reads "Creating account…"
             409 conflict    under email: "An account with this email already exists. Log in instead?"
             400             as invalid (the server runs the same schema; rarely seen)
             429             form error: "Too many attempts. Try again in N minutes."
             500             form error: "Something went wrong. Try again."
             offline         form error: "Can't reach the server. Check your connection."
             success         logged in, sent to /

Actions      Create account  → POST /auth/register → /
             Show / Hide     → toggles the password text; never submits
             Log in link     → /login
             বাংলা / English → switches language, stays on the page

Copy         see the Copy table below

Access       Every input has a <label>. Hint and error are linked by aria-describedby; a bad
             field has aria-invalid. The form error is role="alert" (read at once). Show button:
             aria-label "Show password", aria-pressed true/false. autocomplete="email" and
             "new-password" so password managers offer to save. Paste is allowed.
             Focus order: language, email, password, Show, Create account, Log in link.
```

### Screen: Log in            route: /login        serves: FR-7.1, FR-7.2

```
Purpose      Get back into your ledger.

Wireframe    As Register, without the hint, plus a notice above the title:
             │ Your session expired. Please log in again. │  ← only after an expiry

Fields       email    · as Register
             password · 1–128 characters (no length rule: old passwords must keep working) · validation.required

States       idle, invalid, submitting ("Logging in…"), 429, 500, offline — as Register
             401        form error: "Email or password is wrong." Both fields keep their text
             expired    polite notice, until the next login
             success    back to the page you first asked for, or /

Actions      Log in → POST /auth/login → the saved page, or / · Create one → /register

Copy         see the Copy table below

Access       As Register. autocomplete="current-password". The expired notice is role="status".
```

### Screen: the logged-in frame            route: every route except /login, /register      serves: FR-7.2

```
Purpose      Keep private pages private, and keep you logged in without you noticing.

Wireframe    ┌────────────────────────────────────┐
             │ Ledger                      Menu ▾ │
             │          you@email.com · বাংলা ·    │  ← Menu open
             │          Log out                   │
             │ Logged in as you@email.com         │  ← one line at the top of Home
             └────────────────────────────────────┘

Fields       none

States       checking      every page load: "Checking your session…". Nothing private renders
             signed in     the page
             signed out    redirect to /login, remembering the page you wanted
             unreachable   "Can't reach the server. Check your connection." + Try again
             expired       a request got 401 and the refresh failed: /login with the notice
             logging out   Log out disabled while the request runs

Actions      Log out → POST /auth/logout → cached data cleared → /login

Copy         see the Copy table below

Access       The menu is <details>/<summary>: keyboard and screen reader support for free.
```

### Copy

Bangla is a first draft; have a native reader check it before Feature 12 (the Bangla pass).
English is the default (FR-10.6).

| Key                            | English                                                          | বাংলা                                                       |
| ------------------------------ | ---------------------------------------------------------------- | ----------------------------------------------------------- |
| `auth.email` / `auth.password` | Email / Password                                                 | ইমেইল / পাসওয়ার্ড                                           |
| `auth.show` / `auth.hide`      | Show / Hide                                                      | দেখান / লুকান                                               |
| `auth.showPassword`            | Show password                                                    | পাসওয়ার্ড দেখান                                             |
| `auth.checking`                | Checking your session…                                           | সেশন যাচাই করা হচ্ছে…                                       |
| `auth.unreachable`             | Can't reach the server. Check your connection.                   | সার্ভারে পৌঁছানো যাচ্ছে না। ইন্টারনেট সংযোগ দেখুন।            |
| `auth.sessionExpired`          | Your session expired. Please log in again.                       | আপনার সেশনের মেয়াদ শেষ। আবার লগ ইন করুন।                    |
| `auth.logout`                  | Log out                                                          | লগ আউট                                                      |
| `auth.login.title` / `.submit` | Log in                                                           | লগ ইন                                                       |
| `auth.login.submitting`        | Logging in…                                                      | লগ ইন হচ্ছে…                                                |
| `auth.login.wrongCredentials`  | Email or password is wrong.                                      | ইমেইল বা পাসওয়ার্ড ভুল।                                      |
| `auth.login.toRegister`        | No account yet? Create one                                       | অ্যাকাউন্ট নেই? নতুন খুলুন                                    |
| `auth.register.title`          | Create your account                                              | আপনার অ্যাকাউন্ট খুলুন                                        |
| `auth.register.submit`         | Create account                                                   | অ্যাকাউন্ট খুলুন                                              |
| `auth.register.submitting`     | Creating account…                                                | অ্যাকাউন্ট খোলা হচ্ছে…                                        |
| `auth.register.passwordHint`   | At least 15 characters. A short sentence is easiest to remember. | অন্তত ১৫টি অক্ষর। ছোট একটি বাক্য মনে রাখা সবচেয়ে সহজ।        |
| `auth.register.emailTaken`     | An account with this email already exists. Log in instead?       | এই ইমেইলে আগেই একটি অ্যাকাউন্ট আছে। লগ ইন করবেন?              |
| `auth.register.toLogin`        | Already have an account? Log in                                  | আগেই অ্যাকাউন্ট আছে? লগ ইন করুন                               |
| `validation.required`          | Fill this in.                                                    | এটি পূরণ করুন।                                               |
| `validation.email`             | Enter a valid email address.                                     | সঠিক ইমেইল ঠিকানা দিন।                                       |
| `validation.passwordTooShort`  | Use at least 15 characters.                                      | অন্তত ১৫টি অক্ষর দিন।                                        |
| `validation.passwordTooLong`   | Use at most 128 characters.                                      | সর্বোচ্চ ১২৮টি অক্ষর দিন।                                     |
| `errors.rate_limited`          | Too many attempts. Try again in {{minutes}} minutes.             | অনেকবার চেষ্টা করা হয়েছে। {{minutes}} মিনিট পরে আবার চেষ্টা করুন। |
| `errors.internal`              | Something went wrong. Try again.                                 | কিছু একটা ভুল হয়েছে। আবার চেষ্টা করুন।                        |
| `errors.network`               | Can't reach the server. Check your connection.                   | সার্ভারে পৌঁছানো যাচ্ছে না। ইন্টারনেট সংযোগ দেখুন।            |
| `common.retry`                 | Try again                                                        | আবার চেষ্টা করুন                                            |
| `lang.toggle`                  | বাংলা                                                            | English                                                     |
| `nav.menu`                     | Menu                                                             | মেনু                                                        |
| `home.signedInAs`              | Logged in as {{email}}                                           | {{email}} হিসেবে লগ ইন করা আছে                               |

Plus one `errors.<code>` key for every other code in INTERFACES §2.

### Security decisions behind these screens

- **One message for a wrong email and a wrong password.** "No account with that email"
  tells an attacker which emails are real. The server also takes the same time for both
  (F04.4.5).
- **Password rule: 15 to 128 characters, nothing else.** NIST SP 800-63B-4 §3.1.1.2: a
  password that is the *only* factor must be at least 15 characters; allow at least 64;
  **no** "one digit, one symbol" rules — they produce `Password1!`. NIST also asks for a
  blocklist of common passwords; the 15-character minimum already rules out nearly all of
  them, and a breach check is a backlog item.
- **Show/Hide and paste** are both NIST recommendations: 15+ characters on a phone invites typos.
- **A duplicate email on register returns 409.** That does reveal the email has an account.
  Hiding it needs "check your email to continue", which needs email sending — a non-goal
  until B5. For one or two users the leak is small, the rate limit caps guessing, and
  login — the route attackers hammer — reveals nothing.

**Read:** https://pages.nist.gov/800-63-4/sp800-63b.html

---

## F04.2 Contract

**Why:** both sides write against fixed shapes. The form validates with the exact schema
the server runs, so the rules cannot drift apart.

**Learn this:** an **envelope** is the fixed outer shape of every response: `{ data }` or
`{ error: { code, message, details } }` (INTERFACES §2). Screens switch on `code` and
translate it; they never show the server's `message`.

Feature 01 already added `zod` to `packages/shared` and created `http.ts` below. Check that
your file matches (every code, `FieldIssue`, the `retryAfterSeconds` detail) and fix only what
differs. `auth.ts` is new.

**File:** `packages/shared/src/http.ts` — the envelope, typed once (exists since Feature 01)

```ts
/** INTERFACES §2: the only error codes the API ever sends. */
export const ERROR_CODES = [
  "validation_failed",
  "unbalanced",
  "amount_immutable",
  "unauthenticated",
  "forbidden",
  "not_found",
  "conflict",
  "rate_limited",
  "internal",
] as const;
export type ErrorCode = (typeof ERROR_CODES)[number];

/** One problem with one field. `message` is a translation key (S6 rule 3). */
export type FieldIssue = { path: string; message: string };

export type Ok<T> = { data: T };
export type Err = {
  error: {
    code: ErrorCode;
    message: string;
    details?: FieldIssue[] | { retryAfterSeconds: number };
  };
};
```

**File:** `packages/shared/src/auth.ts` — export both files from `src/index.ts`

```ts
import { z } from "zod";

/** FR-7.1. NIST SP 800-63B-4 §3.1.1.2: a password that is the only factor needs 15+ characters. */
export const PASSWORD_MIN = 15;
/** NIST asks for at least 64. The cap stops someone posting a 1 MB "password". */
export const PASSWORD_MAX = 128;

// trim and lower-case first, then check the format. z.email().trim() checks before trimming.
const email = z
  .string()
  .trim()
  .toLowerCase()
  .pipe(z.email({ error: "validation.email" }).max(254, { error: "validation.email" }));

/** FR-7.1. No composition rules (no "one digit, one symbol"): NIST forbids them. */
export const registerSchema = z.object({
  email,
  password: z
    .string()
    .min(PASSWORD_MIN, { error: "validation.passwordTooShort" })
    .max(PASSWORD_MAX, { error: "validation.passwordTooLong" }),
});

/** FR-7.1. Login does not re-check the length rule: the rule may change, old passwords must still work. */
export const loginSchema = z.object({
  email,
  password: z
    .string()
    .min(1, { error: "validation.required" })
    .max(PASSWORD_MAX, { error: "validation.passwordTooLong" }),
});

/** FR-7.1, FR-7.2: what register, login and refresh all return. The refresh token travels in a cookie, never here. */
export const authResponseSchema = z.object({ accessToken: z.string() });
```

The same file holds `userSettingsSchema` (S5's `UserSettings` as Zod: `locale`,
`defaultAccountId`, `weekStartDay`, `notifications`, all optional), `meSchema` (`id`,
`email`, `timezone`, `budgetCycleStartDay`, `settings`), and `z.infer` types for each:
`RegisterInput`, `LoginInput`, `AuthResponse`, `UserSettings`, `Me`.

- **Schema messages are translation keys** (`validation.email`). The form shows them with
  `t()`; the server returns the same keys in `details` (S6 rule 3).
- **`z.email().trim()` does not work:** the format check runs before the trim, so
  `" a@x.com"` fails. Trim and lower-case a plain string, then `.pipe()` into `z.email()`.

### The endpoints

| Endpoint              | Sends                     | Success                              | Errors                                                                      |
| --------------------- | ------------------------- | ------------------------------------ | --------------------------------------------------------------------------- |
| `POST /auth/register` | `RegisterInput`           | 201 `{ accessToken }` + sets `rt`    | 400 `validation_failed` · 409 `conflict` · 429 `rate_limited` · 500 `internal` |
| `POST /auth/login`    | `LoginInput`              | 200 `{ accessToken }` + sets `rt`    | 400 · 401 `unauthenticated` (wrong email *or* password) · 429 · 500          |
| `POST /auth/refresh`  | the `rt` cookie           | 200 `{ accessToken }` + replaces `rt` | 401 (no, unknown, expired, revoked or reused cookie) · 500                  |
| `POST /auth/logout`   | the `rt` cookie, optional | 204 + clears `rt`                    | 500 only. No cookie is still 204, so logging out twice is fine              |
| `GET /me`             | `Authorization: Bearer …` | 200 `Me`                             | 401 · 500                                                                   |

None takes a row id, so none returns 404. Bad JSON is a 400, not a 500 (F04.4.3).

### The cookie contract

The refresh token travels only in this cookie. The access token travels only in the
`Authorization` header and lives only in memory.

| Attribute  | Value                              | Why                                                                                  |
| ---------- | ---------------------------------- | ------------------------------------------------------------------------------------ |
| Name       | `rt`                               | Short. The name is not secret                                                        |
| `HttpOnly` | always                             | JavaScript cannot read it, so an injected script cannot steal the session            |
| `Secure`   | production only                    | Sent only over HTTPS. Local dev is plain `http://localhost`                          |
| `SameSite` | `None` in production, `Lax` in dev | `localhost:5173` and `localhost:4000` are the **same site** (ports do not count), so `Lax` works. `*.pages.dev` and `*.fly.dev` are different sites; only `None` crosses, and `None` requires `Secure` |
| `Path`     | `/auth`                            | Sent only to `/auth/*`, never to `/accounts` or anything else                        |
| `Max-Age`  | 30 days                            | Matches the token. Each refresh issues a new one, so only 30 days *without opening the app* logs you out |
| `Domain`   | not set                            | Host-only: only the API's exact host receives it                                     |

> **Change `INTERFACES.md` in the same commit:** `POST /auth/register` returns
> `{ accessToken }` with 201, not `User` — register and login share one code path.
> `Err.details` is typed as above. `GET /me` is built now, read-only; `Me` gains
> `yearStartMonth` in Feature 12 with its column.

**Check it works:** `pnpm --filter @ledger/shared typecheck` passes, and
`registerSchema.parse({ email: " A@X.com ", password: "x".repeat(15) }).email` is `"a@x.com"`.

---

## F04.3 Database

**Why:** the refresh token must be checkable and revocable on the server. A JWT cannot be
revoked; a database row can.

**Learn this:** step 4.4's `users` already has `password_hash`, `settings jsonb` (S5),
`timezone` and `budget_cycle_start_day`. Missing: a rule that emails are lower-case, and
the `refresh_token` table.

**Think first:** why store a *hash* of each refresh token instead of the token? What could
someone do with a copy of this table if you stored the tokens?

**File:** `apps/api/migrations/NNN_auth.ts` — `NNN` is the next free number in
`apps/api/migrations/`. Phase 5 used `001`–`003` and Features 01–03 added theirs after that, so
`004` is taken. Kysely runs files in name order and refuses a new file that sorts before one
that already ran.

```ts
import { type Kysely, sql } from "kysely";

export async function up(db: Kysely<any>): Promise<void> {
  // FR-7.1: the schema lower-cases emails. This makes the database refuse any that slip past it.
  await db.schema
    .alterTable("users")
    .addCheckConstraint("users_email_lowercase", sql`email = lower(email)`)
    .execute();

  // FR-7.2: one row per refresh token ever issued. Rows are marked, never updated in place.
  await db.schema
    .createTable("refresh_token")
    .addColumn("id", "uuid", (c) => c.primaryKey().defaultTo(sql`gen_random_uuid()`))
    .addColumn("user_id", "uuid", (c) => c.notNull().references("users.id").onDelete("cascade"))
    .addColumn("family_id", "uuid", (c) => c.notNull())
    .addColumn("token_hash", "text", (c) => c.notNull().unique())
    .addColumn("expires_at", "timestamptz", (c) => c.notNull())
    .addColumn("used_at", "timestamptz")
    .addColumn("revoked_at", "timestamptz")
    .addColumn("created_at", "timestamptz", (c) => c.notNull().defaultTo(sql`now()`))
    .execute();

  await db.schema.createIndex("refresh_token_family_idx").on("refresh_token").column("family_id").execute();
  await db.schema.createIndex("refresh_token_user_idx").on("refresh_token").column("user_id").execute();
}

export async function down(db: Kysely<any>): Promise<void> {
  await db.schema.dropTable("refresh_token").execute();
  await db.schema.alterTable("users").dropConstraint("users_email_lowercase").execute();
}
```

| Piece                         | Why                                                                                     |
| ----------------------------- | --------------------------------------------------------------------------------------- |
| `users_email_lowercase` check | `A@x.com` and `a@x.com` must be one account. The database refuses anything not lower-case |
| `family_id`                   | Every token descended from one login shares it, so one update revokes the whole session  |
| `token_hash` UNIQUE           | The lookup key on every refresh. UNIQUE also creates its index                          |
| `used_at`                     | Set when a token is swapped. A second use of a used token means someone copied it       |
| `revoked_at`                  | Set by logout or by reuse detection. A revoked token never works again                  |
| `ON DELETE CASCADE`           | Deleting a user deletes their tokens (FR-7.5)                                           |
| index on `user_id`            | PostgreSQL does **not** index foreign keys itself; without it a user delete scans this table |

Add a `RefreshTokenTable` interface with these columns to `apps/api/src/db/types.ts`
(timestamps as `ColumnType<Date, Date | string, Date | string>`, `id` and `created_at`
as `Generated<…>`), and `refresh_token: RefreshTokenTable` to `DB`.

**Check it works:** after `pnpm --filter @ledger/api migrate`, `\d refresh_token` in psql
shows both indexes, and `insert into users (email, password_hash) values ('A@x.com', 'x');`
fails with `violates check constraint "users_email_lowercase"`.

---

## F04.4 Backend

Repository → service → route, then the tests. F04.4.2–F04.4.4 were built in Feature 01:
read them as review and change only what each one marks as new for auth.

### F04.4.1 Install, configure, and keep tokens out of the logs

**Think first:** the JWT secret signs every access token. If it leaks, what can someone
do? What do you do about it, and what happens to every logged-in user when you do?

```bash
pnpm --filter @ledger/api add argon2 jose cookie-parser express-rate-limit
pnpm --filter @ledger/api add -D @types/cookie-parser   # supertest and Testcontainers came in Feature 01
```

If pnpm warns "Ignored build scripts: argon2", it still loads from prebuilt binaries
(checked, macOS arm64); if not, `pnpm approve-builds`. **jose over jsonwebtoken:** jose is
ESM, typed and promise-based; jsonwebtoken (9.0.3) is callback-era CommonJS.

**File:** `apps/api/src/config.ts` — add to the schema, and to `.env.example`

```ts
  // FR-7.2: signs access tokens. 32+ random characters: `openssl rand -base64 48`
  JWT_SECRET: z.string().min(32),
```

**File:** `apps/api/src/logger.ts` — change two options from step 3.6

```ts
  level: config.NODE_ENV === "production" ? "info" : config.NODE_ENV === "test" ? "silent" : "debug",
  // NFR-2: the refresh token leaves in Set-Cookie and comes back in Cookie. Neither is ever logged.
  redact: ["req.headers.authorization", "req.headers.cookie", 'res.headers["set-cookie"]'],
```

**Why now, not Phase 13:** pino-http logs *response* headers too. From the first cookie,
the refresh token would be in your logs. (Checked: the line now reads `"set-cookie":"[Redacted]"`.)

Put a real value in your own `apps/api/.env` too, and in production before you deploy this
feature, or the deployed API crashes on boot:

```bash
fly secrets set JWT_SECRET="$(openssl rand -base64 48)"
```

**Check it works:** remove `JWT_SECRET` from `.env` — the server refuses to start.

---

### F04.4.2 One validation middleware

> **Built in Feature 01.** Review only: do not create the file again. Nothing changes for auth.

**Why:** every route validates and fails the same way. After it, services trust their input.

**Think first:** after validation passes, what is still *not* checked? (Hint: "this email
is free" and "this account is yours" need the database.)

**File:** `apps/api/src/middleware/validate.ts`

```ts
type Where = "body" | "query" | "params";

export const validate =
  (where: Where, schema: ZodType): RequestHandler =>
  (req, _res, next) => {
    const result = schema.safeParse(req[where]);
    if (!result.success) {
      const details = result.error.issues.map((i) => ({ path: i.path.join("."), message: i.message }));
      next(new AppError(400, "validation_failed", "Invalid request", details));
      return;
    }
    // Express 5 makes req.query a getter, so `req.query = ...` throws. This works for all three.
    Object.defineProperty(req, where, { value: result.data, writable: true, enumerable: true });
    next();
  };
```

**Gotcha:** in Express 5 `req.query = …` throws `Cannot set property query …
which has only a getter` (checked). `details` is cut to `{ path, message }`, so it never
echoes input such as a password.

**Check it works:** `POST /auth/register` with `{}` returns 400 with one `details` entry per field.

**Read:** https://expressjs.com/en/guide/migrating-5.html

---

### F04.4.3 Every error in one shape

**Think first:** a client sends `{oops` as a JSON body. Which code runs first, and what
status does step 3.5's handler return?

Answer: `express.json()` throws before any route runs. Step 3.5 already returns **400**
for it — if your handler has the `isBodyError` branch, skip the code below and just run
the check. New here: type `AppError.code` as `ErrorCode` from `@ledger/shared` (in
`errors.ts`), so a typo in a code fails to compile.

**File:** `apps/api/src/middleware/errorHandler.ts` — only if 3.5's handler lacks it: add between the `AppError` branch and the 500

```ts
/** express.json() throws these (bad JSON 400, too large 413) before any route runs. */
const isBodyError = (err: unknown): err is { status: number; type: string } =>
  typeof err === "object" && err !== null && "type" in err && typeof err.type === "string" &&
  err.type.startsWith("entity.") && "status" in err && typeof err.status === "number";

  // inside errorHandler:
  if (isBodyError(err)) {
    res.status(err.status).json({
      error: { code: "validation_failed", message: "Request body is not valid JSON" },
    });
    return;
  }
```

**Check it works:** `curl -X POST localhost:4000/auth/login -H 'content-type: application/json' -d '{oops'`
returns 400 `validation_failed`.

---

### F04.4.4 Test against a real PostgreSQL

> **Built in Feature 01.** `migrate.ts` (step 4.4), `vitest.config.ts`, `globalSetup.ts` and
> `setup.ts` already exist: do not replace them. **New for auth:** add the `JWT_SECRET` line
> to `apps/api/tests/setup.ts` (shown below). Without it `config.ts` refuses to load and every
> API test fails.

**Why:** mocks agree with broken SQL. Transactions, unique constraints and row locks —
all used here — exist only in a real database.

**Learn this:** **Testcontainers** starts a throwaway PostgreSQL in Docker for the run.
**supertest** calls the Express app in memory: no port, no network.

**Think first:** `config.ts` reads `DATABASE_URL` once, when first imported. A test file
imports `createApp` on line 1. If `beforeAll` sets `DATABASE_URL`, which URL does the pool use?

Answer: the old one — the pool exists before `beforeAll` runs (a common test-setup bug). Use two
Vitest hooks that run *before* test files load: **globalSetup** (once per run: start the
database, migrate) and **setupFiles** (once per file, before its imports). Migrating
becomes a function both the script and the tests call. **Kysely 0.29 moved `Migrator`
to `kysely/migration`** — the old import is a type error now (step 4.4 too).

**File:** `apps/api/src/db/migrate.ts`

```ts
import { promises as fs } from "node:fs";
import path from "node:path";
import { fileURLToPath } from "node:url";
import type { Kysely } from "kysely";
import { FileMigrationProvider, Migrator } from "kysely/migration"; // moved here in Kysely 0.29

const migrationFolder = fileURLToPath(new URL("../../migrations", import.meta.url));

/** Used by the migrate script (step 4.4) and by the test setup. Takes a db so it never reads config. */
export async function migrateToLatest(db: Kysely<any>): Promise<void> {
  const migrator = new Migrator({
    db,
    provider: new FileMigrationProvider({ fs, path, migrationFolder }),
  });
  const { error } = await migrator.migrateToLatest();
  if (error) throw error;
}
```

**File:** `apps/api/vitest.config.ts` (from Feature 01)

```ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "node",
    include: ["src/**/*.test.ts", "tests/**/*.test.ts"],
    globalSetup: ["tests/globalSetup.ts"], // once per run: start PostgreSQL, migrate
    setupFiles: ["tests/setup.ts"], // once per test file, before it imports anything
    hookTimeout: 60_000,
  },
});
```

**File:** `apps/api/tests/globalSetup.ts`

```ts
import { PostgreSqlContainer, type StartedPostgreSqlContainer } from "@testcontainers/postgresql";
import { Kysely, PostgresDialect } from "kysely";
import pg from "pg";
import type { TestProject } from "vitest/node";
import { migrateToLatest } from "../src/db/migrate.js";

let container: StartedPostgreSqlContainer | undefined;

export default async function setup(project: TestProject) {
  // CI passes a service container's URL. Locally, start a throwaway one.
  let url = process.env.TEST_DATABASE_URL;
  if (!url) {
    container = await new PostgreSqlContainer("postgres:17-alpine").start();
    url = container.getConnectionUri();
  }

  const db = new Kysely<any>({ dialect: new PostgresDialect({ pool: new pg.Pool({ connectionString: url }) }) });
  await migrateToLatest(db);
  await db.destroy();

  project.provide("databaseUrl", url);
  return async () => {
    await container?.stop();
  };
}

declare module "vitest" {
  export interface ProvidedContext {
    databaseUrl: string;
  }
}
```

**File:** `apps/api/tests/setup.ts`

```ts
// Runs before the test file imports config.ts, which reads these once at import time.
process.env.NODE_ENV = "test";
process.env.DATABASE_URL = inject("databaseUrl");
process.env.WEB_ORIGIN = "http://localhost:5173";
process.env.JWT_SECRET = "test-only-secret-that-is-at-least-32-chars"; // new in Feature 04

afterAll(async () => {
  const { db } = await import("../src/db/index.js");
  await db.destroy();
});
```

Add `"tests"` to `include` in `apps/api/tsconfig.json` so tests are typechecked.

Each test makes its own users with unique emails, so tests never collide, even in
parallel, and nothing needs truncating.

**Check it works:** with Docker running, `pnpm --filter @ledger/api test` starts a
container, runs, and removes it. CI sets `TEST_DATABASE_URL` instead.

**Read:** https://node.testcontainers.org/modules/postgresql/ · https://vitest.dev/config/

---

### F04.4.5 Hash passwords with argon2id

**Why:** if the database leaks, plain passwords are a disaster and fast hashes nearly as bad.

**Learn this:** hashing is one-way: you can check a password, never read it back.
**argon2id** is deliberately slow *and* memory-hungry, so guessing billions on a GPU is
expensive. Never SHA-256 for passwords: it is fast, which is exactly wrong.

**Think first:** why is a slow hash right for passwords but pointless for refresh tokens?
(How many guesses does a random 32-byte token need?)

**File:** `apps/api/src/services/passwords.ts`

```ts
import argon2, { type HashOptions } from "argon2";

// FR-7.1. OWASP's minimum for argon2id: 19 MiB memory, 2 passes, 1 thread.
// Small enough for a 256 MB free-tier machine; still costly for an attacker with a GPU.
const options = {
  type: argon2.argon2id,
  memoryCost: 19_456,
  timeCost: 2,
  parallelism: 1,
} satisfies HashOptions;

export const hashPassword = (plain: string) => argon2.hash(plain, options);

export const verifyPassword = (hash: string, plain: string) => argon2.verify(hash, plain);

let dummyHash: Promise<string> | undefined;

/** Login with an unknown email still pays for one verify, so response time does not reveal which emails exist. */
export async function verifyAgainstDummy(plain: string): Promise<false> {
  dummyHash ??= hashPassword("not-a-real-password-only-for-timing");
  await argon2.verify(await dummyHash, plain);
  return false;
}
```

**Why these numbers:** node-argon2's defaults (64 MiB, 3 passes, 4 threads) could run a
256 MB free-tier machine out of memory with a few logins at once. The parameters are
stored inside each hash, so raising them later still verifies old ones;
`argon2.needsRehash()` says when to re-hash at login.

**Check it works:** one password hashed twice gives two different strings (random salt),
both verify, and each starts `$argon2id$v=19$m=19456,t=2,p=1$`.

**Read:** https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

---

### F04.4.6 Repositories that can join a transaction

**Why:** register writes one user and 15 accounts all-or-nothing (FR-1.1). But all SQL
lives in repositories, never in the service.

**Learn this:** a Kysely transaction (`trx`) has the same methods as `db`. So each method
takes an optional last argument `ex: Executor = db`. Alone, it uses the pool; given `trx`,
it joins the open transaction. The *service* decides where a transaction starts and ends.

**Think first:** a repository method called with `trx` throws. What happens to rows other
repositories already wrote in that transaction?

**File:** `apps/api/src/db/index.ts` — add

```ts
/** The plain db or an open transaction. Repositories accept either, so a service can group writes. */
export type Executor = Kysely<DB>;
```

**File:** `apps/api/src/repositories/userRepo.ts` — `byEmail` (4.7) now selects only
`id, password_hash` and carries a "BR-7 exception" comment. Add `create`, and `me(userId)`,
which selects `id, email, timezone, budget_cycle_start_day, settings` for that id and
maps them to the camelCase `Me` shape:

```ts
  /** FR-7.1. Throws a unique violation (23505) if the email is taken. */
  create(input: { email: string; passwordHash: string }, ex: Executor = db) {
    return ex
      .insertInto("users")
      .values({ email: input.email, password_hash: input.passwordHash })
      .returning("id")
      .executeTakeFirstOrThrow();
  },
```

**File:** `apps/api/src/repositories/accountRepo.ts` — exists since Feature 01. Add
`createMany(userId, accounts, ex = db)`: it inserts one row per account (`user_id`, `name`,
`type`, `is_savings: a.isSavings ?? false`) through `ex`. Feature 01 probably has `byId`
already; check it has the shape every repository copies:

```ts
  /** BR-7: another user's id returns undefined, exactly like a missing one. */
  byId(userId: string, accountId: string) {
    return db
      .selectFrom("account")
      .select(["id", "name", "type"])
      .where("user_id", "=", userId)
      .where("id", "=", accountId)
      .executeTakeFirst();
  },
};
```

**File:** `apps/api/src/repositories/refreshTokenRepo.ts` — `insert(userId, { familyId,
tokenHash, expiresAt }, ex)` and `markUsed(userId, id, ex)` (sets `used_at = now`) are
plain one-statement methods. The two worth reading:

```ts
  /**
   * FR-7.2. BR-7 exception: the token is how we learn the userId. Only authService calls this.
   * FOR UPDATE: inside a transaction, a second refresh with the same token waits for the first.
   */
  findByHash(tokenHash: string, ex: Executor = db) {
    return ex
      .selectFrom("refresh_token")
      .selectAll()
      .where("token_hash", "=", tokenHash)
      .forUpdate()
      .executeTakeFirst();
  },

  markUsed(userId: string, id: string, ex: Executor = db) {
    return ex
      .updateTable("refresh_token")
      .set({ used_at: new Date() })
      .where("user_id", "=", userId)
      .where("id", "=", id)
      .execute();
  },

  /** FR-7.2: ends one login session (logout) or a stolen one (reuse detected). */
  revokeFamily(userId: string, familyId: string, ex: Executor = db) {
    return ex
      .updateTable("refresh_token")
      .set({ revoked_at: new Date() })
      .where("user_id", "=", userId)
      .where("family_id", "=", familyId)
      .where("revoked_at", "is", null)
      .execute();
  },
};
```

**Check it works:** `pnpm --filter @ledger/api typecheck` passes.

---

### F04.4.7 Access tokens and refresh tokens

**Learn this:** two tokens, two jobs.

- The **access token** is a **JWT**: header, payload, signature, base64-encoded. Anyone can
  *read* the payload (never put a secret in it); the signature proves the server issued it
  unchanged. It lives 15 minutes, because once issued it cannot be taken back.
- The **refresh token** is a random string, stored hashed. Its only job is to get a new
  access token. Because it is a database row, it *can* be revoked.

**Think first:** a stolen access token cannot be revoked. What limits the damage?

**File:** `apps/api/src/services/tokens.ts`

```ts
const secret = new TextEncoder().encode(config.JWT_SECRET);

/** FR-7.2: short, because a JWT cannot be taken back once issued. */
export const ACCESS_TOKEN_TTL = "15m";
/** FR-7.2: how long you stay logged in without opening the app. Each refresh restarts it. */
export const REFRESH_TOKEN_TTL_MS = 30 * 24 * 60 * 60 * 1000;

export const signAccessToken = (userId: string) =>
  new SignJWT()
    .setProtectedHeader({ alg: "HS256" })
    .setSubject(userId)
    .setIssuedAt()
    .setExpirationTime(ACCESS_TOKEN_TTL)
    .sign(secret);

/** Throws if the signature is wrong, the token expired, or the algorithm is not HS256. */
export async function verifyAccessToken(token: string): Promise<string> {
  const { payload } = await jwtVerify(token, secret, { algorithms: ["HS256"] });
  if (!payload.sub) throw new Error("token has no subject");
  return payload.sub;
}

/** 32 random bytes: unguessable, so a fast hash is safe to store (unlike a password). */
export const newRefreshToken = () => randomBytes(32).toString("base64url");

export const hashToken = (token: string) => createHash("sha256").update(token).digest("hex");
```

`algorithms: ["HS256"]` stops a token that claims a different algorithm from being accepted.

**Check it works:** paste an access token into https://jwt.io — you can read `sub` and
`exp`. Change one character and `verifyAccessToken` throws.

**Read:** https://github.com/panva/jose

---

### F04.4.8 The auth service

> **First pass.** The code below includes reuse detection, which waits for Feature 13. Until
> then, replace the whole `if (row.used_at) { … }` block with one line, so a used token is
> simply refused. Do **not** just delete the block: then `used_at` is never checked and an old
> cookie works forever.
>
> ```ts
> if (row.used_at) return { kind: "invalid" } as const; // Feature 13: revoke the family instead
> ```
>
> Also delete the `if (outcome.kind === "reused") { logger.warn(…) }` lines after the
> transaction: with no `"reused"` outcome left, TypeScript rejects that comparison.

**Learn this — rotation and reuse detection.** Each refresh marks the old token *used* and
issues a new one in the same **family**. A used token never legitimately comes back. If it
does, someone has a copy, and you cannot tell which caller is the thief — so revoke the
whole family. Both must log in again, and the copy is dead.

**Think first:** reuse is detected. Inside the transaction callback you revoke the family,
then `throw` a 401. What is in the database afterwards?

**File:** `apps/api/src/services/authService.ts`

```ts
export type Session = { accessToken: string; refreshToken: string };

const sessionExpired = () => new AppError(401, "unauthenticated", "Session expired");

async function startSession(userId: string, familyId: string, ex: Executor = db): Promise<Session> {
  const refreshToken = newRefreshToken();
  await refreshTokenRepo.insert(
    userId,
    { familyId, tokenHash: hashToken(refreshToken), expiresAt: new Date(Date.now() + REFRESH_TOKEN_TTL_MS) },
    ex,
  );
  return { accessToken: await signAccessToken(userId), refreshToken };
}

const isUniqueViolation = (err: unknown, constraint: string) =>
  typeof err === "object" &&
  err !== null &&
  "code" in err &&
  err.code === "23505" &&
  "constraint" in err &&
  err.constraint === constraint;

export const authService = {
  /** FR-7.1, FR-1.1: the user and their 15 accounts exist together or not at all. */
  async register(input: RegisterInput): Promise<Session> {
    // Hash before BEGIN: never hold a pooled connection during a slow hash.
    const passwordHash = await hashPassword(input.password);
    try {
      return await db.transaction().execute(async (trx) => {
        const user = await userRepo.create({ email: input.email, passwordHash }, trx);
        await accountRepo.createMany(user.id, DEFAULT_ACCOUNTS, trx);
        return startSession(user.id, randomUUID(), trx);
      });
    } catch (err) {
      // The unique index is the real guard. A "check first" query would race.
      if (isUniqueViolation(err, "users_email_key")) {
        throw new AppError(409, "conflict", "Email already registered");
      }
      throw err;
    }
  },

  /** FR-7.1: one answer for "no such email" and "wrong password". */
  async login(input: LoginInput): Promise<Session> {
    const user = await userRepo.byEmail(input.email);
    const ok = user
      ? await verifyPassword(user.password_hash, input.password)
      : await verifyAgainstDummy(input.password);
    if (!user || !ok) throw new AppError(401, "unauthenticated", "Email or password is wrong");
    return startSession(user.id, randomUUID());
  },

  /** FR-7.2: rotate. The old token dies; a second use of it ends the whole family. */
  async refresh(rawToken: string | undefined): Promise<Session> {
    if (!rawToken) throw sessionExpired();

    const outcome = await db.transaction().execute(async (trx) => {
      const row = await refreshTokenRepo.findByHash(hashToken(rawToken), trx);
      if (!row || row.revoked_at || row.expires_at <= new Date()) return { kind: "invalid" } as const;
      if (row.used_at) {
        await refreshTokenRepo.revokeFamily(row.user_id, row.family_id, trx);
        return { kind: "reused", userId: row.user_id } as const;
      }
      await refreshTokenRepo.markUsed(row.user_id, row.id, trx);
      return { kind: "ok", session: await startSession(row.user_id, row.family_id, trx) } as const;
    });

    // Throw AFTER the transaction. Throwing inside would roll back the revoke.
    if (outcome.kind === "reused") {
      logger.warn({ userId: outcome.userId }, "refresh token reused; session family revoked");
    }
    if (outcome.kind !== "ok") throw sessionExpired();
    return outcome.session;
  },

  /** FR-7.2: ends this device's session. No cookie, unknown cookie: still fine. */
  async logout(rawToken: string | undefined): Promise<void> {
    if (!rawToken) return;
    const row = await refreshTokenRepo.findByHash(hashToken(rawToken));
    if (row) await refreshTokenRepo.revokeFamily(row.user_id, row.family_id);
  },

  /** A valid token for a user that no longer exists is a dead session, not a 404. */
  async me(userId: string): Promise<Me> {
    const me = await userRepo.me(userId);
    if (!me) throw sessionExpired();
    return me;
  },
};
```

Each comment in that file marks a bug in the old steps: no "is this email taken?" query
(two requests could both see "free"; the UNIQUE index decides), hashing before `BEGIN`
(never hold a pooled connection for tens of milliseconds), and throwing *after* the
transaction (inside, it would roll back the revoke).

**Read:** https://auth0.com/docs/secure/tokens/refresh-tokens/refresh-token-rotation

---

### F04.4.9 Routes, the cookie, rate limiting, requireAuth

**Think first:** the login limit counts by IP. On Fly.io every request reaches Express from
Fly's proxy. Which IP does the limiter see, and what does that do to your users?

**File:** `apps/api/src/types/express.d.ts` — Feature 01 created it so `devUser` could set
`req.userId`. Add the `rateLimit` line; keep the rest.

```ts
// Adds userId to every Express Request. Set only by requireAuth.
// `declare global` works under pnpm; `declare module "express-serve-static-core"` may not,
// because pnpm does not hoist that package where your code can resolve it.
import type { RateLimitInfo } from "express-rate-limit";

declare global {
  namespace Express {
    interface Request {
      userId?: string;
      rateLimit?: RateLimitInfo; // set by express-rate-limit
    }
  }
}
```

**Gotcha:** `declare module "express-serve-static-core"` fails to compile here
(checked): under pnpm that package is not resolvable from `apps/api`, so TypeScript made a
new empty module instead of extending the real one. `declare global` extends the `Express`
namespace that `@types/express` itself uses. `userId` is optional because it really is
missing until `requireAuth` runs.

**File:** `apps/api/src/middleware/requireAuth.ts`

```ts
/** FR-7.2, FR-7.3: the only place that turns a token into a userId. */
export const requireAuth: RequestHandler = async (req, _res, next) => {
  const header = req.headers.authorization;
  if (!header?.startsWith("Bearer ")) {
    next(new AppError(401, "unauthenticated", "Sign in to continue"));
    return;
  }
  try {
    req.userId = await verifyAccessToken(header.slice("Bearer ".length));
  } catch {
    next(new AppError(401, "unauthenticated", "Session expired"));
    return;
  }
  next(); // outside the try: an error in a later handler must not turn into a 401
};

/** Read the userId in a route behind requireAuth. Throws rather than trusting a `!`. */
export function userIdOf(req: Request): string {
  if (!req.userId) throw new AppError(401, "unauthenticated", "Sign in to continue");
  return req.userId;
}
```

**Gotcha:** keep `next()` outside the `try`. Inside it, an error from a later handler becomes
"Session expired".

**File:** `apps/api/src/http/routes/auth.ts`

```ts
export const REFRESH_COOKIE = "rt";

const isProd = config.NODE_ENV === "production";

/** FR-7.2. Why each flag: see F04.2 "The cookie contract". */
const refreshCookie: CookieOptions = {
  httpOnly: true,
  secure: isProd,
  sameSite: isProd ? "none" : "lax",
  path: "/auth",
  maxAge: REFRESH_TOKEN_TTL_MS,
};

function sendSession(res: Response, status: number, session: Session) {
  res.cookie(REFRESH_COOKIE, session.refreshToken, refreshCookie);
  const body: AuthResponse = { accessToken: session.accessToken };
  res.status(status).json({ data: body });
}

export function authRoutes(opts: { attemptsPer15Min: number }): Router {
  const router = Router();

  // Counts failed attempts per IP. Your own successful logins never lock you out.
  const limiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: opts.attemptsPer15Min,
    skipSuccessfulRequests: true,
    standardHeaders: "draft-8",
    legacyHeaders: false,
    handler: (req, _res, next) => {
      const resetAt = req.rateLimit?.resetTime?.getTime() ?? Date.now() + 15 * 60 * 1000;
      const retryAfterSeconds = Math.max(1, Math.ceil((resetAt - Date.now()) / 1000));
      next(new AppError(429, "rate_limited", "Too many attempts", { retryAfterSeconds }));
    },
  });

  router.post("/register", limiter, validate("body", registerSchema), async (req, res) => {
    sendSession(res, 201, await authService.register(req.body));
  });

  router.post("/login", limiter, validate("body", loginSchema), async (req, res) => {
    sendSession(res, 200, await authService.login(req.body));
  });

  router.post("/refresh", async (req, res) => {
    sendSession(res, 200, await authService.refresh(req.cookies?.[REFRESH_COOKIE]));
  });

  router.post("/logout", async (req, res) => {
    await authService.logout(req.cookies?.[REFRESH_COOKIE]);
    res.clearCookie(REFRESH_COOKIE, refreshCookie); // same path and flags, or the browser keeps it
    res.status(204).end();
  });

  return router;
}
```

- **`skipSuccessfulRequests`** counts only failures; your own logins never lock you out.
- **`handler` calls `next(new AppError(…))`**, so a 429 has the same shape as every error.
  `retryAfterSeconds` lets the screen say "in N minutes" (a `Retry-After` header would need
  extra CORS config to be readable).
- **The limit is a `createApp` option**, so tests use a high one and the 429 test a low one.
  The count is in memory, per machine — fine until Phase 23.

**File:** `apps/api/src/http/routes/me.ts` — `meRoutes.get("/", …)` sends
`authService.me(userIdOf(req))`. Write `export const meRoutes: Router = Router()`: without
`: Router` it fails to compile, the same `declaration: true` rule as `createApp` in 3.2
(every route file from Features 01–03 needs it too).

**File:** `apps/api/src/app.ts` — the changes from Phase 3

```ts
export type AppOptions = { authAttemptsPer15Min?: number };

export function createApp({ authAttemptsPer15Min = 10 }: AppOptions = {}): Express {
  const app = express();
  // Behind Fly's proxy every request comes from the proxy's IP. Trust one hop so the
  // rate limiter sees the real client. Never in dev: anyone could fake X-Forwarded-For.
  if (config.NODE_ENV === "production") app.set("trust proxy", 1);
  // helmet, cors, httpLogger, express.json(), /health: unchanged
  app.use(cookieParser()); // fills req.cookies
  app.use("/auth", authRoutes({ attemptsPer15Min: authAttemptsPer15Min }));
  app.use("/me", requireAuth, meRoutes);
  // every router from Features 01–03: `devUser` becomes `requireAuth`, for example
  app.use("/accounts", requireAuth, accountRoutes);
  // the 404 handler, then errorHandler: unchanged, still last
  return app;
}
```

Then delete `devUser.ts`, and `DEV_USER_ID` from `config.ts` and `.env.example`.
`grep -rn "devUser\|DEV_USER_ID" apps` must print nothing.

**Check it works:** `curl -i -X POST localhost:4000/auth/register -H 'content-type: application/json' -d '{"email":"me@example.com","password":"correct horse battery staple"}'`
returns 201 and `Set-Cookie: rt=…; Path=/auth; HttpOnly; SameSite=Lax`.
`curl -i localhost:4000/me` returns 401 JSON.

**Read:** https://github.com/express-rate-limit/express-rate-limit

---

### F04.4.10 The tests

**Learn this:** test the *contract* — status, body, what changed in the database — not the
implementation. For the public auth routes, "no login → 401" means "no cookie" or "wrong
password", and "another user's row" does not apply: they take no row id.

**Think first:** which single test fails if the reuse branch throws inside the transaction?
(Checked: moving the throw inside makes exactly the reuse test fail.)

**File:** `apps/api/tests/helpers.ts` — add these to the helpers file from Feature 01 (create
it if Feature 01 kept helpers elsewhere). Every test calls `registerUser()`; BR-7 tests call it
twice for Alice and Bob

```ts
/** A high limit, so tests never trip the rate limiter by accident. */
export const app = createApp({ authAttemptsPer15Min: 1_000 });

export const PASSWORD = "correct horse battery staple";

/** Unique per call: tests share one database and never need to clean it. */
export const newEmail = () => `u-${randomUUID()}@example.com`;

/** The `rt=...` part of the Set-Cookie header, ready to send back as a Cookie header. */
export function refreshCookie(res: Response): string {
  const all = ([] as string[]).concat(res.headers["set-cookie"] ?? []);
  const rt = all.find((c) => c.startsWith("rt="));
  if (!rt) throw new Error("no rt cookie in response");
  return rt.split(";")[0]!;
}

/** Registers a fresh user. Later features call this twice to get Alice and Bob. */
export async function registerUser(email = newEmail()) {
  const res = await request(app).post("/auth/register").send({ email, password: PASSWORD }).expect(201);
  const accessToken: string = res.body.data.accessToken;
  const me = await request(app).get("/me").set("Authorization", `Bearer ${accessToken}`).expect(200);
  return { email, accessToken, cookie: refreshCookie(res), userId: me.body.data.id as string };
}
```

**File:** `apps/api/tests/auth.test.ts` — imports `request` from supertest, `db`,
`accountRepo`, `createApp` and the helpers. The ones that matter most. The first is
**Feature 13's**: in this first pass, write it as `it.todo(...)`, because the second refresh
returns 401 but the newer cookie still works:

```ts
describe("FR-7.2 POST /auth/refresh", () => {
it("reuse detection: an old cookie used twice ends the whole session", async () => { // Feature 13
  const { cookie: first } = await registerUser();
  const rotated = await request(app).post("/auth/refresh").set("Cookie", first).expect(200);
  const second = refreshCookie(rotated);

  // An attacker replays the first cookie...
  await request(app).post("/auth/refresh").set("Cookie", first).expect(401);
  // ...so the real user's newer cookie dies too. Both must log in again.
  await request(app).post("/auth/refresh").set("Cookie", second).expect(401);
});
});

describe("BR-7 one user never touches another's rows", () => {
  it("another user's account is not found, exactly like a missing one", async () => {
    const alice = await registerUser();
    const bob = await registerUser();
    const aliceCash = await db
      .selectFrom("account")
      .select("id")
      .where("user_id", "=", alice.userId)
      .where("name", "=", "Cash in pocket")
      .executeTakeFirstOrThrow();

    expect(await accountRepo.byId(alice.userId, aliceCash.id)).toBeDefined();
    expect(await accountRepo.byId(bob.userId, aliceCash.id)).toBeUndefined();
  });

  it("Alice logging out does not end Bob's session", async () => {
    const alice = await registerUser();
    const bob = await registerUser();
    await request(app).post("/auth/logout").set("Cookie", alice.cookie).expect(204);
    await request(app).post("/auth/refresh").set("Cookie", bob.cookie).expect(200);
  });
});
```

The rest follow the same pattern — 16 tests in all, 15 running in this first pass. Register: 201 with an `HttpOnly`,
`Path=/auth`, `SameSite=Lax` cookie; FR-1.1 exactly 15 accounts; 400 naming both fields;
409 for an existing email in any case. Login: 200 with a cookie (email given padded and
upper-case); 400 without a password; one identical 401 body for a wrong password and an
unknown email; 429 after two failures on `createApp({ authAttemptsPer15Min: 2 })`.
Refresh: 200 with a *different* cookie; 401 with none. Logout: 204, the cookie cleared
(`rt=`), and the old cookie refused. `/me`: 200 with your email; 401 without a token.

**About the BR-7 test.** No auth route takes a row id, so here BR-7 is tested where it
lives: the repository returns `undefined` for another user's row, exactly as for a missing one.

**Update the tests from Features 01–03.** They ran as the dev user and sent no token, so after
F04.4.9 every one of them gets 401. In each file, call `registerUser()` in `beforeAll` and send
`Authorization: Bearer <accessToken>` on every request. Then give each route the two tests it
could not have before: **no token → 401**, and for every route that takes an id, **Bob's token
on Alice's row → 404** (for example `GET /accounts/:id`).

**Check it works:** `pnpm --filter @ledger/api test` — the 15 auth tests and every Feature
01–03 test pass (checked for the auth file: about 10 s with container start, under 2 s against a
running database).

---

### F04.4.11 Audit every query for user scoping

**Why:** BR-7. Reading another user's data is the most common serious bug in a solo project.

**Think first:** `refreshTokenRepo.findByHash` and `userRepo.byEmail` take no `userId`.
Why is that allowed, and what keeps a route from calling them?

```bash
grep -rn "selectFrom\|updateTable\|deleteFrom\|insertInto" apps/api/src | grep -v "repositories/\|src/db/"
grep -rn "selectFrom\|updateTable\|deleteFrom" apps/api/src/repositories/
```

The first prints nothing: SQL lives only in repositories (and in the `src/db/` scripts — seed, migrate, the 4.8 demo — which run outside any request). In the second, every query
filters on `user_id`, **except** the two lookups that establish who the user is (`byEmail`,
`findByHash`). Each has a "BR-7 exception" comment, and only `authService` calls them.

**Check it works:** remove `.where("user_id", "=", userId)` from `accountRepo.byId`, watch
the BR-7 test fail, put it back.

---

## F04.5 Frontend

You know most of this. The new parts are where the token lives and how refresh works.

### F04.5.1 Route every string through translations

**Why:** seam S6. Adding Bangla after twelve screens means editing twelve screens.

> **Built in Feature 01:** i18next, `en.json`, `bn.json` and `i18n/index.ts` exist. New here:
> the auth keys, and the toggle if Feature 01 did not add one. Install only what is missing
> (`pnpm --filter @ledger/web list` shows what is there).

```bash
pnpm --filter @ledger/web add i18next react-i18next react-hook-form @hookform/resolvers
```

**File:** `apps/web/src/i18n/en.json` and `bn.json` — **add** the Copy table from F04.1 as
nested JSON (`"auth": { "login": { "title": "Log in" } }`). Keep the keys already there. Both
files have every key (NFR-9).

**File:** `apps/web/src/i18n/index.ts` — Feature 01's file. It should match the init code in
SEAMS.md S6, with the saved language as `lng` and English when nothing is saved (FR-10.6), then:

```ts
document.documentElement.lang = i18n.language;
i18n.on("languageChanged", (lng) => {
  localStorage.setItem("lang", lng);
  document.documentElement.lang = lng; // screen readers and fonts use this
});

export default i18n;
```

**File:** `apps/web/src/ui/LanguageToggle.tsx` — a button that calls
`i18n.changeLanguage(i18n.language === "bn" ? "en" : "bn")`, labelled `t("lang.toggle")`.
It sits on the auth screens (guests need Bangla too) and in the menu.

**Check it works:** press the toggle on /login — every word changes, no reload.

**Read:** https://react.i18next.com/latest/using-with-hooks

---

### F04.5.2 The session: token in memory, one refresh at a time

**Learn this:**

- **Memory, not `localStorage`.** Any script on your page — a compromised npm package, an
  injected ad — can read `localStorage`. A variable inside a module cannot be reached from
  outside it. Losing it on reload is fine: the httpOnly cookie gets a new one.
- **One refresh at a time.** Three queries get 401 together; they must share *one*
  refresh. Otherwise the second sends a cookie the first just used, the server sees reuse
  (F04.4.8) and logs you out. The shared promise covers one tab; the **Web Locks API**
  (`navigator.locks`) covers several: the second tab waits, then sends the *new* cookie,
  because tabs share one cookie jar.
- **Restore outside React.** `restoreSession()` runs once in `main.tsx`, not in a
  `useEffect` — in development StrictMode runs effects twice: two refreshes, one cookie.

**File:** `apps/web/src/auth/session.ts` — the top holds a tiny store: `let accessToken`,
`let session: { status: "checking" | "signedIn" | "signedOut" | "unreachable"; expired }`,
`signIn(token)`, `signOut({ expired })`, `getAccessToken()`, and a `useSession()` hook
built on `useSyncExternalStore` (it lets React read a value that lives outside React — no
provider needed). Then the part that matters:

```ts
let refreshing: Promise<string | null> | null = null;

/**
 * FR-7.2. Trade the httpOnly cookie for a new access token. Returns null when the
 * session is over (401). Throws when the server cannot be reached.
 *
 * Only one refresh at a time: in this tab (the shared promise) and across tabs (the
 * Web Lock). Two refreshes with the same cookie look like theft to the server, which
 * then ends the session (F04.4 reuse detection).
 */
export function refreshAccessToken(): Promise<string | null> {
  refreshing ??= navigator.locks
    .request("ledger-auth-refresh", postRefresh)
    .finally(() => {
      refreshing = null;
    });
  return refreshing;
}

async function postRefresh(): Promise<string | null> {
  const res = await fetch(`${env.VITE_API_URL}/auth/refresh`, {
    method: "POST",
    credentials: "include", // without this the cookie is silently not sent
  });
  if (res.status === 401) return null;
  if (!res.ok) throw new Error(`refresh failed with ${res.status}`);
  const body = (await res.json()) as Ok<AuthResponse>;
  return body.data.accessToken;
}

/** On page load the memory is empty but the cookie survived. Called once, from main.tsx. */
export async function restoreSession() {
  setSession({ status: "checking", expired: false });
  try {
    const token = await refreshAccessToken();
    if (token) signIn(token);
    else signOut();
  } catch {
    setSession({ status: "unreachable", expired: false });
  }
}
```

**First pass:** leave out the Web Lock (Feature 13 adds it). The shared promise alone:

```ts
refreshing ??= postRefresh().finally(() => {
  refreshing = null;
});
```

**Check it works:** log in, reload. The Network tab shows **one** `POST /auth/refresh`,
then `GET /me` with an `Authorization` header.

**Read:** https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API

---

### F04.5.3 The API client

**File:** `apps/web/src/api/client.ts` — Feature 01 built this file. New here: the
`Authorization` header and the refresh-and-retry in `api()`. Check the rest matches. `ApiError` copies `status`, `code`, `message` and
`details` from the error body, with two getters: `fieldIssues` (the array, or `[]`) and
`retryAfterSeconds`. `errorMessage(err, t)` turns any error into a sentence:
`errors.network` when `fetch` itself threw, `errors.rate_limited` with minutes, else
`` t(`errors.${err.code}`) ``. The request itself:

```ts
function send(path: string, init: RequestInit): Promise<Response> {
  const headers = new Headers(init.headers);
  if (init.body !== undefined) headers.set("Content-Type", "application/json");
  const token = getAccessToken();
  if (token) headers.set("Authorization", `Bearer ${token}`);
  return fetch(env.VITE_API_URL + path, { ...init, headers, credentials: "include" });
}

export async function api<T>(path: string, init: RequestInit = {}): Promise<T> {
  let res = await send(path, init);

  // FR-7.2: the access token expired. Refresh once, retry once. Never for /auth/*:
  // a 401 from /auth/login means a wrong password, and refreshing there starts a loop.
  if (res.status === 401 && !path.startsWith("/auth/")) {
    const token = await refreshAccessToken();
    if (token) {
      signIn(token);
      res = await send(path, init);
    } else {
      signOut({ expired: true });
    }
  }

  if (res.status === 204) return undefined as T;
  const body: unknown = await res.json();
  if (!res.ok) throw new ApiError(res.status, (body as Err).error);
  return (body as Ok<T>).data;
}
```

Two rules:

- **Never refresh for `/auth/*`.** A 401 from `/auth/login` is a wrong password;
  refreshing and retrying there is how request loops start. **Retry exactly once.**
- **`Content-Type` only with a body.** Extra headers trigger a CORS preflight for nothing.
- **No constructor parameter properties** (`constructor(readonly status …)`): Vite's
  tsconfig sets `erasableSyntaxOnly`, which rejects them.

**Check it works:** `api("/me")` while logged out throws an `ApiError` with `code === "unauthenticated"`.

---

### F04.5.4 Hooks, guards and routes

**File:** `apps/web/src/api/keys.ts` — add `me: ["me"] as const` to the `qk` object from
Features 01–03 (INTERFACES §7).

**File:** `apps/web/src/auth/useAuth.ts` — `useLogin` and `useRegister` are `useMutation`s
that POST and call `signIn(accessToken)` on success; `useMe` queries `qk.me`. Logout is
the one with a trap:

```ts
/** FR-7.2. Forget locally even if the server call fails: the user asked to leave. */
export function useLogout() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: () => api<void>("/auth/logout", { method: "POST" }),
    onSettled: () => {
      signOut();
      queryClient.clear(); // the next person to log in must not see this user's cached data
    },
  });
}

export const useMe = () => useQuery({ queryKey: qk.me, queryFn: () => api<Me>("/me") });
```

**File:** `apps/web/src/auth/guards.tsx` — two layout routes reading `useSession()`:

```tsx
export function RequireAuth() {
  const { status } = useSession();
  const location = useLocation();
  if (status === "checking") return <Checking />;
  if (status === "unreachable") return <Unreachable />;
  if (status === "signedOut") return <Navigate to="/login" replace state={{ from: location }} />;
  return <Outlet />;
}

/** Wraps /login and /register. A logged-in user goes back where they came from. */
export function GuestOnly() {
  const { status } = useSession();
  const from = (useLocation().state as { from?: Location } | null)?.from;
  if (status === "checking") return <Checking />;
  if (status === "signedIn") return <Navigate to={from ?? "/"} replace />;
  return <Outlet />;
}
```

`Checking` shows `auth.checking`; `Unreachable` shows `auth.unreachable` and a Try again
button calling `restoreSession()`.

**Learn this:** three states, not two. Rendering nothing private while `checking` stops
the dashboard flashing before the redirect. After login, `GuestOnly` sends you to the page
`RequireAuth` saved — the screens never navigate themselves.

**File:** `apps/web/src/main.tsx` — `import "./i18n";` stays first (Feature 01), then:

```tsx
// FR-7.2: start the cookie-for-token trade before React renders. Outside any
// component, so StrictMode's double render cannot fire it twice.
void restoreSession();
```

Routes: `/login` and `/register` as children of `<GuestOnly />`; everything else — every
screen from Features 01–03 — as children of `<RequireAuth />` → `<Shell />` (a layout route
with an `<Outlet />`).

**Check it works:** logged out, open `/transactions` → `/login`. Log in → back on
`/transactions`, with no flash of either page.

---

### F04.5.5 The Log in and Register screens

**File:** `apps/web/src/ui/Field.tsx` — if the Feature 01–03 forms already have a field
component, add the password toggle to it instead. One component for label, input, hint and error,
wired as F04.1's Access rows say (`aria-describedby` to hint and error, `aria-invalid`).
For `type="password"` it adds a `type="button"` Show/Hide toggle with
`aria-label={t("auth.showPassword")}` and `aria-pressed`, switching the input between
`password` and `text`. The error is a key from the schema, shown with `t(error)`.

**File:** `apps/web/src/pages/LoginPage.tsx` — `zodResolver(loginSchema)` runs the *same*
schema as the server. The one rule: a 401 means "Email or password is wrong", whichever it was:

```tsx
  const formError =
    login.error instanceof ApiError && login.error.status === 401
      ? t("auth.login.wrongCredentials")
      : login.error && errorMessage(login.error, t);
```

The JSX: `<LanguageToggle />`, the title, the expired notice when `expired`, a
`<form noValidate onSubmit={form.handleSubmit((v) => login.mutate(v))}>` with two
`Field`s (`autoComplete="email"`, `"current-password"`), `formError` in a
`role="alert"` paragraph, and the submit button showing `auth.login.submitting` while
`login.isPending`.

**File:** `apps/web/src/pages/RegisterPage.tsx` — the same shape with `registerSchema`,
`useRegister`, `autoComplete="new-password"` and the hint. New: server errors onto fields.

```tsx
  const onSubmit = form.handleSubmit((values) =>
    register.mutate(values, {
      onError: (err) => {
        if (!(err instanceof ApiError)) return;
        if (err.code === "conflict") form.setError("email", { message: "auth.register.emailTaken" });
        for (const issue of err.fieldIssues) {
          if (issue.path === "email" || issue.path === "password") {
            form.setError(issue.path, { message: issue.message });
          }
        }
      },
    }),
  );
```

**File:** `apps/web/src/layout/Shell.tsx` and the Home page from Features 01–03 — the header
with the `<details>` menu (email from `useMe()`, `<LanguageToggle />`, Log out calling
`useLogout().mutate()`); if Phase 2 or Feature 01 already made a layout, add the menu to it.
**Add** one line `t("home.signedInAs", { email })` at the top of Home; keep what Home already shows.

**Check it works:** walk every state in F04.1, in English and Bangla. For 429, start the
API with `createApp({ authAttemptsPer15Min: 2 })` and fail three logins. For
"unreachable", stop the API and reload.

**Read:** https://react-hook-form.com/get-started · https://github.com/react-hook-form/resolvers

---

## F04.6 Connect

**Why:** each side can pass its own tests while the pair is broken, and cookie failures are
silent: no error, the cookie is simply not there.

### Do this, with DevTools open

1. **Network tab, Preserve log on.** Register. On `POST /auth/register` look for
   `Set-Cookie: rt=…; Path=/auth; HttpOnly; SameSite=Lax` (production: `Secure; SameSite=None`),
   `Access-Control-Allow-Origin: http://localhost:5173` (exact, never `*`) and
   `Access-Control-Allow-Credentials: true`. A yellow warning icon by `Set-Cookie` means the
   browser **refused** the cookie — hover it for the reason.
2. **Application → Cookies → the API's origin** (`http://localhost:4000`, not the page's):
   `rt` is there, HttpOnly ticked, Path `/auth`.
3. **Reload.** One `POST /auth/refresh`; its request has `Cookie: rt=…`; its response sets a
   **different** `rt`.
4. **`GET /me`** has `Authorization: Bearer …` and no cookie (Path `/auth` keeps it out).
5. **Console:** `document.cookie` does not contain `rt`. That is HttpOnly working.
6. **Log out.** 204, and `Set-Cookie: rt=; … Expires=Thu, 01 Jan 1970`. The cookie is gone.
7. **Two tabs.** Reload both quickly. First pass: one tab may land on /login — the known
   limit from the banner. After Feature 13's Web Lock, both stay logged in.

### When it breaks

| Symptom | Cause | Fix |
| ------- | ----- | --- |
| Console: "…must not be the wildcard '*' when the request's credentials mode is 'include'" | CORS `origin: "*"` | `cors({ origin: config.WEB_ORIGIN, credentials: true })` |
| The `OPTIONS` preflight fails with a CORS error | `WEB_ORIGIN` differs by one character: trailing `/`, `http` vs `https`, `127.0.0.1` vs `localhost` | Copy the origin from the address bar exactly, no path |
| Logged in, but reload logs you out; the refresh request has no `Cookie` | `credentials: "include"` missing, or the cookie `Path` does not cover `/auth/refresh` | All fetches go through `api()` or `postRefresh()`; `Path=/auth` |
| `Set-Cookie` with a yellow warning, nothing stored | `SameSite=None` without `Secure`, or `Secure` over plain http | The env switch in `auth.ts`: `Lax`, not `Secure`, in dev |
| Cookie stored but never sent | Page on `127.0.0.1`, API on `localhost` — different sites | `localhost` in both `.env.local` and `WEB_ORIGIN` |
| Endless `/auth/refresh` requests | Refreshing after a 401 *from* `/auth/*`, or retrying more than once | The `/auth/` check and the single retry in `api()` |
| Logged out right after load, or with two tabs open | Two refreshes sent one cookie; the second was refused (first pass) or the server saw reuse and revoked the family (Feature 13) | Shared promise; `restoreSession()` outside React. Two tabs: `navigator.locks`, in Feature 13 |
| Login returns 429 while testing | Your own failed attempts | Wait, or restart the API (the count is in memory) |
| Works in Chrome; Safari or iPhone logs you out on every reload | Production only: `pages.dev` and `fly.dev` are different sites, so `rt` is a **third-party cookie**, which Safari blocks whatever `SameSite` says | Serve both from one domain you own — `app.yourdomain.com` and `api.yourdomain.com` — then `SameSite=Lax` works everywhere (Chrome's current policy: unverified — check current docs) |

**Check it works:** all seven steps behave as described, locally and on the deployed site.

**Read:** https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie ·
https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/

---

## F04.7 End-to-end test

**Why:** everything can pass in isolation while a CORS header or cookie flag breaks the
real app. One real browser catches that whole class of bug.

**Learn this:** end-to-end tests are slow and go stale. Test the one path that matters.

> **Built in Feature 01:** Playwright is installed and `playwright.config.ts` exists. Skip the
> install, and check your config matches the one below. **New here:** the specs from Features
> 01–03 now meet the login page. Give them a shared step that registers a fresh user first
> (the same four lines as the top of the test below), or they all fail.

**File:** `playwright.config.ts` (repo root) — starts both servers if they are not running

```ts
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "e2e",
  use: { baseURL: "http://localhost:5173", trace: "retain-on-failure" },
  projects: [{ name: "chromium", use: { ...devices["Pixel 7"] } }],
  webServer: [
    {
      command: "pnpm --filter @ledger/api dev",
      url: "http://localhost:4000/health",
      reuseExistingServer: !process.env.CI,
    },
    {
      command: "pnpm --filter @ledger/web dev",
      url: "http://localhost:5173",
      reuseExistingServer: !process.env.CI,
    },
  ],
});
```

The API needs its database first: `docker compose up -d` and `pnpm --filter @ledger/api migrate`.
`Pixel 7` runs the test at phone size.

**File:** `e2e/auth.spec.ts`

```ts
test("FR-7.1 FR-7.2 register, stay logged in across a reload, log out", async ({ page }) => {
  const email = `e2e-${Date.now()}@example.com`;

  await page.goto("/register");
  await page.getByLabel("Email").fill(email);
  await page.getByLabel("Password", { exact: true }).fill("correct horse battery staple");
  await page.getByRole("button", { name: "Create account" }).click();

  await expect(page).toHaveURL("/");
  await expect(page.getByText(`Logged in as ${email}`)).toBeVisible();

  // FR-7.2: the access token was only in memory. The cookie must bring the session back.
  await page.reload();
  await expect(page.getByText(`Logged in as ${email}`)).toBeVisible();

  await page.getByText("Menu").click();
  await page.getByRole("button", { name: "Log out" }).click();
  await expect(page).toHaveURL("/login");

  // The cookie is revoked, so a protected page sends us back to log in.
  await page.goto("/");
  await expect(page).toHaveURL("/login");
});
```

`{ exact: true }` matters: without it, the "Show password" button matches "Password" too.

**Check it works:** `pnpm exec playwright test` passes — this spec and every Feature 01–03
spec (checked for this spec: about 4 s with servers running). Remove `credentials: "include"`
from `postRefresh` — the reload step fails.

**Read:** https://playwright.dev/docs/test-webserver

---

## F04.8 Done

- [ ] Every state in F04.1 reached and right, in English **and** Bangla: Register (idle,
      invalid, submitting, 409, 429, 500, offline, success), Log in (the same, plus 401 and
      expired), the frame (checking, unreachable, signed out, logging out)
- [ ] Tests named after FR-1.1, FR-7.1, FR-7.2, FR-7.3 and BR-7 (`grep -rn "FR-7.2" apps/api/tests`)
- [ ] Every route has its tests: works · 400 · 401. The auth routes test BR-7 at repository
      level; every Feature 01–03 route with an id now has its HTTP 404 test (F04.4.10)
- [ ] `devUser` and `DEV_USER_ID` are gone (`grep -rn "devUser\|DEV_USER_ID" apps` is empty)
- [ ] ~~The reuse-detection test passes~~ — moved to Feature 13
- [ ] The end-to-end test passes locally and in CI
- [ ] `pnpm lint && pnpm typecheck && pnpm test` pass
- [ ] `INTERFACES.md` updated in the same commit (F04.2's box)
- [ ] The F04.4.11 audit is clean
- [ ] You logged in while watching the logs: no password, token or cookie appears
- [ ] Deployed; you registered and logged in on your phone, and a reload keeps you logged
      in (if not: the last row of F04.6's table)
- [ ] One paragraph in your learning notes: what surprised you, and one thing you would
      explain differently to someone else
