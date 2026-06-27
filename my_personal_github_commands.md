# Git Complete Guide — Daily Scenarios & Commands

---

## Section 1 — Key Words You Must Know

Before anything, understand these 5 words. Every command uses them.

| Word | What it means |
|---|---|
| **origin** | The nickname Git gives to your GitHub repo URL. When you type `origin`, Git knows exactly which repo online you are talking about. |
| **remote** | "Remote" means the online version of your repo (GitHub). "Local" means your own computer. |
| **-u** or **--set-upstream** | This creates a permanent link between your local branch and the GitHub branch. After using `-u` once, you can just type `git push` or `git pull` with no extra words. |
| **upstream** | The GitHub branch that your local branch is connected to. If your local `main` is linked to `origin/main`, then `origin/main` is your upstream. |
| **HEAD** | Points to the commit you are currently on. Think of it as "where you are right now" in your project history. |
| **branch** | A separate copy of your code where you can work without touching the main version. Like a parallel workspace. |

---

## Section 2 — Commit Message Rules

Every commit message must have a prefix so anyone reading it knows exactly what changed.

| Prefix | When to use | Example |
|---|---|---|
| `feat:` | Added something new | `feat: add user login page` |
| `fix:` | Fixed a bug | `fix: resolve login crash on mobile` |
| `docs:` | Changed README or comments | `docs: update setup instructions` |
| `style:` | Changed CSS/colors, no logic change | `style: change button color to blue` |
| `refactor:` | Cleaned up code, no new feature | `refactor: simplify database connection` |
| `chore:` | Updated packages, configs | `chore: update node version` |

```bash
# Template
git commit -m "prefix: short description of what you did"

# Examples
git commit -m "feat: add blood donor registration form"
git commit -m "fix: resolve OTP not sending on retry"
git commit -m "chore: update mongoose to v9"
```

---

## Section 3 — Always Check First (Before Starting Any Work)

Run these before you touch any code. These show you where you are.

```bash
# 1. Which GitHub repo is this connected to?
git remote -v

# 2. Which branch am I on right now?
git branch --show-current

# 3. Is my local branch connected to GitHub? (check for brackets)
git branch -vv

# 4. What files have I changed?
git status
```

**Reading `git branch -vv` results:**
- `[origin/main]` next to branch name = ✅ Connected. You can just type `git push`.
- No brackets = ❌ Not connected. You must use `git push -u origin BRANCH-NAME`.

---

## Section 4 — Scenarios

---

### Scenario 1 — New Personal Project (GitHub First — Recommended)

Use this when starting a brand new project. Create on GitHub first, then bring it to your computer.

**Step 1: On GitHub website**
- Click New Repository
- Give it a name (e.g., `blood-donation-system`)
- Check "Add a README.md"
- Click Create Repository

**Step 2: On your computer**

```bash
# Template
cd YOUR-PROJECTS-FOLDER
git clone https://github.com/YOUR-USERNAME/REPO-NAME.git
cd REPO-NAME

# Real example
cd Desktop/Projects
git clone https://github.com/anza/blood-donation-system.git
cd blood-donation-system
```

**Step 3: Set up your project**

```bash
# For Node.js/Express
npm init -y

# For React (Vite)
npm create vite@latest . -- --template react
```

**Step 4: First push**

```bash
git add .
git commit -m "chore: initial project setup"
git push origin main
```

---

### Scenario 2 — New Personal Project (Local First — You Already Started Coding)

Use this when you already have a folder with code on your computer but no GitHub repo yet.

**Step 1: On GitHub website**
- Create New Repository
- Give it a name
- Do NOT check "Add a README" — keep it empty

**Step 2: On your computer inside your project folder**

```bash
# Template
git init
git add .
git commit -m "chore: initial project setup"
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git
git push -u origin main

# Real example
git init
git add .
git commit -m "chore: initial project setup"
git remote add origin https://github.com/anza/unity-drop.git
git push -u origin main
```

---

### Scenario 3 — Personal Project (Coming Back After Days or Weeks)

