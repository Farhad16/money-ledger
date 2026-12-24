# Phase 21 — Migrate the API to NestJS

**Duration:** 10 evenings · **Week 24–25** · **13 steps**

You built every piece of the backend by hand. Now you move it to NestJS and see which of those pieces the framework gives you for free. Only the `http/` layer is rewritten. Services, repositories, SQL and the money domain move across almost unchanged — that is the test of the layering (`adr/0001`).

**Done when:** The Nest app passes the **same** API test suite the Express app passed, it runs from the same Docker image recipe, and the Express code is deleted.

**Implements:** No new requirements. Every FR, BR and NFR that passed before must still pass. The API contract (`INTERFACES.md` §2, §3) does not change by one byte.

**Tools introduced:** NestJS 12 (modules, providers, controllers, guards, pipes, filters), `@nestjs/testing`, nestjs-pino, `@nestjs/throttler`, `@nestjs/schedule`

---

## 21.1 Know what you are replacing

**Why:** Every Nest feature is an answer to a problem you already solved by hand. Name the pair first and the framework stops looking like magic.

**Learn this:** Words you will see all phase:
- **Module** — a box that lists which classes belong together (accounts, auth, …).
- **Provider** — any class or value Nest creates and hands out (a service, a repository, the db).
- **Controller** — a class whose methods are routes.
- **Guard** — runs before a route and answers "may this request go on?".
- **Pipe** — checks or converts one input (the body, a query) before the route sees it.
- **Exception filter** — turns a thrown error into the HTTP response.

| You built (Express)                                   | NestJS piece                                                      |
| ----------------------------------------------------- | ----------------------------------------------------------------- |
| `createApp()` in `app.ts`, `server.ts`                | `AppModule` + `NestFactory.create()` in `main.ts`                 |
| `config.ts` (Zod, fail fast)                          | Same file, handed out as a provider (`CONFIG`)                    |
| `middleware/errorHandler.ts` + 404 handler            | One global exception filter, same `{ error }` envelope            |
| `middleware/validate.ts`                              | `ZodValidationPipe` using the shared schemas                      |
| `requireAuth`, `requireDevice`, `req.userId`          | `AuthGuard` + `@Public()` + `@UserId()`; a `DeviceGuard`          |
| `http/routes/*.ts` (`Router`)                         | Controllers, one per feature                                      |
| `services/`, `repositories/` (module-level objects)   | `@Injectable()` classes, listed as providers in feature modules   |
| `db/index.ts` (a `db` singleton)                      | A `KYSELY` provider built by a factory, closed on shutdown        |
| `logger.ts` (pino-http, request id, redaction)        | nestjs-pino `LoggerModule` with the same options                  |
| helmet, cors, cookies, body limit                     | `app.use(helmet())`, `app.enableCors()`, `app.useBodyParser()`    |
| SIGTERM handler                                       | `app.enableShutdownHooks()` + `onApplicationShutdown()`           |
| `express-rate-limit` (F04.4.9 and 13.3)               | `@nestjs/throttler` guard + `@Throttle()`                         |
| node-cron + `enqueue()` (seam S2)                     | `@nestjs/schedule` `@Cron()` calling the same `enqueue()`         |
| `context.ts`, timing middleware, Sentry (Phase 14)    | Keep as they are: `app.use(...)` and `instrument.ts` imported first |

**Check it works:** You can say, for each row, which file of yours it replaces and which problem that file solved.

**Read:** https://docs.nestjs.com/first-steps

---

## 21.2 Work in a branch and keep Express alive

**Why:** A big-bang rewrite has no "it still works" moment until the very end. Running both apps side by side means you can stop at any step with nothing broken.

**Learn this:** This is the **strangler** pattern: the new app grows next to the old one and takes over piece by piece. Your test suite is the judge. `INTERFACES.md` §3 is the contract, and the supertest files from every feature check it — status codes, the `{ data }` and `{ error }` shapes, the 404-never-403 rule. When the Nest app passes the same files, it is done.

```bash
git switch -c refactor/nestjs
```

Rules for the branch:

- The Nest app lives in `apps/api-nest` until step 21.12. `apps/api` (Express) keeps running.
- No feature work on `main` during the migration. Otherwise you port a moving target.
- Never edit a test to make Nest pass. If a test fails, the Nest app is wrong.

