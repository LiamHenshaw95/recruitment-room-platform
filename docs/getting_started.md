# Getting Started — A Beginner's Guide

Welcome to the **Recruitment Room Platform** 👋 — a community-built football analytics app made *by* the community, *for* the community.

This guide is for **everyone**, including people who have never written code or used GitHub before. By the end you'll have the app running on your own computer and you'll have made your first contribution.

There are **two tracks**:

- 🟢 **GUI track** — uses GitHub Desktop (point-and-click). Start here if you're new.
- ⚙️ **Command-line track** — uses the terminal. Pick this if you're already comfortable with a terminal.

You only need to follow **one** track. Do the same steps either way — just choose the version that suits you.

---

## What we're building

A [Streamlit](https://streamlit.io/) web app for scouting and comparing football players, using Wyscout data from Europe's top 5 leagues. It's live here: **https://recruitment-room.streamlit.app/** — every time code is merged, the live site updates automatically.

- **Repository (the code):** https://github.com/sahil-gidwani/recruitment-room-platform
- **Tasks to pick up:** https://github.com/sahil-gidwani/recruitment-room-platform/issues

---

## Key words (read this once)

| Word | What it means |
|------|---------------|
| **Repository / repo** | The folder of project files, stored on GitHub. |
| **Clone** | Make a copy of the repo on your own computer. |
| **Branch** | Your own safe workspace to make changes without affecting everyone else. |
| **Commit** | A saved snapshot of your changes, with a short note describing them. |
| **Push** | Upload your commits from your computer to GitHub. |
| **Pull Request (PR)** | A request to add your changes into the main project, so others can review them. |
| **Issue** | A task, bug, or idea listed on GitHub that someone can pick up. |

---

## Step 1 — Create a GitHub account

1. Go to https://github.com and sign up (it's free).
2. Send your GitHub username to a mentor so you can be added to the project.

---

## Step 2 — Install the tools

You need three things. Install all three.

### a) Python (the language the app is written in)
- Download from https://www.python.org/downloads/
- During install on **Windows**, tick **"Add Python to PATH"** — this matters.
- To check it worked, open a terminal (see note below) and type `python --version`. You should see a version number.

> **Where's the terminal?** Windows: search "Command Prompt" or "PowerShell". Mac: search "Terminal". You'll only need it briefly.

### b) VS Code (a free editor for viewing and changing files)
- Download from https://code.visualstudio.com/

### c) Git
- 🟢 **GUI track:** install **GitHub Desktop** from https://desktop.github.com/ (it includes Git). Sign in with your GitHub account.
- ⚙️ **Command-line track:** install **Git** from https://git-scm.com/downloads.

---

## Step 3 — Get the code onto your computer (clone)

### 🟢 GUI track (GitHub Desktop)
1. Open GitHub Desktop → **File → Clone repository**.
2. Find `sahil-gidwani/recruitment-room-platform` (or paste the repo URL).
3. Choose where to save it on your computer → **Clone**.

### ⚙️ Command-line track
```bash
git clone https://github.com/sahil-gidwani/recruitment-room-platform.git
cd recruitment-room-platform
```

---

## Step 4 — Run the app on your computer

Open the project folder in VS Code (**File → Open Folder**), then open a terminal inside VS Code (**Terminal → New Terminal**) and run:

```bash
# (Recommended) create an isolated environment so dependencies stay tidy
python -m venv .venv

# Activate it:
# Mac/Linux:
source .venv/bin/activate
# Windows:
.venv\Scripts\activate

# Install what the app needs
pip install -r requirements.txt

# Start the app
streamlit run streamlit_app.py
```

Your browser should open the app at `http://localhost:8501`. 🎉 That's the app running locally — changes you make to the code will show up here.

When you're done, press `Ctrl + C` in the terminal to stop it.

---

## Step 5 — Pick something to work on

1. Go to the [Issues page](https://github.com/sahil-gidwani/recruitment-room-platform/issues).
2. Look for labels like **`good first issue`** and **`help wanted`** — those are the friendliest starting points.
3. **Comment on the issue** to say you'd like to take it on, and wait for a thumbs-up before starting (so two people don't do the same work).

> 💡 **First-timer tip:** before tackling real code, try a tiny warm-up — fix a typo in the docs — just to walk through the whole process below once. A finished small PR beats a stuck big one.

---

## Step 6 — Make your change (the contribution workflow)

The golden rule: **never work directly on `main`.** Always make a branch first.

Branch naming (from the project's contribution guide):
- `feature/<name>` — for new features, e.g. `feature/radar-chart`
- `bugfix/<name>` — for fixes, e.g. `bugfix/filter-error`
- `docs/<topic>` — for documentation, e.g. `docs/getting-started`

### 🟢 GUI track (GitHub Desktop)
1. In GitHub Desktop: **Current Branch → New Branch** → name it (e.g. `feature/player-table`) → create.
2. Edit files in VS Code and save.
3. Back in GitHub Desktop you'll see your changes listed. Write a short **summary** at the bottom left → click **Commit to `<your-branch>`**.
4. Click **Push origin** (top) to upload.
5. Click **Preview Pull Request → Create Pull Request**. This opens GitHub in your browser.

### ⚙️ Command-line track
```bash
git checkout main
git pull                          # get the latest version first
git checkout -b feature/player-table   # create + switch to your branch

# ... make your edits in VS Code, then:
git add .
git commit -m "Add clean player table"
git push -u origin feature/player-table
```
Then open the link Git prints, or go to the repo on GitHub and click **Compare & pull request**.

---

## Step 7 — Open your Pull Request

On GitHub, fill in the PR:
- A clear **title** and short description of what you changed.
- **Link the issue** you're solving (type `#` then the issue number, e.g. `Closes #3`).
- Add a **screenshot** if you changed anything visual — it makes review much faster.

Then a mentor reviews it. They may leave comments — that's normal and part of the process. Reply, make any requested tweaks, and once approved it gets merged… and goes **live on the app automatically**. 🚀

---

## Quick reference: the whole loop

```
Pick an issue → comment to claim it → make a branch →
make changes → run the app to check → commit → push →
open a PR → respond to review → merged → live!
```

---

## Stuck? That's fine.

- Re-read the relevant step — most issues are a missed click or a typo.
- Ask in the community channel. Everyone here started somewhere, and questions help us improve this guide.
- See also the project's [`docs/setup.md`](setup.md), [`docs/contribution_guide.md`](contribution_guide.md), [`docs/architecture.md`](architecture.md), and [`docs/roadmap.md`](roadmap.md).

Welcome aboard — we're glad you're building with us. ⚽
