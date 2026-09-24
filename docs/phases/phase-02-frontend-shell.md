# Phase 2 — Frontend Skeleton

**Duration:** 3 evenings · **Week 2** · **7 steps**

A React app that builds, routes, and knows where the API lives. No features yet — this is the shell you fill in Phase 8.

**Done when:** `pnpm --filter @ledger/web dev` serves three routes, and the production build works locally.

**Tools introduced:** Vite, React 19, React Router, React Query, CSS Modules

---

## 2.1 Scaffold the Vite app

**Why:** Vite gives instant dev reloads and a small production build with almost no configuration.

```bash
cd apps
pnpm create vite@latest web -- --template react-ts
cd ..
pnpm install
```

**Check it works:** `pnpm --filter web dev` opens the Vite starter page

**Read:** https://vite.dev/guide/

---

## 2.2 Point the app at the base tsconfig and add the @ alias

**Why:** One source of truth for compiler settings, and `@/components/Foo` instead of `../../../components/Foo`.

**Learn this:** An alias must be declared twice: TypeScript needs it to typecheck, Vite needs it to actually resolve the import at build time.

**File:** `apps/web/tsconfig.json`

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "jsx": "react-jsx",
    "noEmit": true,
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["src"]
}
```

**File:** `apps/web/vite.config.ts`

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

**Check it works:** Import something using `@/` — it resolves in the editor and in `pnpm --filter web build`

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
  VITE_API_URL: z.string().url(),
});

export const env = schema.parse(import.meta.env);
```

**Check it works:** Delete the variable from `.env.local` — the app fails immediately with a readable message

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

**File:** `apps/web/src/styles/tokens.css`

```css
:root {
  --bg: #f4f6f8;
  --surface: #ffffff;
  --ink: #16202b;
  --muted: #5c6b7a;
  --rule: #d8e0e6;
  --pos: #14735a;   /* money in  */
  --neg: #b1241c;   /* money out */
  --radius: 8px;
}
```

**Check it works:** A page renders with your colours, and the layout has a header plus a content area

---

## 2.7 Verify the production build

**Why:** The dev server hides problems that only appear in a real build. Check now, not in Phase 12.

```bash
pnpm --filter @ledger/web build
pnpm --filter @ledger/web preview
```

**Check it works:** `dist/` is created and the preview server serves the app on all three routes