**Check it works:** `pnpm --filter @ledger/api test` is green on the branch before you add anything.

---

## 21.3 Scaffold the Nest app, and refuse the extras

**Why:** The Nest CLI writes a correct ESM + Vitest setup that is fiddly to write by hand.

**Learn this:** The scaffold adds things a finance app should not have by default:

- Without `--no-observe` it wires `@nestjs/observe`, a hosted telemetry service, into `AppModule` and `main.ts`. **Refuse it.** Your money data does not go to a third party unless you decide so (that is why Sentry strips bodies in step 14.3).
- Even with that flag it adds `@nestjs/mau` and a `"deploy": "nest deploy"` script — Nest's own hosting platform. You deploy with Docker, so delete both.
- Without `--skip-skills` it writes AI-agent skill files. You do not need them.

```bash
# from the repo root (checked with @nestjs/cli 12.0.15, @nestjs/core 12.6.3)
pnpm dlx @nestjs/cli@12 new api --directory apps/api-nest --package-manager pnpm \
  --skip-git --no-observe --skip-skills --no-interactive --skip-install

# the repo root already has ESLint, Prettier and git settings
cd apps/api-nest && rm .gitattributes .oxlintrc.json .prettierrc AGENTS.md README.md \
  src/app.service.ts src/app.controller.spec.ts && cd ../..
```

**File:** `apps/api-nest/package.json` (edit the generated file)

- `"name": "@ledger/api-nest"` for now; it becomes `@ledger/api` in step 21.12.
- Scripts: `dev` → `nest start --watch`, `build` → `nest build`, `start` → `node dist/main.js`, `typecheck` → `tsc --noEmit`, `test` → `vitest run`, `test:e2e` → `vitest run --config ./vitest.config.e2e.ts`, and keep the two from Express: `migrate` → `tsx src/db/migrate-cli.ts`, `seed` → `tsx src/db/seed.ts` (CI step 12.2 runs `migrate`). Delete the rest, including `deploy`.
- Add `"@ledger/shared": "workspace:^"` to `dependencies` and `tsx` to `devDependencies`. Delete `@nestjs/mau`, `oxlint`, `oxlint-tsgolint` and `prettier` from `devDependencies`. Then `pnpm install`.

**File:** `apps/api-nest/tsconfig.json` — keep the generated one. Do **not** extend `tsconfig.base.json`: its `verbatimModuleSyntax` and `moduleResolution: Bundler` are made for Vite, and they fight Nest's decorator metadata. Add `"noUncheckedIndexedAccess": true` if you want the base's strictness back.

**Check it works:** `pnpm --filter @ledger/api-nest build && node apps/api-nest/dist/main.js`, then `curl localhost:3000` prints "Hello World!".

**Read:** https://docs.nestjs.com/cli/overview

---

## 21.4 Config and the database become providers

**Why:** In Express, `accountRepo.ts` imports `db` from a file. In Nest, the class asks for it, and Nest passes it in.

**Learn this:** **Dependency injection (DI)** means a class does not build or import what it needs. It lists its needs in its constructor, and the framework creates each object once and hands it over. The payoff is swapping: a test can give the class a fake or a test database. The costs are real too:

- **Magic.** Wiring mistakes show up at startup as "Nest can't resolve dependencies of AccountService (?)", not as a type error.
- **Decorators.** DI reads constructor types at runtime (`emitDecoratorMetadata`). `import type { AccountRepo }` erases the class, and DI breaks with that same error.
- **Startup work.** Nest scans every module and builds the object graph before the first request.

Copy `config.ts`, `errors.ts`, `src/db/` and `migrations/` from `apps/api` unchanged. Then add:

```bash
pnpm --filter @ledger/api-nest add zod kysely pg && pnpm --filter @ledger/api-nest add -D @types/pg
# same env as Express, different port, so both can run at once
cp apps/api/.env apps/api-nest/.env   # then set PORT=4001 in the copy
```

At the bottom of `config.ts` add `export type Config = typeof config;` and `export const CONFIG = Symbol("CONFIG");` — a **token**, the name Nest uses to find a provider that is not a class. A small `config.module.ts` provides it: `@Global() @Module({ providers: [{ provide: CONFIG, useValue: config }], exports: [CONFIG] }) export class ConfigModule {}`. You keep the Zod config; `@nestjs/config` (12.1.1, supports Nest 12) would only add a second way to read the same env vars.