You worked on your project before. Now you are back to add new code.

```bash
# Step 1: Always go to main first and get the latest version
git checkout main
git pull origin main

# Step 2: Create a new branch for your task (never code on main)
git checkout -b feature/TASK-NAME

# Real example
git checkout -b feature/add-donor-search

# Step 3: Write your code in VS Code, then save it
git add .
git commit -m "feat: add donor search by blood group"

# Step 4: Push your branch to GitHub
git push -u origin feature/add-donor-search

# Step 5: Go back to main and pull after merging on GitHub
git checkout main
git pull origin main

# Step 6: Delete the branch you no longer need
git branch -d feature/add-donor-search
```

---

### Scenario 4 — Old Project, New GitHub URL (Changing Remote)

You have an old project. You want to push it to a different GitHub repo (new URL).

**First — always check where it is currently pointing:**

```bash
git remote -v
```

**Then update the remote:**

```bash
# Option A: Update the URL directly (one command)
# Template
git remote set-url origin https://github.com/YOUR-USERNAME/NEW-REPO-NAME.git

# Real example
git remote set-url origin https://github.com/anza/new-project-name.git


# Option B: Remove old and add new (two commands)
git remote remove origin
git remote add origin https://github.com/anza/new-project-name.git


# Confirm the change worked
git remote -v

# Now push
git push -u origin main
```

---

### Scenario 5 — Two Separate Repos Need to Merge (Local + GitHub Both Have Files)

You started a project on your computer. You also created a repo on GitHub with a README. Now you need to combine both without losing anything.

Use this command once. Only needed this one time per project.

```bash
git init
git remote add origin https://github.com/anza/unity-drop.git

# Pull GitHub data into local and allow them to merge
git pull origin main --allow-unrelated-histories

# Now push your local code to GitHub
git add .
git commit -m "chore: merge local and remote history"
git push origin main
```

---

### Scenario 6 — Freelance / Small Team (2–3 People)

You and one or two others are working on the same project. Everyone works on their own branch and pushes for review.

**Start of every work session:**

```bash
# 1. Always start from main and pull latest
git checkout main
git pull origin main

# 2. Create your own branch for this task
git checkout -b feature/YOUR-TASK-NAME

# Real example
git checkout -b feature/payment-integration
```

**During work:**

```bash
git add .
git commit -m "feat: add PayFast payment gateway"
```

**Before pushing — sync with what others pushed to main:**

```bash
# Come back to main, get latest changes
git checkout main
git pull origin main

# Go back to your branch and bring those changes in
git checkout feature/payment-integration
git merge main

# Fix any conflicts if they appear (explained in Section 5)
# Then push
git push -u origin feature/payment-integration
```

**On GitHub:**
- Go to your repo
- Click "Compare & pull request"
- Add a description and click "Create Pull Request"
- The other person reviews and merges it

**After your PR is merged:**

```bash
git checkout main
git pull origin main
git branch -d feature/payment-integration
```

---

### Scenario 7 — Company Team (Full Professional Workflow)

A team of developers. Everyone has assigned tasks. This is the standard flow used in software houses.

**Morning — start of day:**

```bash
git checkout main
git pull origin main
```

**Create your task branch:**

```bash
# Template
git checkout -b TYPE/TASK-DESCRIPTION

# Examples
git checkout -b feat/user-authentication
git checkout -b fix/mobile-menu-overlap
```

**Write code and commit regularly:**

```bash
git add .
git commit -m "feat: implement JWT-based authentication"

git add .
git commit -m "feat: add refresh token logic"
```

**Sync with team before pushing (important):**

```bash
git checkout main
git pull origin main
git checkout feat/user-authentication
git merge main
# Fix conflicts if any appear
```

**Push your branch:**

```bash
git push -u origin feat/user-authentication
```

**On GitHub:**
- Open a Pull Request (PR) to merge into `main`
- Describe what you did
- Wait for team lead to review and approve
- They merge it into `main`

**After merge:**

```bash
git checkout main
git pull origin main
git branch -d feat/user-authentication
git push origin --delete feat/user-authentication
```

