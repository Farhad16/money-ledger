# Phase 18 — Install It Like an App

**Duration:** 5 evenings · **Week 19–20** · **13 steps**

Turn the web app into something that installs on your home screen, opens without a browser bar, and keeps working when the signal drops. Same codebase, no rewrite.

**Done when:** You log an expense on the bus with no internet, the app accepts it, and it appears on your laptop the moment you get signal back.

**Implements:** FR-9.1 – FR-9.4, NFR-7

> **Built as Feature 11** (`docs/features/README.md`), after Feature 10. This phase is its
> source material: write `docs/features/11-*.md` from it, then build from that.

**Tools introduced:** vite-plugin-pwa, Workbox, Dexie (IndexedDB), outbox sync

---

## 18.1 Decide what you are actually building

**Why:** "Make it an app" has four possible meanings and three of them cost money you do not need to spend.

**Learn this:** A PWA is your existing web app with two extra files — a manifest that says how to install it, and a service worker that makes it work offline. Capacitor wraps that same app in a native shell for the app stores. React Native would mean rewriting every screen. You need the first, maybe the second, never the third.

```
PWA                  free       installs on Android, iOS, desktop
                                works offline, no store review
                                -> DO THIS

+ Capacitor Android  ~BDT 3000  Play Store, native SMS reading,
                     one time   biometric lock
                                -> Phase 19, only if you want it

Capacitor iOS        $99/year   App Store
                                -> NOT worth it for one user

React Native         free       a full UI rewrite for nothing
                                you do not already get
                                -> NO
```

**Check it works:** You can say in one sentence why you are not writing a React Native app

---

## 18.2 Run the money domain in the browser

**Why:** Offline means the phone must check a transaction balances before the server ever sees it. The same rules have to run in both places.

**Learn this:** This is the payoff for putting `domain/` in `packages/shared` back in Phase 5, free of Express, Kysely and every Node API. Nothing moves — the web app imports it as-is, and there is still exactly one definition of BR-1.

```ts
// the web app can do this, with no network:
import { buildTransaction, balanceOf } from "@ledger/shared";
//   buildTransaction({ legs })   -> throws before anything is queued
//   balanceOf(accountId, localEntries)
```

**Check it works:** `grep -rn "from \"node:\|from \"kysely\|from \"express" packages/shared/src/domain` finds nothing, and the web app can import `buildTransaction` and use it

---

## 18.3 Let the client generate transaction ids

**Why:** Offline, you cannot wait for the server to hand you an id. The phone has to invent one and mean it.

**Learn this:** A UUID v7 is random enough to never collide and sorts by time, which is useful in a ledger. Combined with the unique index, the server can accept the same create ten times and still store one row — the same idempotency idea as Phase 16, reused.

**File:** `packages/shared/src/schemas.ts`

```ts
export const createTransactionSchema = z.object({
  id: z.uuid().optional(), // client supplies it when offline
  occurredAt: z.iso.datetime(),
  // ... the rest unchanged
});
```

