# Phase 8 — Frontend and Backend Together

> **Being replaced by feature files.** After the foundation (Phases 0–5) the app is built
> one feature at a time — see [`docs/features/README.md`](../features/README.md), which
> lists which feature takes over which step here. Steps already moved: 8.0–8.2 → Feature 01; 8.3–8.6 → Feature 04.
> Steps not yet moved: build from this file until their feature is written.

**Duration:** 6–7 evenings · **Week 8–9** · **13 steps**

The milestone phase. At the end of this you stop building a tutorial and start using your own app for real money.

**Done when:** You log a real expense on your phone, see your real balances, and keep using it for two weeks before writing another line of code.

**Implements:** FR-2.10, FR-3.1, FR-3.2, FR-3.4, FR-7.1, FR-7.2, NFR-7, NFR-9 (seam S6)

**Tools introduced:** i18next, react-i18next, react-hook-form, @hookform/resolvers, typed fetch client

---

## 8.0 Route every string through translations, before the first screen

**Why:** Seam S6. Adding Bangla after twelve screens means editing all twelve. Adding the
`t()` call now costs an hour, and Bangla becomes a translation job in Phase 20 instead of
a refactor.

**Learn this:** A translation key (`"accounts.title"`) is an id for a sentence. Each
language file maps the same keys to its own text. The component asks for the key; the
library returns the text for the current language. Interface text is translated; the
user's own data (account and category names) never is — FR-10.5.

```bash
pnpm --filter @ledger/web add i18next react-i18next
```

**File:** `apps/web/src/i18n/en.json` — and `bn.json`, a copy for now

```json
{
  "common": { "save": "Save", "cancel": "Cancel", "loading": "Loading…" },
  "nav": { "home": "Home", "accounts": "Accounts", "transactions": "Transactions" },
  "errors": { "not_found": "Not found", "validation_failed": "Please check the form", "internal": "Something went wrong" }
}
```

**File:** `apps/web/src/i18n/index.ts` — the code in `SEAMS.md` S6, plus:

```ts
const saved = localStorage.getItem("lang");
i18n.changeLanguage(saved === "bn" ? "bn" : "en");
i18n.on("languageChanged", (lng) => {
  localStorage.setItem("lang", lng);
  document.documentElement.lang = lng; // screen readers and fonts use this
});
```

Import it once at the top of `main.tsx`: `import "./i18n";`. Add a small EN | বাং toggle
to the layout shell that calls `i18n.changeLanguage(...)`. Saving the choice to your
profile (FR-10.1) comes in Phase 20; `localStorage` is enough until then.

**Rules for every later step in this phase:**

- No visible English text in a `.tsx` file. Use `t("…")`.
- API errors show ``t(`errors.${code}`)``, never the server's `message`.
- Money and dates never go through `t()` — they go through step 8.11's formatter.

**Check it works:** Change one value in `bn.json`, press the toggle, and that text
changes without a reload. `grep -rn '>[A-Z][a-z]' apps/web/src --include=*.tsx` finds no
hard-coded words

**Read:** https://react.i18next.com/latest/using-with-hooks

---

## 8.1 Write the API client

**Why:** One place that knows the base URL, sends the token, includes cookies, and turns an error body into a real Error.

**Learn this:** `credentials: "include"` is what sends the refresh cookie across origins. Without it the cookie is silently dropped and nothing works — with no error message to tell you why.

**File:** `apps/web/src/api/client.ts`

```ts
import { env } from "@/env";
import type { Ok, Err } from "@ledger/shared";

let accessToken: string | null = null;
export const setAccessToken = (t: string | null) => {
  accessToken = t;
};

export class ApiError extends Error {
  constructor(
    readonly status: number,
    readonly code: string,
    message: string,
    readonly details?: unknown,
  ) {
    super(message);
  }
}

export async function api<T>(path: string, init: RequestInit = {}): Promise<T> {
  const res = await fetch(env.VITE_API_URL + path, {
    ...init,
    credentials: "include",
    headers: {
      "Content-Type": "application/json",
      ...(accessToken ? { Authorization: `Bearer ${accessToken}` } : {}),
      ...init.headers,
    },
  });

  if (res.status === 204) return undefined as T;

  const body = await res.json();
  if (!res.ok) {
    const e = (body as Err).error;
    throw new ApiError(res.status, e.code, e.message, e.details);
  }
  return (body as Ok<T>).data;
}
```