---

## Section 5 — Branch Commands (All You Need)

```bash
# See all local branches
git branch

# See all branches (local + GitHub)
git branch -a

# Create a new branch
git checkout -b feature/new-thing

# Switch to an existing branch
git checkout main

# See which branch you are on
git branch --show-current

# Check if local branches are linked to GitHub
git branch -vv

# Link an existing local branch to GitHub (when not connected)
git push -u origin BRANCH-NAME

# Delete local branch (after it's merged)
git branch -d feature/done-task

# Delete branch on GitHub
git push origin --delete feature/done-task

# Rename current branch
git branch -M new-name
```

---

## Section 6 — Fixing Mistakes

---

### Accident 1 — Accidentally Pushed .env or node_modules to GitHub

You pushed a secret file or a heavy folder to GitHub by mistake.

```bash
# Step 1: Remove it from GitHub tracking but keep it on your computer
git rm -r --cached node_modules
git rm --cached .env

# If it's one specific file
git rm --cached src/config/secret.js

# Step 2: Make sure it's in .gitignore so it never happens again
# Open .gitignore and add:
# node_modules
# .env
# dist

# Step 3: Commit and push the fix
git add .gitignore
git commit -m "fix: remove sensitive files from git tracking"
git push origin main
```

---

### Accident 2 — Pushed dist or build folder to GitHub

```bash
git rm -r --cached dist
git rm -r --cached build
git commit -m "fix: remove compiled dist folder from tracking"
git push origin main
```

---

### Accident 3 — Your Local Code is Completely Broken (Nuclear Reset)

You want to throw away everything local and go back to exactly what is on GitHub.

⚠️ Warning: This permanently deletes all your local unsaved code. Use only when you are sure.

```bash
# Template
git reset --hard origin/BRANCH-NAME

# Real example
git reset --hard origin/main
```

---

### Accident 4 — Undo Changes You Have NOT Committed Yet

You typed some code, it broke everything, and you have not committed it yet. Just undo all of it.

```bash
# Undo all file changes (goes back to your last commit)
git restore .

# Undo changes in one specific file
git restore src/index.js
```

---

### Accident 5 — Undo Last Commit (Not Pushed Yet)

You made a commit but have not pushed it. You want to undo just that commit but keep the code.

```bash
# Undo last commit, keep code changes in your files
git reset --soft HEAD~1

# Undo last commit AND remove the code changes
git reset --hard HEAD~1
```

---

### Accident 6 — Merge Conflict

A conflict happens when you and someone else both changed the same line in the same file.

Git will show you this in the terminal:
```
CONFLICT (content): Merge conflict in src/app.js
```

**Step 1: Open the file that has the conflict. You will see this:**

```
<<<<<<< HEAD
your local code here
=======
code from GitHub here
>>>>>>> origin/main
```

**Step 2: Manually choose what to keep. Delete everything except the code you want. Remove the `<<<<<<<`, `=======`, and `>>>>>>>` lines.**

**Step 3: Save the file, then:**

```bash
git add .
git commit -m "fix: resolve merge conflict in app.js"
git push origin BRANCH-NAME
```

---

### Accident 7 — You Need to Save Work Temporarily (Switch Tasks Mid-Way)

You are in the middle of coding but need to quickly switch to another branch without committing half-done code.

```bash
# Save your current work temporarily
git stash

# Switch to the other branch and do your work
git checkout main
git pull origin main

# Come back to your branch
git checkout feature/your-task

# Restore your saved work
git stash pop
```

---

### Accident 8 — Local Branch Not Linked to GitHub Branch

You try to push and get an error saying no upstream is set.

```bash
# Fix: link your branch to GitHub and push at the same time
git push -u origin BRANCH-NAME

# Real example
git push -u origin feature/user-login

# After this one time, you can just type:
git push
```

---

### Accident 9 — master Branch, Need to Rename to main

Old projects or fresh `git init` sometimes creates a `master` branch. Rename it to `main`.

