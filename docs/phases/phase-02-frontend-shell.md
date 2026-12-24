# Phase 2 — Frontend Skeleton

**Duration:** 3 evenings · **Week 2** · **7 steps**

A React app that builds, routes, and knows where the API lives. No features yet — this is the shell the features fill, starting with Feature 01.

**Done when:** `pnpm --filter @ledger/web dev` serves three routes, and the production build works locally.

**Tools introduced:** Vite, React 19, React Router, React Query, CSS Modules

---

## 2.1 Scaffold the Vite app

**Why:** Vite gives instant dev reloads and a small production build with almost no configuration.

```bash
cd apps
pnpm create vite@latest web
# answer the prompts as shown below, then:
cd ..

# every command in this plan uses @ledger/web, so rename the package
npm pkg set name=@ledger/web --prefix apps/web
# root `pnpm typecheck` only runs packages that have a typecheck script
npm pkg set scripts.typecheck="tsc -b" --prefix apps/web
pnpm install
```

**What create-vite asks, and what to pick:**

```text
◆  Select a framework:
│  ● React
│
◆  Select a variant:
│  ● TypeScript                  plain React; routing comes by hand in 2.3
│
◆  Which linter to use?
│  ○ Oxlint
│  ● ESLint                      press ↓ — one linter for the whole repo
│
◆  Add Vite DevTools?
│  ● No
│
◆  Install with pnpm and start now?
│  ○ Yes / ● No                  install from the root, after the rename
└

If you see "Target directory is not empty": cancel, and look inside apps/web
first. Never pick "Remove existing files" without looking.
```

**Learn this:** `pnpm install` is pnpm's own command, not a script in `package.json`. It reads
`pnpm-workspace.yaml`, installs every package, and writes one `pnpm-lock.yaml` at the root.

The `typecheck` script uses `tsc -b`, the same check the template's `build` script runs first.
Without it, `pnpm typecheck` and CI skip the frontend completely.

create-vite also wrote `apps/web/eslint.config.js`. ESLint uses the config file nearest to
each file, so web files use this one, not the root one. It needs the same `tsconfigRootDir`
line as the root config (step 1.7) — without it, root `pnpm lint` fails on every web file
with "multiple candidate TSConfigRootDirs".

**File:** `apps/web/eslint.config.js` — add one line inside `languageOptions`

```js
    languageOptions: {
      globals: globals.browser,
      parserOptions: { tsconfigRootDir: import.meta.dirname },
    },
```

**Check it works:** `grep '"name"' apps/web/package.json` shows `@ledger/web`,
`pnpm --filter @ledger/web dev` opens the Vite starter page, and `pnpm lint` and
`pnpm typecheck` from the root both pass — the typecheck output now includes `apps/web`

**Read:** https://vite.dev/guide/

---

## 2.2 Point the app at the base tsconfig and add the @ alias

**Why:** One source of truth for compiler settings, and `@/components/Foo` instead of `../../../components/Foo`.

**Learn this:** An alias must be declared twice: TypeScript needs it to typecheck, Vite needs
it to resolve the import at build time.

- No `baseUrl`. It is deprecated in TypeScript 6 and removed in 7, and `paths` already
  resolves relative to the tsconfig file.
- `types: ["vite/client"]` tells TypeScript that `import "./App.css"`, image imports and
  `import.meta.env` are valid.
- `allowImportingTsExtensions` keeps Vite's `import App from "./App.tsx"` legal.
- `tsBuildInfoFile` keeps the cache file `tsc -b` writes inside `node_modules`. Without it,
  a `tsconfig.tsbuildinfo` appears next to this file and ends up in your commits.

**File:** `apps/web/tsconfig.json` (replace the whole file)

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.tsbuildinfo",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "jsx": "react-jsx",
    "noEmit": true,
    "types": ["vite/client"],
    "allowImportingTsExtensions": true,
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["src"]
}
```

**File:** `apps/web/vite.config.ts` (replace the whole file)

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { fileURLToPath, URL } from "node:url";

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: { "@": fileURLToPath(new URL("./src", import.meta.url)) },
  },
});
```

```bash
pnpm --filter @ledger/web build
```

**Check it works:** The build prints `✓ built` with no TypeScript errors, and an import using
`@/` has no red underline in the editor

---

## 2.3 Add routing with three empty pages

**Why:** Set the shape of the app early: a public login page and two private pages.

```bash
pnpm --filter @ledger/web add react-router-dom
```

**File:** `apps/web/src/main.tsx`

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import "./index.css";