**Check it works:** `api("/health")` from the browser console returns the health payload

---

## 8.2 Fix the query keys

**Why:** React Query caches by key. If keys are invented ad hoc, cache invalidation becomes guesswork and the UI shows stale balances.

**File:** `apps/web/src/api/keys.ts`

```ts
export const qk = {
  me: ["me"] as const,
  accounts: ["accounts"] as const,
  balances: (asOf?: string) => ["balances", asOf ?? "now"] as const,
  transactions: (f: ListFilters) => ["transactions", f] as const,
  categories: ["categories"] as const,
  report: (kind: "daily" | "weekly" | "monthly", at: string) => ["report", kind, at] as const,
};

// After a write, invalidate exactly these:
// createTransaction  -> accounts, balances, transactions, report
// reverseTransaction -> accounts, balances, transactions, report
// patchTransaction   -> transactions, report        (balances cannot change)
// createAccount      -> accounts
```

**Check it works:** Posting a transaction updates the balance on screen without a manual refresh

---

## 8.3 Build login and register

**Why:** Everything else is behind auth, so this comes first.

**Learn this:** The access token lives in a JavaScript variable, not `localStorage`. A token in `localStorage` can be read by any injected script. Losing it on refresh is fine — step 8.6 silently gets a new one from the cookie.

**File:** `apps/web/src/pages/Login.tsx`

```tsx
const login = useMutation({
  mutationFn: (v: LoginInput) =>
    api<{ accessToken: string }>("/auth/login", { method: "POST", body: JSON.stringify(v) }),
  onSuccess: ({ accessToken }) => {
    setAccessToken(accessToken);
    navigate("/");
  },
});
```

**Check it works:** Wrong password shows the server's message, not a generic failure

---

## 8.4 Make cookies work across two origins

**Why:** Your frontend is on Cloudflare Pages and your API is on Fly.io. Different origins, and browsers are strict about cookies between them.

**Learn this:** Three things must all be true in production, or the cookie is dropped without warning: the server sets `SameSite=None` **and** `Secure`, the CORS config names the exact frontend origin with `credentials: true`, and the client sends `credentials: "include"`. In local development `SameSite=Lax` over http works fine.

**Check it works:** Open DevTools → Application → Cookies on the deployed site. The `rt` cookie is there, marked HttpOnly and Secure

**Read:** https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite

---

## 8.5 Add auth state and protected routes

**Why:** A logged-out visitor must never see a dashboard shell flash before being redirected.

**Learn this:** There are three states, not two: checking, signed in, signed out. Render a loading state while checking, or you get a redirect flicker on every page load.

**File:** `apps/web/src/auth/RequireAuth.tsx`

```tsx
export function RequireAuth({ children }: { children: ReactNode }) {
  const { status } = useSession();
  if (status === "checking") return <FullPageSpinner />;
  if (status === "signedOut") return <Navigate to="/login" replace />;
  return <>{children}</>;
}
```

**Check it works:** Visiting `/` while logged out lands on `/login` with no flash of the dashboard

---

## 8.6 Refresh the token automatically on a 401

**Why:** The access token expires every 15 minutes. The user must never notice.

**Learn this:** Retry **once** only. If the refresh also fails, sign out. Without that limit, an expired session causes an infinite request loop that hammers your API.

**File:** `apps/web/src/api/client.ts`

```ts
let refreshing: Promise<void> | null = null;

async function withRefresh<T>(call: () => Promise<T>): Promise<T> {
  try {
    return await call();
  } catch (e) {
    if (!(e instanceof ApiError) || e.status !== 401) throw e;

    refreshing ??= api<{ accessToken: string }>("/auth/refresh", { method: "POST" })
      .then(({ accessToken }) => setAccessToken(accessToken))
      .finally(() => {
        refreshing = null;
      });

    await refreshing; // concurrent 401s share one refresh
    return call(); // retry exactly once
  }
}
```

**Check it works:** Wait 15 minutes with the tab open, click something — it works, with one extra request in the Network tab

---

## 8.7 Build the accounts screen

**Why:** The first screen that shows your real money. This is where the whole project becomes concrete.

**Learn this:** Group by type so the page answers three questions at a glance: what I have, what I owe, what I have saved.