```bash
# 1. Rename local branch
git branch -M master main

# 2. Push new main to GitHub
git push -u origin main

# 3. On GitHub website: Settings → Branches → Set 'main' as default

# 4. Delete old master from GitHub
git push origin --delete master
```

---

### Accident 10 — Heavy Files Causing Push to Fail

Your push is rejected or timing out because files are too large.

```bash
# Step 1: Make sure .gitignore has node_modules, dist, .next, build, .env

# Step 2: Clear Git's memory of all tracked files
git rm -r --cached .

# Step 3: Re-add everything (Git now respects .gitignore properly)
git add .

# Step 4: Commit and push
git commit -m "fix: clean up heavy tracked files"
git push -u origin main
```

If push still fails due to network/size, increase Git's buffer:
```bash
git config --global http.postBuffer 524288000
git push -u origin main
```

---

## Section 7 — Checking and Inspecting

Commands to look at your code history and see differences.

```bash
# See your last commits (short and clean)
git log --oneline

# See exactly what changed in your files (before committing)
git diff

# See what you already staged (git add but not committed)
git diff --staged

# See all commits by one person
git log --author="anza"

# See everything that happened in this repo (history of all actions)
git reflog
```

---

## Section 8 — npm Package Commands

```bash
# Install exact versions from package-lock.json (always use in CI/CD)
npm ci

# Check for security issues (only in production packages)
npm audit --omit=dev

# See which packages are outdated
npm outdated

# Safely update packages (only patch + minor versions, no breaking changes)
npm update

# Check what version of a package is installed
npm ls react

# Generate a .gitignore for Node projects
npx gitignore node
```

**Version number guide:**

| Change | Example | Meaning | Safe to update? |
|---|---|---|---|
| Patch | 3.4.1 → 3.4.2 | Bug fix only | ✅ Always safe |
| Minor | 3.4.1 → 3.5.0 | New features added | 🟡 Usually safe |
| Major | 3.4.1 → 4.0.0 | Breaking changes | 🔴 Test before updating |

---

## Section 9 — Complete Quick Reference

```bash
# ── SETUP ──────────────────────────────────────────────────
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --global init.defaultBranch main

# ── START ──────────────────────────────────────────────────
git init                              # start git in a folder
git clone URL                         # download a repo from GitHub
git remote -v                         # check which GitHub repo is connected

# ── DAILY WORK ─────────────────────────────────────────────
git status                            # what changed?
git add .                             # stage everything
git add filename                      # stage one file
git commit -m "feat: your message"    # save with message
git push                              # push (after -u is set)
git push -u origin branch-name        # push + link branch to GitHub
git pull origin main                  # get latest from GitHub

# ── BRANCHES ───────────────────────────────────────────────
git branch                            # list local branches
git branch --show-current             # which branch am I on?
git branch -vv                        # are branches linked to GitHub?
git checkout main                     # switch to main
git checkout -b feature/name          # create + switch to new branch
git merge main                        # bring main changes into current branch
git branch -d branch-name             # delete local branch
git push origin --delete branch-name  # delete branch on GitHub

# ── UNDO ───────────────────────────────────────────────────
git restore .                         # undo all uncommitted changes
git reset --soft HEAD~1               # undo last commit, keep code
git reset --hard origin/main          # reset to GitHub state (nuclear)
git stash                             # save work temporarily
git stash pop                         # restore saved work

# ── INSPECT ────────────────────────────────────────────────
git log --oneline                     # short commit history
git diff                              # what changed in files?
git diff --staged                     # what is staged?
git reflog                            # full action history

# ── REMOTE ─────────────────────────────────────────────────
git remote add origin URL             # connect to GitHub
git remote set-url origin NEW-URL     # change GitHub URL
git remote remove origin              # disconnect from GitHub
git fetch origin                      # get info from GitHub without merging
git branch -u origin/main main        # link local main to GitHub main
```

---

## One Rule to Remember

```
main   = finished, clean code only. Never code directly here.
branch = your workspace. Always create a branch for each task.

Pull before you start. Push when you finish.
```