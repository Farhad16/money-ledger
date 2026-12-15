# Phase 1 — Monorepo Setup

**Duration:** 3 evenings · **Week 1–2** · **13 steps**

One repository holding the backend, the frontend, and the shared types both of them use. This shared package is the whole reason for a monorepo.

**Done when:** `pnpm lint`, `pnpm typecheck` and a commit hook all run from the repo root, `apps/api` can import a value from `packages/shared`, and every change reaches `main` through a pull request with a green CI check.

**Tools introduced:** pnpm workspaces, TypeScript, ESLint 9, Prettier, Husky, commitlint, GitHub Actions, branch protection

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
  "type": "module",
  "packageManager": "pnpm@10.12.4",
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

**Check it works:** `pnpm lint` fails with "eslint: command not found" — correct for now, you install it in step 1.7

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

**Learn this:** Create these four files yourself. `index.ts` goes inside `src/`, because `main`
points at `./src/index.ts`.

pnpm only treats a folder as a package once it has a `package.json` with a `name`, so
`apps/api` needs one too — otherwise the link fails with "No projects matched the filters".
`--workspace` downloads nothing: pnpm writes `"@ledger/shared": "workspace:*"` into the
api's `package.json` and puts a shortcut in `apps/api/node_modules`.

The shared `tsconfig.json` is what its `typecheck` script reads. Without it, `tsc --noEmit`
has no files to check, prints its help text and fails — and CI in 1.12 goes red.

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

export type AccountType = "asset" | "liability" | "income" | "expense" | "equity";
```

**File:** `packages/shared/tsconfig.json`

```json
{
  "extends": "../../tsconfig.base.json",
  "include": ["src"]
}
```

**File:** `apps/api/package.json` (step 3.1 adds the scripts)

```json
{
  "name": "@ledger/api",
  "private": true,
  "type": "module"
}
```

```bash
pnpm --filter @ledger/api add @ledger/shared --workspace
pnpm -r ls --depth -1
```

**Check it works:**

- `pnpm -r ls --depth -1` lists both `@ledger/api` and `@ledger/shared`
- `pnpm --filter @ledger/shared typecheck` passes with no errors
- In a throwaway `apps/api/src/index.ts`, `import { CURRENCY } from "@ledger/shared"` resolves
  with no red underline. Then delete the file: `rm apps/api/src/index.ts`. An unused import
  fails `pnpm lint` in 1.7, and step 3.2 writes the real api code.

**Read:** https://pnpm.io/workspaces#workspace-protocol-workspace

---

## 1.7 Add ESLint with the flat config

**Why:** A linter catches unused variables, floating promises, and accidental `any` before they ship.

**Learn this:** ESLint 9 and later use one `eslint.config.js` in the repo root — an array of
config objects, applied in order. Installing ESLint is not enough: without this file,
`pnpm lint` stops with "ESLint couldn't find an eslint.config.\* file".

- `typescript@^6` is pinned because typescript-eslint refuses TypeScript 7.
- `tsconfigRootDir: import.meta.dirname` tells typescript-eslint which folder this config
  belongs to. Without it, once `apps/web` has its own tsconfig, lint fails with "multiple
  candidate TSConfigRootDirs".
- `"type": "module"` on the root `package.json` tells Node the root `.js` files use
  `import`/`export`, which removes the `MODULE_TYPELESS_PACKAGE_JSON` warning.

```bash
# typescript@^6: typescript-eslint does not support TypeScript 7 yet
pnpm add -Dw eslint @eslint/js typescript@^6 typescript-eslint

# the config files at the root use import/export
npm pkg set type=module
```

**File:** `eslint.config.js` (repo root)

```js
import js from "@eslint/js";
import ts from "typescript-eslint";

export default [
  { ignores: ["**/dist/**", "**/coverage/**"] },
  js.configs.recommended,
  ...ts.configs.recommended,
  {
    languageOptions: {
      parserOptions: { tsconfigRootDir: import.meta.dirname },
    },
    rules: {
      "@typescript-eslint/no-unused-vars": ["error", { argsIgnorePattern: "^_" }],
      "no-console": "warn",
    },
  },
];
```

```bash
pnpm lint
```

**Check it works:** `pnpm lint` runs and reports zero errors, with no warning about module type

**Read:** https://eslint.org/docs/latest/use/configure/configuration-files

---

## 1.8 Add Prettier and an .editorconfig

**Why:** Stop thinking about formatting. One command, whole repo, always the same.

**Learn this:** ESLint checks code correctness. Prettier only handles layout. Keep them separate so they never argue.

All three files go in the **repo root**, next to the root `package.json`. One copy covers every
package, because Prettier and editors look upward from a file until they find one.

`.prettierignore` keeps Prettier off `pnpm-lock.yaml`. pnpm writes that file in its own style;
if Prettier reformats it, every `pnpm add` rewrites it back and each commit carries hundreds
of noise lines.

```bash
pnpm add -Dw prettier
```

**File:** `.prettierrc` (repo root)

```json
{
  "semi": true,
  "singleQuote": false,
  "trailingComma": "all",
  "printWidth": 100
}
```

**File:** `.editorconfig` (repo root)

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

**File:** `.prettierignore` (repo root)

```
pnpm-lock.yaml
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
```

**File:** `.husky/pre-commit` (replace what husky init wrote)

```sh
pnpm exec lint-staged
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
```

**File:** `commitlint.config.js` (repo root)

```js
export default { extends: ["@commitlint/config-conventional"] };
```

**File:** `.husky/commit-msg`

```sh
pnpm exec commitlint --edit "$1"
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

---

## 1.12 Run lint and typecheck on every pull request

**Why:** Teams set up CI on day one. Every later change is then checked by a machine, not your memory.

**Learn this:** A workflow is a YAML file in `.github/workflows/`. It runs on a fresh virtual machine that knows nothing, so every step must be explicit, including installing pnpm. The job name (`check`) is what branch protection will require in 1.13.

**File:** `.github/workflows/ci.yml`

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck
```

**Check it works:** The Actions tab on GitHub shows the `CI` run green for your push

**Read:** https://docs.github.com/en/actions/writing-workflows/quickstart

---

## 1.13 Protect main and work through pull requests

**Why:** From now on every change goes branch → pull request → green check → merge, the same way it works on a team.

**Learn this:** Even alone, a pull request forces a moment of review and records why a change exists. Branch names: `feat/accounts-list`, `fix/login-redirect`. The template below is your self-review checklist.

**Where:** GitHub → Settings → Branches → Add rule

```
Branch name pattern:    main

☑ Require a pull request before merging
☑ Require status checks to pass
    required checks:  check
☑ Do not allow bypassing the above settings
```

**File:** `.github/pull_request_template.md`

```markdown
## What and why

<!-- one or two lines; name the FR/BR ids -->

## Self-review

- [ ] I read my own diff, top to bottom
- [ ] Tests added or updated, and they pass
- [ ] No secrets, tokens or personal data in code or logs
- [ ] Docs or the learning log updated if something changed
```

**Check it works:**

- `git push origin main` is refused
- A pull request with an unused variable shows a red check and cannot be merged
- Fix it, the check turns green, and you can merge
