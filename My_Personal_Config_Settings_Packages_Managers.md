# 📦 Package Managers — Complete Reference Guide
> **Last Updated:** June 2025  
> **Covers:** npm · pnpm · Yarn · Bun  
> **Platforms:** Local · Render · Vercel · Netlify · Railway · Fly.io · Heroku · Cloudflare Pages · GitHub Actions

---

## 📚 Table of Contents

1. [What is a Package Manager?](#1-what-is-a-package-manager)
2. [Which Package Manager Should I Use?](#2-which-package-manager-should-i-use)
3. [How to Install Package Managers](#3-how-to-install-package-managers)
4. [Lock Files — What Are They?](#4-lock-files--what-are-they)
5. [Core Commands — Side by Side](#5-core-commands--side-by-side)
6. [Installing Packages](#6-installing-packages)
7. [Removing Packages](#7-removing-packages)
8. [Running Scripts](#8-running-scripts)
9. [Global vs Local Packages](#9-global-vs-local-packages)
10. [Production vs Dev Dependencies](#10-production-vs-dev-dependencies)
11. [Updating Packages](#11-updating-packages)
12. [Checking & Auditing Packages](#12-checking--auditing-packages)
13. [Executing One-Time Commands (npx / pnpm dlx)](#13-executing-one-time-commands-npx--pnpm-dlx)
14. [CI/CD — Frozen Lockfile Installs](#14-cicd--frozen-lockfile-installs)
15. [Project Type Commands](#15-project-type-commands)
    - React (Vite / CRA)
    - Next.js
    - Node.js / Express Backend
16. [Deployment Platforms](#16-deployment-platforms)
    - Render
    - Vercel
    - Netlify
    - Railway
    - Fly.io
    - Heroku
    - Cloudflare Pages
    - GitHub Actions (CI/CD)
17. [Common Mistakes & Fixes](#17-common-mistakes--fixes)
18. [Quick Cheat Sheet](#18-quick-cheat-sheet)

---

## 1. What is a Package Manager?

A **package manager** is a tool that helps you:
- **Install** libraries/tools your project needs (called **packages** or **dependencies**)
- **Remove** packages you no longer need
- **Update** packages to newer versions
- **Run scripts** like `start`, `build`, `dev`

Think of it like an app store for your code project.

---

## 2. Which Package Manager Should I Use?

| Manager | Best For | Speed | Disk Space |
|---------|----------|-------|------------|
| **npm** | Beginners, maximum compatibility | Slow | Uses more |
| **pnpm** | Any project, monorepos, production | Fast | Saves space (shared store) |
| **Yarn** | Teams using Yarn already, monorepos | Medium | Medium |
| **Bun** | Bleeding-edge speed, new projects | Fastest | Efficient |

> **My Recommendation:** Use **pnpm** for all projects. It's fast, saves disk space, and works exactly like npm but better.

---

## 3. How to Install Package Managers

You only do this **once on your computer**, not per project.

```bash
# Install pnpm (recommended)
npm install -g pnpm

# Install Yarn
npm install -g yarn

# Install Bun (Windows PowerShell)
powershell -c "irm bun.sh/install.ps1 | iex"

# npm comes pre-installed with Node.js — nothing to install
```

> **Note:** npm is already there when you install Node.js. You don't need to install it.

---

## 4. Lock Files — What Are They?

Every package manager creates a **lock file** automatically. This file saves the **exact version** of every package you installed. This is important — it makes sure everyone on your team (and every server) installs the same thing.

| Package Manager | Lock File Name |
|-----------------|----------------|
| npm | `package-lock.json` |
| pnpm | `pnpm-lock.yaml` |
| Yarn | `yarn.lock` |
| Bun | `bun.lockb` |

> **Always commit your lock file to Git.** Never delete it or add it to `.gitignore`.

> **The lock file also tells deployment platforms which package manager you are using.** Vercel, Netlify, Railway etc. will detect the lock file and use the right manager automatically.

---

## 5. Core Commands — Side by Side

| What You Want To Do | npm | pnpm | Yarn | Bun |
|---------------------|-----|------|------|-----|
| Start a new project | `npm init` | `pnpm init` | `yarn init` | `bun init` |
| Install everything from package.json | `npm install` | `pnpm install` | `yarn install` | `bun install` |
| Add a new package | `npm install express` | `pnpm add express` | `yarn add express` | `bun add express` |
| Add a dev-only package | `npm install -D nodemon` | `pnpm add -D nodemon` | `yarn add -D nodemon` | `bun add -d nodemon` |
| Remove a package | `npm uninstall express` | `pnpm remove express` | `yarn remove express` | `bun remove express` |
| Run a script | `npm run dev` | `pnpm run dev` or `pnpm dev` | `yarn dev` | `bun run dev` |
| Update all packages | `npm update` | `pnpm update` | `yarn upgrade` | `bun update` |
| List installed packages | `npm list` | `pnpm list` | `yarn list` | `bun pm ls` |
| Clear cache | `npm cache clean --force` | `pnpm store prune` | `yarn cache clean` | `bun pm cache rm` |

---

## 6. Installing Packages

### Install everything (after cloning a project or deleting node_modules)

```bash
# npm
npm install

# pnpm
pnpm install

# Yarn
yarn install

# Bun
bun install
```

> **When to use this:** Every time you clone someone's project, or if you deleted your `node_modules` folder. This reads `package.json` and reinstalls everything.

---

### Add a single package

```bash
# npm
npm install express

# pnpm
pnpm add express

# Yarn
yarn add express

# Bun
bun add express
```

---

### Add multiple packages at once

```bash
# npm
npm install express cors dotenv mongoose

# pnpm
pnpm add express cors dotenv mongoose

# Yarn
yarn add express cors dotenv mongoose

# Bun
bun add express cors dotenv mongoose
```

---

### Install only production packages (skip dev dependencies)

Useful when deploying a backend. No testing tools, no build tools — just what runs the app.

```bash
# npm
npm install --production
# OR
npm ci --omit=dev

# pnpm
pnpm install --prod

# Yarn
yarn install --production

# Bun
bun install --production
```

---

## 7. Removing Packages

```bash
# npm
npm uninstall express
npm uninstall -D nodemon        # remove from devDependencies

# pnpm
pnpm remove express
pnpm remove -D nodemon

# Yarn
yarn remove express

# Bun
bun remove express
```

---

## 8. Running Scripts

Scripts are defined in your `package.json` under the `"scripts"` section.

Example `package.json` scripts section:
```json
"scripts": {
  "dev": "nodemon index.js",
  "start": "node index.js",
  "build": "next build",
  "test": "jest"
}
```

### Running scripts by name

```bash
# npm — always needs "run" keyword (except start, test)
npm run dev
npm run build
npm start          # shortcut for npm run start
npm test           # shortcut for npm run test

# pnpm — "run" is optional
pnpm run dev
pnpm dev           # same thing, shorter
pnpm start
pnpm build

# Yarn — no "run" needed at all
yarn dev
yarn build
yarn start

# Bun — always use "run"
bun run dev
bun run build
bun run start
```

---

## 9. Global vs Local Packages

| Type | What It Means | When To Use It |
|------|---------------|----------------|
| **Local** | Installed inside your project's `node_modules` | For packages your code needs to run |
| **Global** | Installed on your whole computer | For CLI tools you use in the terminal anywhere |

### Installing globally

```bash
# npm
npm install -g nodemon
npm install -g pnpm
npm install -g vercel

# pnpm
pnpm add -g nodemon
pnpm add -g vercel

# Yarn
yarn global add nodemon

# Bun
bun add -g nodemon
```

### Removing a global package

```bash
# npm
npm uninstall -g nodemon

# pnpm
pnpm remove -g nodemon

# Yarn
yarn global remove nodemon

# Bun
bun remove -g nodemon
```

> **Rule of thumb:** If your code `require('express')` or `import express`, install it **locally**. If you just type a command in terminal like `nodemon` or `vercel`, install it **globally**.

---

## 10. Production vs Dev Dependencies

| Type | What It Means | Example Packages | How To Install |
|------|---------------|-----------------|----------------|
| **dependencies** | Needed to actually RUN your app | `express`, `react`, `mongoose` | `npm install express` |
| **devDependencies** | Needed only during development/building | `nodemon`, `jest`, `typescript`, `eslint` | `npm install -D nodemon` |

### What does `-D` mean?

`-D` is short for `--save-dev`. It puts the package inside `"devDependencies"` in your `package.json` instead of `"dependencies"`.

```bash
# These all do the same thing — install as dev dependency
npm install -D nodemon
npm install --save-dev nodemon

pnpm add -D nodemon

yarn add -D nodemon

bun add -d nodemon
```

---

## 11. Updating Packages

### Update all packages

```bash
# npm
npm update

# pnpm
pnpm update

# Yarn
yarn upgrade

# Bun
bun update
```

### Update a specific package

```bash
# npm
npm update express

# pnpm
pnpm update express

# Yarn
yarn upgrade express

# Bun
bun update express
```

### Update to the latest version (ignoring version range)

```bash
# npm
npm install express@latest

# pnpm
pnpm add express@latest

# Yarn
yarn add express@latest

# Bun
bun add express@latest
```

---

## 12. Checking & Auditing Packages

### Check for security issues in your packages

```bash
# npm
npm audit
npm audit fix          # auto-fix safe issues
npm audit fix --force  # fix everything (may break things)

# pnpm
pnpm audit
pnpm audit --fix

# Yarn
yarn audit

# Bun
bun audit
```

### See what's installed

```bash
# npm
npm list              # show all packages
npm list --depth=0    # show only top-level packages (cleaner)

# pnpm
pnpm list
pnpm list --depth=0

# Yarn
yarn list
yarn list --depth=0

# Bun
bun pm ls
```

### See info about a package

```bash
# npm
npm info express
npm info express version   # see latest version

# pnpm
pnpm info express

# Yarn
yarn info express
```

---

## 13. Executing One-Time Commands (npx / pnpm dlx)

Sometimes you want to run a tool **without installing it**. Use these:

| Manager | Command |
|---------|---------|
| npm | `npx` |
| pnpm | `pnpm dlx` |
| Yarn | `yarn dlx` |
| Bun | `bun x` |

### Real-world examples

```bash
# Create a new React (Vite) project
npx create-vite@latest my-app
pnpm dlx create-vite@latest my-app
yarn dlx create-vite@latest my-app
bun x create-vite@latest my-app

# Create a new Next.js project
npx create-next-app@latest my-app
pnpm dlx create-next-app@latest my-app

# Create a new Express app
npx express-generator my-app
```

---

## 14. CI/CD — Frozen Lockfile Installs

On servers and pipelines, you want to install **exactly** what's in the lock file — no upgrades, no surprises. Use these commands instead of plain `install`:

```bash
# npm — uses package-lock.json strictly
npm ci

# pnpm — uses pnpm-lock.yaml strictly
pnpm install --frozen-lockfile

# Yarn — uses yarn.lock strictly
yarn install --immutable

# Bun — uses bun.lockb strictly
bun install --frozen-lockfile
```

> **When to use:** Use these on Render, Vercel, Netlify, GitHub Actions — anywhere that's not your local computer.

---

## 15. Project Type Commands

### React App (Vite)

```bash
# Create project
pnpm dlx create-vite@latest my-react-app
cd my-react-app
pnpm install

# Local development
pnpm dev             # starts dev server at localhost:5173

# Build for production
pnpm build           # creates dist/ folder

# Preview the production build locally
pnpm preview
```

---

### React App (Create React App / CRA)

> **Note:** CRA is no longer maintained. Use Vite instead for new projects.

```bash
# Create project
npx create-react-app my-app
cd my-app
npm install

# Local development
npm start            # starts at localhost:3000

# Build for production
npm run build        # creates build/ folder
```

---

### Next.js App

```bash
# Create project
pnpm dlx create-next-app@latest my-next-app
cd my-next-app
pnpm install

# Local development
pnpm dev             # starts at localhost:3000

# Build for production
pnpm build

# Start production server (after build)
pnpm start

# Type check (if using TypeScript)
pnpm tsc --noEmit
```

---

### Node.js / Express Backend

```bash
# Create project folder and init
mkdir my-backend
cd my-backend
pnpm init            # creates package.json

# Install core packages
pnpm add express cors dotenv

# Install dev packages
pnpm add -D nodemon

# Run locally with auto-restart
pnpm dev             # if script: "dev": "nodemon index.js"
# OR
npx nodemon index.js

# Run in production
node index.js
# OR
pnpm start           # if script: "start": "node index.js"
```

Recommended `package.json` scripts for a backend:
```json
"scripts": {
  "dev": "nodemon index.js",
  "start": "node index.js"
}
```

---

## 16. Deployment Platforms

---

### 🔵 Render

Render is great for **Node.js backends** and **full-stack apps** (web services). It's also good for static React/Vite sites.

**Dashboard fields to fill:**
- **Build Command** — what runs to install + build your app
- **Start Command** — what runs to start your app

#### Node.js / Express Backend

| Field | npm | pnpm | Yarn |
|-------|-----|------|------|
| Build Command | `npm install` | `pnpm install` | `yarn install` |
| Start Command | `npm start` | `pnpm start` | `yarn start` |

#### React / Vite (Static Site on Render)

| Field | npm | pnpm | Yarn |
|-------|-----|------|------|
| Build Command | `npm install && npm run build` | `pnpm install && pnpm build` | `yarn install && yarn build` |
| Publish Directory | `dist` | `dist` | `dist` |

#### Next.js on Render (Full-stack Web Service)

| Field | npm | pnpm |
|-------|-----|------|
| Build Command | `npm install && npm run build` | `pnpm install && pnpm build` |
| Start Command | `npm start` | `pnpm start` |

> **Tip for Next.js standalone output:** Add `output: 'standalone'` to `next.config.js`. Then change Start Command to: `node .next/standalone/server.js`

> **Important:** Always set a `start` script in your `package.json`: `"start": "node index.js"` for backends.

> **Port binding:** Your app must listen on `process.env.PORT`, not a hardcoded port number.
> ```js
> const PORT = process.env.PORT || 3000;
> app.listen(PORT);
> ```

---

### 🟣 Vercel

Vercel is best for **React, Next.js, and Vite** projects. It's very easy to use — mostly automatic.

**How Vercel detects your package manager:**  
It looks at which lock file is in your project root.

| Lock File | Package Manager Used |
|-----------|---------------------|
| `package-lock.json` | npm |
| `pnpm-lock.yaml` | pnpm |
| `yarn.lock` | Yarn |
| `bun.lockb` | Bun |

#### Default Commands (Auto-detected by Vercel)

| Project Type | Build Command | Output Folder |
|--------------|---------------|---------------|
| React (Vite) | `vite build` | `dist` |
| Next.js | `next build` | `.next` |
| React (CRA) | `react-scripts build` | `build` |

#### Manual Override via `vercel.json`

If you need to force specific commands, create `vercel.json` in your root:

```json
{
  "installCommand": "pnpm install",
  "buildCommand": "pnpm run build"
}
```

#### Forcing a package manager version (Corepack)

Add to your Vercel project environment variables:
```
ENABLE_EXPERIMENTAL_COREPACK = 1
```

Then in `package.json`:
```json
"packageManager": "pnpm@9.0.0"
```

> **Note:** You **cannot** deploy a regular Express backend on Vercel. Vercel only supports **serverless functions** for backends. Use Render or Railway for full Express apps.

---

### 🟩 Netlify

Netlify is great for **static sites** — React (Vite/CRA), and can also handle **Next.js** via their adapter.

**How to configure:** Either in the Netlify dashboard under **Site configuration > Build & deploy**, or via a `netlify.toml` file.

#### Build Commands by Framework

| Framework | Build Command | Publish Directory |
|-----------|---------------|-------------------|
| React (Vite) | `npm run build` or `pnpm build` | `dist` |
| React (CRA) | `npm run build` or `pnpm build` | `build` |
| Next.js | `next build` or `npm run build` | `.next` |

#### Using `netlify.toml` (recommended for consistency)

Create this file in your project root:

```toml
[build]
  command = "pnpm install && pnpm build"
  publish = "dist"

[build.environment]
  NODE_VERSION = "20"
```

#### Fix for React Router (Client-side routing)

If your React app uses `react-router-dom` and you get 404 on page refresh, create this file:

**`public/_redirects`** (for Netlify):
```
/*  /index.html  200
```

#### pnpm on Netlify — Fix for import issues

If using pnpm with Next.js or Nuxt and you get import errors, add this environment variable in Netlify dashboard:
```
PNPM_FLAGS = --shamefully-hoist
```

---

### 🔴 Railway

Railway is the **easiest platform** for Node.js backends. It auto-detects almost everything.

**How Railway works:**
- It uses **Nixpacks** to look at your project automatically
- Detects your lock file → uses the right package manager
- Runs install automatically
- You just need a `start` script in `package.json`

#### What you need in `package.json`

```json
"scripts": {
  "start": "node index.js"
}
```

#### Manual Build/Start Override (Railway Dashboard)

| Field | What to put |
|-------|------------|
| Build Command | `pnpm install` (usually not needed) |
| Start Command | `pnpm start` or `node index.js` |

> **Important:** Your app must listen on `process.env.PORT`:
> ```js
> app.listen(process.env.PORT || 3000);
> ```

> **Prisma users:** Add `prisma generate` to your `postinstall` script so it runs automatically:
> ```json
> "postinstall": "prisma generate"
> ```

---

### 🟠 Fly.io

Fly.io is more advanced. It uses **Docker** to build and run your app.

**How Fly.io works:**
- Run `fly launch` in your project folder
- It auto-generates a `Dockerfile` for you
- You can edit the `Dockerfile` for custom setups

#### Basic `fly.toml` auto-generated values

```toml
[build]
  # Fly auto-detects

[http_service]
  internal_port = 8080     # or whatever port your app uses
  force_https = true
```

#### For pnpm in Dockerfile

If auto-generated Dockerfile uses npm but you want pnpm, edit it:

```dockerfile
FROM node:20-alpine
RUN corepack enable && corepack prepare pnpm@latest --activate
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm build
CMD ["pnpm", "start"]
```

---

### 🟤 Heroku

Heroku is a classic platform, still popular for production backends.

**How Heroku works:**
- Auto-detects package manager from lock file
- Runs `npm install` (or pnpm/yarn equivalent) automatically
- Then runs your `start` script

#### What you need in `package.json`

```json
"scripts": {
  "start": "node index.js"
},
"engines": {
  "node": "20.x"
}
```

> **Always specify `engines.node`** — this makes sure Heroku uses the right Node version.

#### Custom Build Steps in `package.json`

```json
"scripts": {
  "heroku-prebuild": "echo 'before install'",
  "build": "npm run compile",
  "heroku-postbuild": "npm run build",
  "start": "node index.js"
}
```

| Script Name | When It Runs |
|-------------|--------------|
| `heroku-prebuild` | Before `npm install` |
| `build` | After install |
| `heroku-postbuild` | After install, great for build steps |
| `start` | When Heroku starts your app |

#### Procfile (alternative to start script)

Create a file named `Procfile` (no extension) in your root:
```
web: node index.js
```

---

### ☁️ Cloudflare Pages

Cloudflare Pages is great for **static front-end** apps (React, Vite). It's free and fast because it runs on Cloudflare's global network.

#### Build Settings in Dashboard

| Framework | Build Command | Build Directory |
|-----------|---------------|-----------------|
| React (Vite) | `npm run build` or `pnpm build` | `dist` |
| Next.js (Static Export) | `next build` | `out` |
| Next.js (Full) | `npx @opennextjs/cloudflare` | `.worker-next` |

#### Using pnpm on Cloudflare Pages

Cloudflare auto-detects pnpm if `pnpm-lock.yaml` is in your repo. If not:

Set build command to:
```bash
pnpm install && pnpm run build
```

#### Node.js version

Set environment variable in Cloudflare dashboard:
```
NODE_VERSION = 20
```

> **Note:** Cloudflare Pages does NOT run a Node.js server — it only hosts static files and edge functions. For a full Express backend, use Render, Railway, or Fly.io.

---

### ⚙️ GitHub Actions (CI/CD Pipelines)

GitHub Actions lets you automate testing and deployment every time you push code.

#### npm Workflow

```yaml
name: CI

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci          # use ci, not install
      - run: npm run build
      - run: npm test
```

#### pnpm Workflow

```yaml
name: CI

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with:
          version: 10
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install --frozen-lockfile
      - run: pnpm run build
      - run: pnpm test
```

#### Bun Workflow

```yaml
name: CI

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
      - run: bun install
      - run: bun run build
      - run: bun test
```

---

## 17. Common Mistakes & Fixes

### ❌ node_modules deleted — app won't start
**Fix:** Just run `pnpm install` (or `npm install`). It reads `package.json` and installs everything back.

---

### ❌ Wrong package manager lock file in repo
If you have both `package-lock.json` AND `pnpm-lock.yaml`, platforms get confused.
**Fix:** Delete the wrong one. If using pnpm, delete `package-lock.json`. Keep only your lock file.

---

### ❌ App crashes on Render/Railway — "PORT already in use" or similar
**Fix:** Make sure your app listens on `process.env.PORT`:
```js
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Running on port ${PORT}`));
```

---

### ❌ 404 error on page refresh in React (Vercel/Netlify)
**Fix for Netlify:** Create `public/_redirects` file:
```
/*  /index.html  200
```
**Fix for Render Static Site:** Add a rewrite rule in Render Dashboard:
- Source: `/*`
- Destination: `/index.html`
- Action: `Rewrite`

---

### ❌ `pnpm: command not found` on deployment server
**Fix:** Make sure pnpm is installed globally on the server OR use `npm` as a fallback. On Render/Railway, your lock file should auto-trigger pnpm usage.

---

### ❌ Build works locally but fails on server — "module not found"
**Cause:** You installed something globally on your computer but not as a local dependency.
**Fix:** Install it locally: `pnpm add <package>` and push the updated `package.json`.

---

### ❌ Sensitive data in environment — `.env` file exposed
**Fix:** Make sure your `.gitignore` has:
```
node_modules/
.env
.env.local
.env.production
```
Then add your environment variables in the platform dashboard (Render, Vercel, Netlify etc.) — never put secrets in your code.

---

### ❌ Different Node.js version between local and server
**Fix:** Add this to your `package.json`:
```json
"engines": {
  "node": "20.x"
}
```
Or create a `.node-version` file in your root with just:
```
20
```

---

## 18. Quick Cheat Sheet

### Package Manager Commands At a Glance

```bash
# ─────────────────────────────────────────────────────────
# INSTALL EVERYTHING
npm install          |  pnpm install        |  yarn install   |  bun install

# ADD A PACKAGE
npm install axios    |  pnpm add axios      |  yarn add axios |  bun add axios

# ADD A DEV PACKAGE
npm install -D jest  |  pnpm add -D jest    |  yarn add -D jest | bun add -d jest

# REMOVE A PACKAGE
npm uninstall axios  |  pnpm remove axios   |  yarn remove axios | bun remove axios

# RUN A SCRIPT
npm run dev         |  pnpm dev            |  yarn dev       |  bun run dev
npm run build       |  pnpm build          |  yarn build     |  bun run build
npm start           |  pnpm start          |  yarn start     |  bun run start

# UPDATE PACKAGES
npm update          |  pnpm update         |  yarn upgrade   |  bun update

# INSTALL GLOBALLY
npm install -g X    |  pnpm add -g X       |  yarn global add X | bun add -g X

# REMOVE GLOBALLY
npm uninstall -g X  |  pnpm remove -g X    |  yarn global remove X | bun remove -g X

# RUN WITHOUT INSTALLING (one-time)
npx X               |  pnpm dlx X          |  yarn dlx X     |  bun x X

# CI/CD STRICT INSTALL (use on servers)
npm ci              |  pnpm install --frozen-lockfile  |  yarn install --immutable | bun install --frozen-lockfile

# CHECK FOR SECURITY ISSUES
npm audit           |  pnpm audit          |  yarn audit     |  bun audit

# CLEAN CACHE
npm cache clean --force | pnpm store prune | yarn cache clean | bun pm cache rm
# ─────────────────────────────────────────────────────────
```

---

### Platform Deployment Quick Reference

| Platform | Good For | Package Manager Detection | Key Setting |
|----------|----------|--------------------------|-------------|
| **Render** | Backend (Node/Express), Full-stack | Manual (set in dashboard) | Build Command + Start Command |
| **Vercel** | Frontend (React, Next.js, Vite) | Auto (reads lock file) | `vercel.json` for overrides |
| **Netlify** | Frontend (React, Vite, Next.js) | Auto (reads lock file) | `netlify.toml` for config |
| **Railway** | Backend (Node/Express) | Auto (Nixpacks + lock file) | Just add `start` script |
| **Fly.io** | Any (via Docker) | Via Dockerfile | Edit generated Dockerfile |
| **Heroku** | Backend (Node/Express) | Auto (reads lock file) | Add `engines.node` to package.json |
| **Cloudflare Pages** | Frontend static only | Auto (reads lock file) | Set `NODE_VERSION` env var |

---

### Lock Files Quick Reference

| File | Belongs To | Always Commit to Git? |
|------|------------|----------------------|
| `package-lock.json` | npm | ✅ Yes |
| `pnpm-lock.yaml` | pnpm | ✅ Yes |
| `yarn.lock` | Yarn | ✅ Yes |
| `bun.lockb` | Bun | ✅ Yes |
| `node_modules/` | All | ❌ No — always gitignore |
| `.env` | All | ❌ No — always gitignore |

---

*Built with research from official docs: npmjs.com · pnpm.io · yarnpkg.com · bun.sh · render.com · vercel.com · netlify.com · railway.app · fly.io · heroku.com · pages.cloudflare.com*