**File:** `apps/api-nest/src/db/database.module.ts` (replaces the `db` singleton in `db/index.ts`; from here on, code blocks leave out imports — your editor adds them)

```ts
export const KYSELY = Symbol("KYSELY");

@Global()
@Module({
  providers: [
    {
      provide: KYSELY,
      inject: [CONFIG],
      useFactory: (config: Config) =>
        new Kysely<DB>({ dialect: new PostgresDialect({ pool: new pg.Pool({ connectionString: config.DATABASE_URL, max: 10 }) }) }),
    },
  ],
  exports: [KYSELY],
})
export class DatabaseModule implements OnApplicationShutdown {
  constructor(@Inject(KYSELY) private readonly db: Kysely<DB>) {}
  async onApplicationShutdown() {
    await this.db.destroy(); // closes the pool on SIGTERM (step 3.8)
  }
}
```

`@Global()` lets every module inject `KYSELY` without importing `DatabaseModule`. Use it only for config and db; import everything else explicitly, so you can see who depends on what.

**Check it works:** The app starts. Set `DATABASE_URL` to nothing — it still exits with the Zod error from step 3.3.

**Read:** https://docs.nestjs.com/fundamentals/custom-providers

---

## 21.5 One filter for errors, one pipe for validation

**Why:** The frontend switches on `error.code`. Nest's default error body (`{ statusCode, message }`) would break every screen.

**Learn this:** Your services keep throwing `AppError`. **Never** throw Nest's `NotFoundException` from a service — that would make services depend on HTTP and break rule 1. The filter also catches errors Nest throws itself (unknown route, bad JSON, throttling) and maps them onto your codes.

**File:** `apps/api-nest/src/http/app-error.filter.ts`

```ts
// errors Nest throws itself, mapped onto INTERFACES.md §2 codes
const fromNest: Record<number, { code: string; message: string }> = {
  400: { code: "validation_failed", message: "Invalid request" }, // malformed JSON
  404: { code: "not_found", message: "Route not found" },
  429: { code: "rate_limited", message: "Too many attempts. Try again later." },
};

@Catch()
export class AppErrorFilter implements ExceptionFilter {
  catch(err: unknown, host: ArgumentsHost) {
    const req = host.switchToHttp().getRequest<Request>();
    const res = host.switchToHttp().getResponse<Response>();
    if (err instanceof AppError) {
      res.status(err.status).json({ error: { code: err.code, message: err.message, details: err.details } });
      return;
    }
    const known = err instanceof HttpException ? fromNest[err.getStatus()] : undefined;
    if (err instanceof HttpException && known) {
      res.status(err.getStatus()).json({ error: known });
      return;
    }
    req.log?.error({ err }, "unhandled error");
    res.status(500).json({
      error: { code: "internal", message: config.NODE_ENV === "production" ? "Something went wrong" : String(err) },
    });
  }
}
```

`nestjs-zod` 5.6.0 only supports `@nestjs/common` 10 and 11, not 12. You do not need it:

**File:** `apps/api-nest/src/http/zod-validation.pipe.ts`

```ts
export class ZodValidationPipe implements PipeTransform {
  constructor(private readonly schema: ZodType) {}

  transform(value: unknown) {
    const result = this.schema.safeParse(value);
    if (!result.success) throw new AppError(400, "validation_failed", "Invalid request", result.error.issues);
    return result.data;
  }
}
```

Use it per argument: `@Body(new ZodValidationPipe(createAccountSchema)) body: CreateAccount`, or `@Query(new ZodValidationPipe(listQuerySchema))`. Register the filter globally in step 21.7.

**Check it works:** Comes in 21.7, when a route exists: `{}` to `POST /accounts` returns 400 with `details`; `/nope` returns `{"error":{"code":"not_found","message":"Route not found"}}`.

**Read:** https://docs.nestjs.com/exception-filters · https://docs.nestjs.com/pipes

---

## 21.6 Auth becomes a guard and a decorator

**Why:** In Express you had to remember to put `requireAuth` on each router. A global guard makes "logged in" the default, and you opt **out** for public routes. Forgetting now fails closed, not open.

