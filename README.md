# Problem Lab

A static design thinking workbook — vision, mission, keys to success, and the five stages (empathize → test), plus a whiteboard and worked examples.

## Live site

After you publish to GitHub Pages, your site will be at:

`https://<your-username>.github.io/<repo-name>/`

## Publish to GitHub Pages

### 1. Create a GitHub repository

On GitHub, create a **new empty repository** (e.g. `problem-lab`). Do not add a README or `.gitignore` on GitHub — this folder already has them.

### 2. Push this folder

In Terminal, from this directory:

```bash
cd /Users/saarahasad/Desktop/dt
git init
git add .
git commit -m "Initial commit — Problem Lab workbook"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Replace `<your-username>` and `<repo-name>` with your GitHub username and repository name.

### 3. Turn on GitHub Pages

1. Open the repo on GitHub → **Settings** → **Pages**
2. Under **Build and deployment**, set **Source** to **GitHub Actions** (not “Deploy from a branch”)
3. Push to `main` — the **Deploy to GitHub Pages** workflow runs automatically
4. Check **Actions** for the run; when it finishes, your URL appears under **Settings → Pages**

After a minute or two, the site is live at:

`https://<your-username>.github.io/<repo-name>/`

## What's included

| File | Purpose |
|------|---------|
| `index.html` | Main workbook (GitHub Pages entry point) |
| `find-the-right-problem.html` | Redirects to `index.html` (keeps old links working) |
| `whiteboard.html` | Sticky-note whiteboard |
| `examples.js` | Worked example data |
| `data/` | Example JSON files |
| `pixel-canvas.png` | Vision section image |

Everything is static HTML/JS — no build step required.

## Local preview

```bash
cd /Users/saarahasad/Desktop/dt
python3 -m http.server 8765
```

Then open [http://localhost:8765/](http://localhost:8765/)