```
Net worth            ৳ 142,300
─────────────────────────────────
Spendable
  Cash in pocket      ৳ 3,450
  bKash               ৳ 8,120
  Bank                ৳ 61,730
Savings
  Emergency fund      ৳ 75,000
Owed
  Credit card        -৳ 6,000
```

**Check it works:** Net worth equals the sum of everything shown, including the negative card balance (FR-3.2, FR-3.4)

---

## 8.8 Build the add-transaction form

**Why:** The core action of the app. It must build correct legs without the user ever hearing the words "double entry".

**Learn this:** The user picks a simple thing — "spent ৳250 on Food from Cash". The form turns that into two legs. Double-entry is an implementation detail; never show it in the UI.

**File:** `apps/web/src/features/transactions/AddTransaction.tsx`

```tsx
// user picks: amount, category, which account paid
// the form builds:
const legs = [
  { accountId: categoryAccountId, amountMinor: amount }, // expense up
  { accountId: paidFromId, amountMinor: -amount }, // asset down
];

const form = useForm({ resolver: zodResolver(createTransactionSchema) });
```

**Check it works:** The same Zod schema that validates on the server highlights the bad field in the form before anything is sent

**Read:** https://react-hook-form.com/get-started

---

## 8.9 Build the transaction list

**Why:** Reviewing and correcting is half of tracking. If you cannot find a transaction, you cannot fix it.

**Learn this:** `useInfiniteQuery` follows the `nextCursor` from step 6.5. Each page appends; nothing is re-fetched.

**File:** `apps/web/src/features/transactions/useTransactions.ts`

```ts
export const useTransactions = (filters: ListFilters) =>
  useInfiniteQuery({
    queryKey: qk.transactions(filters),
    queryFn: ({ pageParam }) =>
      api<Page<Transaction>>(`/transactions?${toQuery({ ...filters, cursor: pageParam })}`),
    initialPageParam: undefined as string | undefined,
    getNextPageParam: (last) => last.nextCursor ?? undefined,
  });
```

**Check it works:** Scrolling loads the next page once, not repeatedly, and a reversed transaction is visibly marked

---

## 8.10 Build quick-add for cash

**Why:** FR-2.10. Cash spending has no SMS and no record. If logging takes more than a few seconds it will not happen, and the whole ledger becomes fiction.

**Learn this:** Design for the worst moment — standing in the street, one hand, three seconds. Big number pad, your six most-used categories as chips, cash pre-selected, save.

```
   ┌─────────────────────────┐
   │        ৳ 250            │
   ├─────────────────────────┤
   │ Food  Transport  Outing │
   │ Bills Shopping  Medical │
   ├─────────────────────────┤
   │  1   2   3              │
   │  4   5   6      SAVE    │
   │  7   8   9              │
   │      0   ⌫              │
   └─────────────────────────┘
```

**Check it works:** Time yourself from opening the app to a saved entry. Under 10 seconds, or simplify further

---

## 8.11 Write one money formatter and use it everywhere

**Why:** Money shown inconsistently looks broken and makes you distrust your own app.

**Learn this:** Minor units enter, a string leaves, and the sign is coloured. Never format money inline in a component — one function, imported everywhere.

The formatter takes the current language: `bn-BD` for Bangla (১,০০,০০০.০০৳, lakh grouping),
your chosen English locale otherwise. Get it from `useTranslation().i18n.language`. This
is the only place that maps a language to an `Intl` locale (S6 rule 2).

**File:** `apps/web/src/ui/Money.tsx`

```tsx
export function Money({ minor, colored = false }: { minor: number; colored?: boolean }) {
  const cls = !colored ? undefined : minor < 0 ? "neg" : "pos";
  return (
    <span className={cls} style={{ fontVariantNumeric: "tabular-nums" }}>
      {formatBDT(minor)}
    </span>
  );
}
```

**Check it works:** Every amount in the app lines up in columns and negatives are unmistakable

---

## 8.12 Handle loading, error and empty states

**Why:** These three are most of real frontend work, and skipping them is what makes an app feel like a prototype.

**Learn this:** Empty is not an error. A new user with no transactions should see "Add your first expense", not a blank box or a spinner that never stops.

**Check it works:** Turn off the API and use the app — every screen says something useful instead of hanging

---

## Milestone — stop and use it

Do not start Phase 9 yet.

Use the app for **two weeks** with your real money. You will find things no test could have told you: a category you are missing, a screen that is two taps too slow, a number you do not trust.

Write them down. That list is worth more than any feature you could plan now.