**File:** `apps/api/src/services/transactionService.ts` (Feature 02's `create`)

```ts
// an id the server has already seen is not an error: return what exists
const existing = input.id ? await transactionRepo.byId(userId, input.id) : undefined;

if (existing) return existing; // idempotent create, safe to retry forever
```

Two copies of the same create can arrive at once, so both see "not there". The primary key
on `transaction.id` lets only one insert win: catch the loser's unique violation (`23505`)
and return `transactionRepo.byId(userId, input.id)`.

```bash
pnpm --filter @ledger/web add uuid   # v7 ids for 18.7: import { v7 as uuidv7 } from "uuid"
```

**Check it works:** Posting the same body with the same id twice returns the same transaction and creates one row

---

## 18.4 Add the web app manifest and icons

**Why:** This is the file that makes "Add to Home Screen" produce a real app icon instead of a browser bookmark.

**Learn this:** `display: standalone` is what removes the browser address bar. `theme_color` paints the phone's status bar. The 512px icon with `purpose: maskable` is what stops Android putting your icon in an ugly white circle.

```bash
pnpm --filter @ledger/web add -D vite-plugin-pwa
```

**File:** `apps/web/vite.config.ts`

```ts
VitePWA({
  registerType: "prompt",
  manifest: {
    name: "Money Ledger",
    short_name: "Ledger",
    description: "Every taka in and out",
    start_url: "/",
    display: "standalone",
    orientation: "portrait",
    background_color: "#f4f6f8",
    theme_color: "#16202b",
    icons: [
      { src: "/icon-192.png", sizes: "192x192", type: "image/png" },
      { src: "/icon-512.png", sizes: "512x512", type: "image/png" },
      { src: "/icon-maskable.png", sizes: "512x512", type: "image/png", purpose: "maskable" },
    ],
    shortcuts: [
      { name: "Quick add", url: "/add", icons: [{ src: "/icon-192.png", sizes: "192x192" }] },
    ],
  },
});
```

**Check it works:** Chrome DevTools → Application → Manifest shows no errors, and Chrome offers to install the app

**Read:** https://vite-pwa-org.netlify.app/guide/

---

## 18.5 Choose a caching strategy per kind of request

**Why:** One blanket strategy is always wrong. Your app shell should load instantly from cache; your balances must never be stale without you knowing.

**Learn this:** Three strategies cover everything. **Precache** the app shell — it only changes on deploy. **Network-first** for API reads — fresh when online, last known when not. **Never cache** writes; they go to the outbox instead.

**File:** `apps/web/vite.config.ts` (inside VitePWA)

The API lives at `VITE_API_URL` — another origin until Phase 22, so its paths do not start
with `/api/`. Workbox copies `urlPattern` into the service worker as text, so a function cannot
read a variable from this file. Build a RegExp from the URL instead: make the config a function,
`defineConfig(({ mode }) => { const { VITE_API_URL } = loadEnv(mode, process.cwd()); … })`.

```ts
const escape = (s: string) => s.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");

workbox: {
  globPatterns: ["**/*.{js,css,html,woff2,png,svg}"],   // the shell: precached
  navigateFallback: "/index.html",
  runtimeCaching: [
    {
      // reads: fresh if possible, cached if not. Only GET: Workbox's default method
      urlPattern: new RegExp(escape(VITE_API_URL) + "/"), // also matches "/api/" after Phase 22
      handler: "NetworkFirst",
      options: {
        cacheName: "api-reads",
        networkTimeoutSeconds: 3,
        expiration: { maxEntries: 200, maxAgeSeconds: 60 * 60 * 24 * 7 },
      },
    },
  ],
},

// writes are NOT listed here on purpose.
// A cached POST would be a lost transaction. They go to the outbox (18.7).
```

Offline, `restoreSession()` (F04.5.2) cannot reach `/auth/refresh`, so `RequireAuth` shows
"Can't reach the server" instead of the app. For FR-9.2, let the `unreachable` state render the
app from cached data, with the offline header from 18.9, and retry the refresh when back online.

**Check it works:** Load the app, go offline, reload — the app still opens and shows your last known balances

---

## 18.6 Add a local database with Dexie

**Why:** The service worker cache holds responses. You need actual queryable data so the app works properly offline, not just a frozen screenshot.

**Learn this:** IndexedDB is the browser's real database. Dexie is a small wrapper that makes it pleasant. Store what the app needs to function — accounts, recent transactions, categories — and the outbox.

```bash
pnpm --filter @ledger/web add dexie dexie-react-hooks
```

**File:** `apps/web/src/offline/db.ts`

```ts
import Dexie, { type Table } from "dexie";

export class LocalDb extends Dexie {
  accounts!: Table<Account, string>;
  transactions!: Table<LocalTransaction, string>;
  categories!: Table<Category, string>;
  outbox!: Table<OutboxItem, string>;
  meta!: Table<{ key: string; value: unknown }, string>;

  constructor() {
    super("ledger");
    this.version(1).stores({
      accounts: "id, type",
      transactions: "id, occurredAt, syncState",
      categories: "id",
      outbox: "id, createdAt, attempts",
      meta: "key",
    });
  }
}

export const local = new LocalDb();
```

**Check it works:** DevTools → Application → IndexedDB shows your tables filling up as you use the app

---

## 18.7 Build the outbox

**Why:** This is the heart of offline. A write goes into a local queue first, and the app carries on as if it succeeded.

**Learn this:** Optimistic writing — save locally, show it immediately, sync later. It only works safely because the id is client-generated and the server create is idempotent. Steps 18.3 and 16.3 are what make this possible.

**File:** `apps/web/src/offline/outbox.ts`

```ts
export async function postTransaction(input: CreateTransaction) {
  // 1. validate with the SAME domain code the server uses (18.2)
  buildTransaction(toLegs(input)); // throws here if it does not balance

  const id = input.id ?? uuidv7();
  const record = { ...input, id, syncState: "pending" as const };

  // 2. write locally and show it at once
  await local.transaction("rw", local.transactions, local.outbox, async () => {
    await local.transactions.put(record);
    await local.outbox.put({
      id,
      method: "POST",
      path: "/transactions",
      body: record,
      createdAt: Date.now(),
      attempts: 0,
    });
  });

  // 3. try to send now; failure is fine, the outbox keeps it
  void sync();
  return record;
}
```

**Check it works:** Turn off wifi, add a transaction — it appears instantly, marked pending, and the balance updates locally

---

## 18.8 Build the sync engine

**Why:** The outbox is useless without something that drains it — at the right times, without hammering a dead network.

**Learn this:** Three rules. Send **in order**, because a transaction may reference an account created a minute earlier. **Back off** on failure instead of retrying in a tight loop. Treat a **4xx as permanent** — retrying a rejected body forever just burns battery. Two 4xx are not about the body: **401** means the session ended (log in, and the queue sends), and **429** means wait. Dropping those would lose real entries.

**File:** `apps/web/src/offline/sync.ts`

```ts
let running = false;

export async function sync() {
  if (running || !navigator.onLine) return;
  running = true;

  try {
    const queue = await local.outbox.orderBy("createdAt").toArray();

    for (const item of queue) {
      try {
        await api(item.path, { method: item.method, body: JSON.stringify(item.body) });
        await local.outbox.delete(item.id);
        await local.transactions.update(item.id, { syncState: "synced" });
      } catch (e) {
        // 401 (logged out) and 429 (slow down) are not the body's fault: keep the entry
        if (e instanceof ApiError && e.status >= 400 && e.status < 500 && e.status !== 401 && e.status !== 429) {
          // the server will never accept this: stop retrying, tell the user
          await local.transactions.update(item.id, { syncState: "rejected", error: e.message });
          await local.outbox.delete(item.id);
          continue;
        }
        // network or server problem: leave it queued, try again later
        await local.outbox.update(item.id, { attempts: item.attempts + 1 });
        break; // preserve order: do not skip ahead
      }
    }
  } finally {
    running = false;
  }
}

window.addEventListener("online", () => void sync());
document.addEventListener("visibilitychange", () => !document.hidden && void sync());
setInterval(() => void sync(), 60_000);
```

**Check it works:** Queue three transactions offline, come back online — all three post, in order, exactly once

---

## 18.9 Show sync state honestly

**Why:** A money app that silently holds unsent data is worse than one that admits it. The user must always know what the server has.

**Learn this:** Three states, each visible — pending means saved here and not yet sent, synced means the server has it, rejected means it needs attention. Never show a pending item as if it were confirmed.

```
Header, when offline:
  ●  Offline — 3 entries waiting

On a transaction row:
  ↑  pending      grey, still queued
     synced       no marker, this is normal
  !  rejected     red, tap to see why and fix it

Rule: the balance figure includes pending entries,
but says "includes 3 unsent" underneath. Never hide it.
```

**Check it works:** Offline, the header says so and names the number of waiting entries

---

## 18.10 Handle app updates without breaking a session

**Why:** A service worker will happily serve an old version forever. And reloading while someone is mid-entry would lose their typing.

**Learn this:** `registerType: "prompt"` means you decide when to update. Ask the user, and never reload while the outbox has unsent items or a form is dirty.

**File:** `apps/web/src/offline/updates.ts`

```tsx
import { useRegisterSW } from "virtual:pwa-register/react"; // types: add "vite-plugin-pwa/react" to tsconfig "types"

// a hook, so it lives inside a component rendered once in the Shell
export function UpdateBar() {
  const { needRefresh: [needRefresh], updateServiceWorker } = useRegisterSW();

  // guard it:
  async function safeUpdate() {
    const waiting = await local.outbox.count();
    if (waiting > 0) {
      await sync(); // send everything first
      if ((await local.outbox.count()) > 0) return; // still stuck: do not reload
    }
    await updateServiceWorker(true);
  }

  // a small bar, never an automatic reload:  "A new version is ready"  [ Update ]
  return needRefresh ? <UpdateNotice onUpdate={safeUpdate} /> : null;
}
```

Name the file `updates.tsx`, since it now holds JSX.

**Check it works:** Deploy a change — the running app offers an update instead of silently staying old or reloading under you

---

## 18.11 Make it feel right on a phone

**Why:** An installed app with browser-shaped UI feels broken. These are small fixes with a large effect.

**Learn this:** Four things do most of the work — respect the notch, make targets big enough for a thumb, bring up the number keypad for amounts, and never let the page bounce like a web page.

**File:** `apps/web/src/styles/app.css`

```css
:root {
  /* clear the notch and the home indicator */
  padding-top: env(safe-area-inset-top);
  padding-bottom: env(safe-area-inset-bottom);
}

button,
[role="button"],
a {
  min-height: 44px; /* thumb-sized, per Apple's guidance */
  touch-action: manipulation; /* kills the 300ms double-tap delay */
}

body {
  overscroll-behavior-y: contain; /* no rubber-band bounce */
  -webkit-user-select: none; /* long-press should not select text */
}

input[type="text"],
input[type="number"] {
  font-size: 16px; /* anything smaller makes iOS zoom in on focus */
  -webkit-user-select: text;
}
```

**The amount input:**

```tsx
<input
  inputMode="decimal" // numeric keypad, with a decimal point
  enterKeyHint="done" // the return key says "done", not "go"
  autoComplete="off"
/>
```

**Check it works:** On a real phone — no zoom when you tap the amount field, no bounce, nothing hidden behind the notch

---

## 18.12 Help people install it

**Why:** Most people have never installed a PWA and will not discover it by themselves — especially on iOS, where the browser never offers.

**Learn this:** Android and desktop Chrome fire `beforeinstallprompt`, so you can show a real button. iOS Safari fires nothing: you must show written instructions. Detect standalone mode so you never nag someone who already installed it.

**File:** `apps/web/src/features/install/InstallPrompt.tsx`

```ts
const installed = window.matchMedia("(display-mode: standalone)").matches;

// Android and desktop: a real button
window.addEventListener("beforeinstallprompt", (e) => {
  e.preventDefault();
  setDeferred(e); // show your own "Install" button, call e.prompt() on click
});

// iOS: no event exists. Show this instead.
const isIos = /iphone|ipad|ipod/i.test(navigator.userAgent);
if (isIos && !installed) {
  // "Tap the Share button, then Add to Home Screen"
}
```

**Check it works:** On Android you get an Install button; on an iPhone you get clear instructions; neither shows once installed

---

## 18.13 Test offline properly

**Why:** DevTools offline mode lies. It does not reproduce a slow, flaky, half-there connection, which is the real condition you will use this in.

**Learn this:** The worst case is not "no network" — it is a network that accepts your request and never answers. That is why step 18.5 sets `networkTimeoutSeconds` and 18.8 backs off.

**The test script, run on a real phone:**

```
1. install the app, use it online, close it
2. aeroplane mode ON
3. open the app          -> must load from cache
4. add three expenses    -> all appear, marked pending
5. force-close the app, reopen  -> the three are still there
6. aeroplane mode OFF
7. wait                  -> all three post, exactly once
8. check the laptop      -> the same three, no duplicates

Then the nasty one:
9. DevTools -> Network -> Slow 3G, and add one while it hangs
   -> it should queue, not freeze the UI
```

```bash
pnpm --filter @ledger/web build && pnpm --filter @ledger/web preview
# then Chrome DevTools → Application → Manifest → "Installability": no errors
```

Lighthouse dropped its Progressive Web App category in version 12 (2024), so it no longer
reports "installable". DevTools' Manifest panel is the check now.

**Check it works:** The whole script passes on a real phone, and DevTools reports the app as installable

**Next:** Only after this passes is Phase 19 worth considering.