const router = createBrowserRouter([
  { path: "/login", element: <div>Login</div> },
  { path: "/", element: <div>Dashboard</div> },
  { path: "/transactions", element: <div>Transactions</div> },
]);

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>,
);
```

**Check it works:** Visiting `/login` and `/transactions` shows different text

**Read:** https://reactrouter.com/start/framework/routing

---

## 2.4 Set up typed environment variables

**Why:** If `VITE_API_URL` is missing you want a clear crash at startup, not `fetch(undefined)` at runtime.

**Learn this:** Anything in a frontend bundle is public. Vite only exposes variables starting with `VITE_` — that prefix is a safety rail, not a convention.

```bash
pnpm --filter @ledger/web add zod
```

**File:** `apps/web/.env.local`

```
VITE_API_URL=http://localhost:4000
```

**File:** `apps/web/src/env.ts`

```ts
import { z } from "zod";

const schema = z.object({
  VITE_API_URL: z.url(),
});

export const env = schema.parse(import.meta.env);
```

A file only runs when something imports it. Import it at the top of `main.tsx` so the check
happens before anything renders.

**File:** `apps/web/src/main.tsx` — add under `import "./index.css";`

```tsx
import "./env";
```

**Check it works:** Delete the variable from `.env.local` and restart `dev` — the page stays
blank and the browser console shows `Uncaught ZodError` naming `VITE_API_URL`. Put it back after.

**Read:** https://vite.dev/guide/env-and-mode

---

## 2.5 Add React Query

**Why:** It handles caching, loading states, refetching and retries. It removes almost every `useEffect` you would otherwise write for data.

**Learn this:** React Query holds server data. React state holds UI data. Keeping those separate is the single biggest simplification in a data-heavy frontend.

```bash
pnpm --filter @ledger/web add @tanstack/react-query
```

**File:** `apps/web/src/main.tsx` (wrap the router)

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const qc = new QueryClient({
  defaultOptions: {
    queries: { staleTime: 30_000, retry: 1, refetchOnWindowFocus: false },
  },
});

// <QueryClientProvider client={qc}><RouterProvider router={router} /></QueryClientProvider>
```

**Check it works:** The app still renders — nothing visible changes yet

**Read:** https://tanstack.com/query/latest/docs/framework/react/overview

---

## 2.6 Build the layout shell and design tokens

**Why:** Decide the visual basics once: colours, spacing, font. Then you never re-decide while building features.

**Learn this:** CSS Modules scope class names to one file, so `.card` here can never collide with `.card` elsewhere.
Name a token after what it is for, not what it looks like: `--expense`, not `--red`.

The starter `index.css` defines its own `--text`, `--bg` and `--border`, plus a dark mode that
overrides them. Delete it so your tokens are the only ones. A layout route (no `path`, only
`children`) wraps the two private pages in the header; `<Outlet />` is where the child page
renders. `/login` stays outside it.

```bash
rm apps/web/src/index.css
```

**File:** `apps/web/src/styles/tokens.css`

```css
:root {
  --bg: #f4f6f8;
  --surface: #ffffff;
  --text: #16202b;
  --text-muted: #5c6b7a;
  --border: #d8e0e6;
  --income: #14735a;
  --expense: #b1241c;
  --radius: 8px;
}

body {
  margin: 0;
  font-family: system-ui, sans-serif;
  background: var(--bg);
  color: var(--text);
}
```

**File:** `apps/web/src/components/Layout.module.css`

```css
.header {
  padding: 12px 24px;
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  font-weight: 600;
}

.content {
  max-width: 960px;
  margin: 0 auto;
  padding: 24px;
}
```

**File:** `apps/web/src/components/Layout.tsx`

```tsx
import { Outlet } from "react-router-dom";
import styles from "./Layout.module.css";

export function Layout() {
  return (
    <>
      <header className={styles.header}>Money Ledger</header>
      <main className={styles.content}>
        <Outlet />
      </main>
    </>
  );
}
```

**File:** `apps/web/src/main.tsx` (replace the whole file — this is 2.3, 2.4 and 2.5 together)

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { Layout } from "@/components/Layout";
import "./styles/tokens.css";
import "./env";

const qc = new QueryClient({
  defaultOptions: {
    queries: { staleTime: 30_000, retry: 1, refetchOnWindowFocus: false },
  },
});

const router = createBrowserRouter([
  { path: "/login", element: <div>Login</div> },
  {
    element: <Layout />,
    children: [
      { path: "/", element: <div>Dashboard</div> },
      { path: "/transactions", element: <div>Transactions</div> },
    ],
  },
]);

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <QueryClientProvider client={qc}>
      <RouterProvider router={router} />
    </QueryClientProvider>
  </StrictMode>,
);
```

**Check it works:** `/` and `/transactions` show the white "Money Ledger" header over a grey
page; `/login` shows no header. The `@/components/Layout` import proves the alias from 2.2.

---

## 2.7 Verify the production build

**Why:** The dev server hides problems that only appear in a real build. Check now, not in Phase 12.

```bash
pnpm --filter @ledger/web build
pnpm --filter @ledger/web preview
```

**Check it works:** `dist/` is created and the preview server serves the app on all three routes