**Learn this:** A **decorator** is the `@Something()` line above a class or method. `@Public()` only attaches a label (metadata). The guard reads that label with `Reflector`. `@UserId()` is a parameter decorator: it pulls `req.userId` out so controllers never touch `req`.

**File:** `apps/api-nest/src/http/auth.guard.ts`

```ts
declare global { namespace Express { interface Request { userId: string } } } // was in F04.4.9

const IS_PUBLIC = "isPublic";
export const Public = () => SetMetadata(IS_PUBLIC, true); // /health, /ready, /auth/*

@Injectable()
export class AuthGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}
  async canActivate(ctx: ExecutionContext): Promise<boolean> {
    if (this.reflector.getAllAndOverride<boolean>(IS_PUBLIC, [ctx.getHandler(), ctx.getClass()])) {
      return true;
    }
    const req = ctx.switchToHttp().getRequest<Request>();
    const header = req.headers.authorization;
    if (!header?.startsWith("Bearer ")) throw new AppError(401, "unauthenticated", "Sign in to continue");
    try {
      req.userId = await verifyAccessToken(header.slice(7));
      return true;
    } catch {
      throw new AppError(401, "unauthenticated", "Session expired");
    }
  }
}

export const UserId = createParamDecorator(
  (_: unknown, ctx: ExecutionContext): string => ctx.switchToHttp().getRequest<Request>().userId,
);
```

The `DeviceGuard` for `POST /ingest` (step 16.2) is the same shape: hash the device token, look it up, set `req.userId`. Put it on the ingest controller with `@Public()` + `@UseGuards(DeviceGuard)`.

**Check it works:** Comes in 21.7: `GET /accounts` with no token returns 401 `unauthenticated`.

**Read:** https://docs.nestjs.com/guards

---

## 21.7 Move accounts first, end to end

**Why:** One full feature proves every piece fits — DI, guard, pipe, filter, real SQL — before you repeat it eight times.

**Learn this:** The service and repository bodies do not change. What changes is the wrapper: a module-level object that imports `db` becomes a class that receives it. Two Nest defaults differ from your Express code, and the tests will catch both:

- Every `POST` answers **201** unless you say otherwise. `POST /auth/login`, `/auth/refresh`, `/ingest`, `/accounts/:id/count` and the like need `@HttpCode(200)`; logout needs `@HttpCode(204)`.
- Return `{ data }` yourself, exactly as before. Keep converting `bigint` to the contract type in repositories; `JSON.stringify` still cannot serialize a `bigint`.

**File:** `apps/api-nest/src/repositories/accountRepo.ts` and `services/accountService.ts`

```ts
@Injectable()
export class AccountRepo {
  constructor(@Inject(KYSELY) private readonly db: Kysely<DB>) {}
  // balance, list, create: the Feature 01 queries, `db` → `this.db`. BR-7: userId first.
}

@Injectable()
export class AccountService {
  constructor(private readonly accounts: AccountRepo) {} // a class, so no @Inject needed
  // listWithBalances, create, update: bodies unchanged. Still throws AppError.
}
```

**File:** `apps/api-nest/src/http/accounts/accounts.controller.ts`

```ts
@Controller("accounts")
export class AccountsController {
  constructor(private readonly accounts: AccountService) {}
  @Get()
  async list(@UserId() userId: string) {
    return { data: await this.accounts.listWithBalances(userId) };
  }
  @Post()
  async create(@UserId() userId: string, @Body(new ZodValidationPipe(createAccountSchema)) body: CreateAccount) {
    return { data: await this.accounts.create(userId, body) };
  }
}
```

**File:** `apps/api-nest/src/http/accounts/accounts.module.ts` — `@Module({ controllers: [AccountsController], providers: [AccountService, AccountRepo], exports: [AccountService] })`. `exports` lets the transactions module use `AccountService` later.

In `app.module.ts`, import `ConfigModule`, `DatabaseModule` and `AccountsModule`, and register the global pieces as providers: `{ provide: APP_FILTER, useClass: AppErrorFilter }` and `{ provide: APP_GUARD, useClass: AuthGuard }`. Registering them here, not in `main.ts`, means tests get them too.

Then the rest, in this order — each one only depends on modules already moved:

1. `health` (`/health`, `/ready`, `@Public()` on the controller)
2. `auth` (register, login, refresh, logout, `/me`, password reset and email verification from Feature 04b; cookies via `@Res({ passthrough: true })`)
3. `accounts` ✔ (with the cash count from Feature 08) — then `categories` (with rules)
4. `transactions` (imports `AccountsModule` for ownership checks), then `loans` (Feature 07b)
5. `monthly plan` (Feature 06: lines, allocations, moves, month-start check, the feature flag)
6. `reports` (with net worth and the dashboard)
7. `yearly plan` (plan items, goals), then `schedules` (confirm and skip)
8. `ingest` (ingest, review, reprocess). The controller calls `IngestService` only; if any SQL is still in a route, move it into a repository first.
9. `receipts` (Feature 09b signed URLs), `export` and `DELETE /me`

**Check it works:** With `docker compose up -d`, `curl -H "authorization: Bearer <token>" localhost:3000/accounts` returns the same JSON as the Express app on port 4000. (The scaffold's `main.ts` still listens on 3000 until step 21.8.)

**Read:** https://docs.nestjs.com/modules

---

## 21.8 Wire the app: logging, headers, CORS, shutdown

**Why:** These are the lines that were at the top of `createApp()`. They must run in production **and** in tests, so they live in one function both can call — the same idea as `createApp()`.

**Learn this:** nestjs-pino 5.3.2 supports Nest 12 (`npm view nestjs-pino peerDependencies` shows `@nestjs/core ^11.0.8 || ^12.0.2`). It runs pino-http for you, so your `genReqId` and `redact` options move over as they are. `bufferLogs` holds Nest's startup lines until pino is ready.

```bash
pnpm --filter @ledger/api-nest add nestjs-pino pino pino-http helmet cookie-parser
pnpm --filter @ledger/api-nest add -D pino-pretty @types/cookie-parser
```

**File:** `apps/api-nest/src/app.module.ts` (add to `imports`)

```ts
LoggerModule.forRoot({
  pinoHttp: {
    level: config.NODE_ENV === "production" ? "info" : "debug",
    transport: config.NODE_ENV === "production" ? undefined : { target: "pino-pretty" },
    genReqId: (req) => (req.headers["x-request-id"] as string) ?? randomUUID(),
    redact: { paths: [/* the full list from step 13.7 */], censor: "[redacted]" },
  },
}),
```

**File:** `apps/api-nest/src/configure-app.ts`

```ts
export function configureApp(app: NestExpressApplication): NestExpressApplication {
  app.useLogger(app.get(Logger)); // Logger from nestjs-pino
  if (config.NODE_ENV === "production") app.set("trust proxy", 1); // F04.4.9: real client IP behind Fly's proxy
  app.useBodyParser("json", { limit: "100kb" }); // step 13.4
  app.use(helmet({ /* options from step 13.1 */ }));
  app.use(cookieParser());
  app.use(requestContext); // AsyncLocalStorage from step 14.1, unchanged
  app.enableCors({ origin: allowOrigin, credentials: true, methods: ["GET", "POST", "PATCH", "DELETE"] }); // 13.2
  app.enableShutdownHooks(); // SIGTERM → onApplicationShutdown → pool closed
  return app;
}
```

**File:** `apps/api-nest/src/main.ts` — import `./instrument.js` first (Sentry, step 14.3; `@sentry/nestjs` 11.26 also supports Nest 12 if you want it), then `const app = await NestFactory.create<NestExpressApplication>(AppModule, { bufferLogs: true })`, `configureApp(app)`, `await app.listen(config.PORT)`.

**Check it works:** `curl -I localhost:4001/health` shows `x-content-type-options: nosniff`. A request with a foreign `Origin` gets 403 `forbidden` in your envelope. A 200 KB body is refused. Ctrl+C closes the pool.

**Read:** https://github.com/iamolegga/nestjs-pino

---

## 21.9 Rate limits with the throttler guard

**Why:** Same two tiers as steps F04.4.9 and 13.3, but declared next to the route they protect.

**Learn this:** `@nestjs/throttler` 6.8.0 supports Nest 12. Global guards run in the order you list them. Put `AuthGuard` first, so the throttler can key on `req.userId` (checked: it does). Counters live in memory — fine for one instance; Phase 23 moves them to Redis.

```bash
pnpm --filter @ledger/api-nest add @nestjs/throttler
```

**File:** `apps/api-nest/src/http/user-throttler.guard.ts`

```ts
@Injectable()
export class UserThrottlerGuard extends ThrottlerGuard {
  protected override async getTracker(req: Request): Promise<string> {
    return req.userId ?? req.ip ?? "unknown"; // step 13.3: user when known, else IP
  }
}
```

In `app.module.ts`, import `ThrottlerModule.forRoot([{ ttl: 60_000, limit: 120 }])` and add `{ provide: APP_GUARD, useClass: UserThrottlerGuard }` **after** the `AuthGuard` entry. On the auth controller: `@Throttle({ default: { limit: config.AUTH_LIMIT, ttl: 15 * 60_000 } })` on login and register. `@SkipThrottle()` on `/health`.

**Two differences from F04.4.9 that the tests will hit:**

- The limit is no longer a `createApp` option. Add `AUTH_LIMIT: z.coerce.number().default(10)` to `config.ts` and set `AUTH_LIMIT=1000` in the test setup file. Otherwise the tests, which register many users from one IP, get 429. The one 429 test moves to its own file that sets `process.env.AUTH_LIMIT = "2"` inside `vi.hoisted()`, which runs before the imports.
- The throttler counts **every** request, not only failures (`skipSuccessfulRequests` has no twin here). Ten logins in 15 minutes, good or bad, now hit the limit. Fine for one user; write it down.

**Check it works:** Eleven wrong logins in a row: the eleventh returns 429 with `error.code = "rate_limited"`.

**Read:** https://docs.nestjs.com/security/rate-limiting

---

## 21.10 Jobs: `@Cron` in front, `enqueue()` behind

**Why:** Seam S2 said "never call a background task directly". It pays off now: only the trigger changes.

**Learn this:** `@nestjs/schedule` 12.0.4 supports Nest 12. `enqueue()` becomes a method on an injectable `JobQueue`, because its handlers need injected services. Call sites change from `enqueue(...)` to `this.jobs.enqueue(...)`; the handler table does not.

```bash
pnpm --filter @ledger/api-nest add @nestjs/schedule
```

**File:** `apps/api-nest/src/jobs/queue.ts`

```ts
@Injectable()
export class JobQueue {
  constructor(private readonly rollups: RollupService) {}
  /** Seam S2. Today: runs inline. Later (backlog B2): pg-boss. ONLY THIS FILE CHANGES. */
  async enqueue(job: JobName, payload: unknown): Promise<void> {
    /* same handler table as Feature 07 */
  }
  @Cron("30 0 * * *", { timeZone: "Asia/Dhaka" })
  nightlyRollup() {
    return this.enqueue("rollup", { all: true });
  }
}
```

Add `ScheduleModule.forRoot()` to `AppModule` imports, and remove `node-cron`.

**Check it works:** Change the cron to `"* * * * *"` for a minute — `daily_account_balance` gains rows. Change it back.

**Read:** https://docs.nestjs.com/techniques/task-scheduling

---

## 21.11 Run the same tests against Nest

**Why:** This is the finish line from 21.2. Same files, same assertions, new app.

**Learn this:** `Test.createTestingModule()` builds your modules without opening a port. `app.getHttpServer()` gives supertest the same kind of object `createApp()` used to. `overrideProvider()` swaps one provider — this is what DI buys you. Keep using real PostgreSQL for repositories and routes: the project rule "never mock the database" still holds. Use overrides for things like a clock or a mail sender.

```bash
cp -r apps/api/tests/* apps/api-nest/test/
pnpm --filter @ledger/api-nest add -D @testcontainers/postgresql
```

**File:** `apps/api-nest/test/helpers/app.ts`

```ts
export async function createTestApp() {
  const moduleRef = await Test.createTestingModule({ imports: [AppModule] }).compile();
  const app = configureApp(moduleRef.createNestApplication<NestExpressApplication>({ bufferLogs: true }));
  await app.init();
  return app;
}
```

In each test file, change only the setup: `const app = createApp()` becomes `app = await createTestApp()` in `beforeAll` (and `app.close()` in `afterAll`), and `request(app)` becomes `request(app.getHttpServer())`.

A unit test with an override (no database at all):

```ts
const moduleRef = await Test.createTestingModule({
  providers: [AccountService, { provide: AccountRepo, useValue: { list: async () => [] } }],
}).compile();
await expect(moduleRef.get(AccountService).byId("u1", "a1")).rejects.toMatchObject({ code: "not_found" });
```

Rename test files to the scaffold's pattern (`*.e2e-spec.ts` for route tests, `*.spec.ts` for unit tests), or change `include` in the two `vitest.config*.ts` files to match your names. Copy `globalSetup` and `setupFiles` from `apps/api/vitest.config.ts` (F04.4.4) into the e2e config too, pointing at `test/globalSetup.ts` and `test/setup.ts`: without them no database starts. Bring over the coverage thresholds from step 10.7.

**Check it works:** `pnpm --filter @ledger/api-nest test && pnpm --filter @ledger/api-nest test:e2e` — every test that passed on Express passes here, with no assertion edited.

**Read:** https://docs.nestjs.com/fundamentals/testing

---

## 21.12 Swap the folders, the image and CI

**Why:** Two backends in one repo is a temporary state. Finish the swap in one commit so `main` never has both.

```bash
cp apps/api/Dockerfile apps/api-nest/Dockerfile   # git rm deletes it; you change one line below
git rm -r apps/api
rm -rf apps/api      # untracked leftovers (.env, node_modules, dist). If the folder survives,
                     # git mv puts api-nest INSIDE it, at apps/api/api-nest
git mv apps/api-nest apps/api
# in apps/api/package.json: "name": "@ledger/api"; in apps/api/.env: PORT=4000 again
pnpm install
grep -rn "server\.ts\|server\.js\|api-nest" apps .github docker-compose*.yml
# after fixing the hits and the Dockerfile below:
docker build -f apps/api/Dockerfile -t ledger-api .
docker run --rm -p 4000:4000 --env-file apps/api/.env ledger-api
```

Fix each hit. `src/db/migrate-cli.ts` (step 4.4) still compiles to `dist/db/migrate-cli.js`, so the `migrate` service from step 11.5 does not change — make sure its `command` runs `dist/db/migrate-cli.js`: `dist/db/migrate.js` only defines a function and migrates nothing. In `vitest.config.ts`, the coverage exclude `src/server.ts` becomes `src/main.ts`.

**File:** `apps/api/Dockerfile` — the step 11.1 file you copied over. Only the last line changes:

```dockerfile
CMD ["node", "dist/main.js"]
```

**Check it works:** `curl localhost:4000/health` works against the container. CI is green on the branch. Open the pull request, deploy to staging (step 15.2) and click through the web app before merging.

---

## 21.13 What Nest gave you, and what you still own

**Why:** The point of building by hand first was to see this list clearly.

| Nest did it for you                                                | You still own it                                       |
| ------------------------------------------------------------------ | ------------------------------------------------------ |
| Creating objects and passing them in (DI)                          | Every SQL query and BR-7's `userId` filter             |
| Route wiring, 201/404 defaults, guard → pipe → handler order       | The error envelope and every error code                |
| Default-deny auth via a global guard                               | Token checks, refresh rotation, cookie rules           |
| Swapping a provider in tests                                       | Real-PostgreSQL tests and the contract they check      |
| Shutdown hooks, cron decorators, throttling decorators             | BR-1 to BR-8 and the money domain — untouched          |

What it cost: a second tsconfig, decorator metadata, errors that appear at startup instead of at compile time, and one more framework release to track (`nestjs-zod` was not ready for Nest 12).

**Exit questions** — answer each in a sentence or two before you merge:

1. A request hits `POST /transactions`. List, in order, every piece of your code that runs: middleware, guards, pipe, controller, service, repository, filter.
2. Why must services throw `AppError` and not `NotFoundException`?
3. What does `import type { AccountRepo }` in a constructor break, and why?
4. You added a route and forgot `@Public()`. What happens? What would have happened in Express if you forgot `requireAuth`?
5. Time `node dist/main.js` to the first `/health` answer for both versions (check out the old commit). Is the difference worth caring about for one user?
6. `adr/0001` says "revisit when the Express wiring passes ~200 lines". How many lines is `app.module.ts` plus `configure-app.ts`?

**Check it works:** The Express code is gone, `main` is green, production serves `/health` from `dist/main.js`, and you can answer every exit question without opening the docs.
