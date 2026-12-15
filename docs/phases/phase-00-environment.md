# Phase 0 — Environment Setup

**Duration:** 2 evenings · **Week 1** · **9 steps**

Install every tool once, write down the versions, and get an empty repository on GitHub.

**Done when:** `node -v`, `pnpm -v`, `docker -v` and `git --version` all answer, and your empty repo is cloned on your machine.

**Tools introduced:** nvm, Node 22, pnpm, Docker, Git, Bruno

---

## 0.1 Install nvm and Node.js 22 LTS

**Why:** Different projects need different Node versions. nvm lets you switch instead of reinstalling.

**Learn this:** A version manager keeps one Node per project. LTS means Long Term Support — the stable line companies run in production.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
# close and reopen the terminal, then:
nvm install 22
nvm alias default 22
```

**Check it works:** `node -v` prints `v22.x.x`

**Read:** https://nodejs.org/en/download

---

## 0.2 Turn on pnpm through corepack

**Why:** pnpm is the package manager for this monorepo. corepack ships inside Node, so there is nothing extra to install globally.

**Learn this:** pnpm saves every package once on disk and links it into projects. It is faster than npm and it refuses to let you import a package you did not declare — which catches real bugs.

```bash
corepack enable
corepack prepare pnpm@latest --activate
```

**Check it works:** `pnpm -v` prints a version number

**Read:** https://pnpm.io/installation

---

## 0.3 Install Docker Desktop

**Why:** You will run PostgreSQL in Docker instead of installing it on your laptop. Delete the container, the database is gone cleanly.

**Learn this:** A container is an isolated mini-machine running one program. An image is the recipe; a container is a running copy of it.

```bash
# download Docker Desktop for your OS, install, start it, then:
docker run --rm hello-world
```

**Check it works:** You see `Hello from Docker!`

**Read:** https://docs.docker.com/get-started/

---

## 0.4 Set up VS Code

**Why:** These four extensions catch mistakes while you type instead of at runtime.

**Learn this:** Error Lens puts TypeScript and ESLint errors inline on the line itself. It changes how fast you learn a new language area.

```
dbaeumer.vscode-eslint
esbenp.prettier-vscode
usernamehw.errorlens
ms-azuretools.vscode-docker
```

**Check it works:** Open any `.ts` file, type `const x: number = "a"` and see the error appear inline

**Read:** https://code.visualstudio.com/docs/editor/extension-marketplace

---

## 0.5 Install an API client

**Why:** You need to call your API before a frontend exists. Bruno stores requests as files in your repo — free, offline, no account.

**Learn this:** An API client sends HTTP requests by hand so you can test an endpoint without writing UI code.

```
# download Bruno from usebruno.com
# later you will keep requests in ./api-collection/ inside the repo
```

**Check it works:** Bruno opens and you can send a GET to `https://example.com`

**Read:** https://www.usebruno.com/

---

## 0.6 Configure Git and add an SSH key to GitHub

**Why:** SSH means you push without typing a password every time.

**Learn this:** An SSH key is a pair of files: a private key that stays on your machine, and a public key you give GitHub. GitHub then recognises your machine.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main

ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub   # paste this into GitHub > Settings > SSH keys
```

**Check it works:** `ssh -T git@github.com` says "Hi &lt;username&gt;! You've successfully authenticated"

**Read:** https://docs.github.com/en/authentication/connecting-to-github-with-ssh

---

## 0.7 Create the repository and clone it

**Why:** Start from GitHub so the remote is already set and you never fight with `git remote add` later.

```bash
# on github.com: New repository > name: money-ledger > Private > Add a README
git clone git@github.com:<you>/money-ledger.git
cd money-ledger
```

**Check it works:** `git status` says "On branch main, nothing to commit"

**Read:** https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository

---

## 0.8 Write the versions into the README and commit

**Why:** In four months you will not remember which Node version this project was built on. Write it down on day one.

```bash
node -v && pnpm -v && docker -v && git --version
```

**File:** `README.md`

```markdown
# Money Ledger

Personal double-entry money tracker.

## Toolchain

| Tool   | Version |
| ------ | ------- |
| Node   | 22.x    |
| pnpm   | 10.x    |
| Docker | 27.x    |
```

Put the versions your machine printed into the table, then:

```bash
git add README.md
git commit -m "docs: record toolchain versions"
git push
```

**Check it works:** `git log` shows your first commit and `git push` succeeds

**Read:** https://www.conventionalcommits.org/

---

## 0.9 Start your learning log

**Why:** You forget what you only read. Writing it in your own words is what makes it stay.

**Learn this:** After every phase and every feature, write 3–5 lines: what you built, why it works, what surprised you. No copying from the docs — if you cannot explain it, go back to that step.

**File:** `docs/LEARNING-LOG.md`

```markdown
# Learning log

## Phase 0 — Environment (YYYY-MM-DD)

- Built:
- Why it works:
- Surprised me:
```

```bash
git add docs/LEARNING-LOG.md
git commit -m "docs: start the learning log"
git push
```

**Check it works:** The file is committed with your Phase 0 entry filled in
