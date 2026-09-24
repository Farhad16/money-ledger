# Phase 1 — Monorepo Setup

**Duration:** 3 evenings · **Week 1–2** · **11 steps**

One repository holding the backend, the frontend, and the shared types both of them use. This shared package is the whole reason for a monorepo.

**Done when:** `pnpm lint`, `pnpm typecheck` and a commit hook all run from the repo root, and `apps/api` can import a value from `packages/shared`.

**Tools introduced:** pnpm workspaces, TypeScript, ESLint 9, Prettier, Husky, commitlint

---

## 1.1 Add a .gitignore

**Why:** Never commit dependencies, build output, or secrets. Fixing this later means rewriting history.

**File:** `.gitignore`

```
node_modules/
dist/
coverage/
.env
.env.*
!.env.example
*.log
.DS_Store
```

**Check it works:** Create a fake `.env` file — `git status` must not list it

**Read:** https://git-scm.com/docs/gitignore

---

## 1.2 Declare the workspace

**Why:** This file tells pnpm which folders are separate packages inside one repository.

**Learn this:** A workspace is several packages in one repo. They can depend on each other by name without being published to npm.

**File:** `pnpm-workspace.yaml`

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

**Check it works:** `pnpm install` runs without an error (it will do nothing yet)

**Read:** https://pnpm.io/workspaces

---

## 1.3 Create the root package.json

**Why:** The root package is never published. It only holds shared dev tools and the scripts you run every day.

**Learn this:** `-r` means recursive: run this script in every workspace package that has it. `--filter` targets one package.

**File:** `package.json`

```json
{
  "name": "money-ledger",
  "private": true,
  "packageManager": "pnpm@10.0.0",
  "engines": { "node": ">=22" },
  "scripts": {
    "dev": "pnpm -r --parallel dev",
    "build": "pnpm -r build",
    "lint": "eslint .",
    "format": "prettier --write .",
    "typecheck": "pnpm -r typecheck",
    "test": "pnpm -r test"
  }
}
```

**Check it works:** `pnpm lint` fails with "eslint not found" — correct for now, you install it in step 1.7

**Read:** https://pnpm.io/filtering

---

## 1.4 Write the base TypeScript config

**Why:** Every package extends this one file. Strict mode is not optional for money code — it is what stops `undefined` reaching a calculation.

**Learn this:** `strict` turns on all the safety checks. `noUncheckedIndexedAccess` makes `arr[0]` possibly undefined, which is true and which TypeScript otherwise lies about.

**File:** `tsconfig.base.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022"],
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "declaration": true,
    "sourceMap": true
  }
}
```

**Check it works:** Nothing to run yet — the next steps extend this file

**Read:** https://www.typescriptlang.org/tsconfig

---

## 1.5 Create the three package folders

**Why:** `apps/` holds things you run. `packages/` holds things other packages import.

```bash
mkdir -p apps/api/src apps/web packages/shared/src
```

**Check it works:** The folder tree matches: `apps/api`, `apps/web`, `packages/shared`

---

## 1.6 Build the shared package and prove the link works

**Why:** This is the payoff of the monorepo. One definition of a type, used by backend and frontend, so they can never drift apart.

**Learn this:** `workspace:*` tells pnpm "use the copy in this repo", not a version from npm.

**File:** `packages/shared/package.json`

```json
{
  "name": "@ledger/shared",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "main": "./src/index.ts",
  "types": "./src/index.ts",
  "scripts": { "typecheck": "tsc --noEmit" }
}
```

**File:** `packages/shared/src/index.ts`

```ts
export const CURRENCY = "BDT" as const;

export type AccountType =
  | "asset"
  | "liability"
  | "income"
  | "expense"
  | "equity";
```

```bash
pnpm --filter @ledger/api add @ledger/shared --workspace
```

**Check it works:** In `apps/api/src/index.ts`, `import { CURRENCY } from "@ledger/shared"` resolves with no red underline

**Read:** https://pnpm.io/workspaces#workspace-protocol-workspace

---

## 1.7 Add ESLint 9 with the flat config

**Why:** A linter catches unused variables, floating promises, and accidental `any` before they ship.

**Learn this:** ESLint 9 uses one `eslint.config.js` at the root — an array of config objects, applied in order. No more `.eslintrc` files scattered around.

```bash
pnpm add -Dw eslint @eslint/js typescript typescript-eslint
```

**File:** `eslint.config.js`

```js
import js from "@eslint/js";
import ts from "typescript-eslint";

export default [
  { ignores: ["**/dist/**", "**/coverage/**"] },
  js.configs.recommended,
  ...ts.configs.recommended,
  {
    rules: {
      "@typescript-eslint/no-unused-vars": ["error", { argsIgnorePattern: "^_" }],
      "no-console": "warn"
    }
  }
];
```

**Check it works:** `pnpm lint` runs and reports zero errors

**Read:** https://eslint.org/docs/latest/use/configure/configuration-files

---

## 1.8 Add Prettier and an .editorconfig

**Why:** Stop thinking about formatting. One command, whole repo, always the same.

**Learn this:** ESLint checks code correctness. Prettier only handles layout. Keep them separate so they never argue.

```bash
pnpm add -Dw prettier
```

**File:** `.prettierrc`

```json
{
  "semi": true,
  "singleQuote": false,
  "trailingComma": "all",
  "printWidth": 100
}
```

**File:** `.editorconfig`

```ini
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
insert_final_newline = true
trim_trailing_whitespace = true
```

**Check it works:** `pnpm format` rewrites files and a second run changes nothing

**Read:** https://prettier.io/docs/en/options.html

---

## 1.9 Run lint and format automatically on commit

**Why:** A broken commit never reaches GitHub, so CI never wastes a run on a formatting mistake.

**Learn this:** A Git hook is a script Git runs at a moment in its lifecycle. Husky installs them; lint-staged runs tools only on the files you actually staged.

```bash
pnpm add -Dw husky lint-staged
pnpm exec husky init
echo 'pnpm exec lint-staged' > .husky/pre-commit
```

**File:** `package.json` (add this key)

```json
"lint-staged": {
  "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
  "*.{json,md,css,yaml,yml}": ["prettier --write"]
}
```

**Check it works:** Break the formatting in a file, stage it, commit — it gets fixed automatically

**Read:** https://typicode.github.io/husky/

---

## 1.10 Enforce commit message format

**Why:** Readable history. `feat(ledger): add transfer merge` tells you what a commit did six months later.

**Learn this:** Conventional commits are `type(scope): subject`. Types: feat, fix, refactor, test, chore, docs, ci, build.

```bash
pnpm add -Dw @commitlint/cli @commitlint/config-conventional
echo "export default { extends: ['@commitlint/config-conventional'] };" > commitlint.config.js
echo 'pnpm exec commitlint --edit "$1"' > .husky/commit-msg
```

**Check it works:** `git commit -m "stuff"` is rejected; `git commit -m "chore: set up tooling"` passes

**Read:** https://commitlint.js.org/

---

## 1.11 Push and confirm the repo is clean

**Why:** End every phase in a committed, pushed state. Half-finished tooling is the easiest thing to lose.

```bash
pnpm install
pnpm lint && pnpm format
git add -A
git commit -m "chore: set up monorepo tooling"
git push
```

**Check it works:** GitHub shows the folder tree, and `node_modules` is nowhere in it
