Deploy this project to GitHub Pages. Follow these steps exactly:

## Pre-flight checks
1. Read `package.json` to confirm `gh-pages` is in devDependencies
2. Read `vite.config.ts` to confirm the `base` path matches the target repo name (e.g. `base: '/REPO_NAME/'`)
3. Run `git config --global user.name` to get the GitHub username
4. Derive the GitHub Pages URL: `https://USERNAME.github.io/REPO_NAME/`

## Deployment steps

### Step 1 — Add deploy scripts to package.json
Add these two scripts to the `scripts` section of `package.json`:
```json
"predeploy": "npm run build",
"deploy": "gh-pages -d build"
```

### Step 2 — Initialize git repo (if needed)
```bash
git init
git add .
git commit -m "Initial commit"
```

### Step 3 — Create GitHub repo and push
Use the GitHub CLI (`gh`) or git remote commands:
```bash
gh repo create REPO_NAME --public --source=. --remote=origin --push
```
Or manually:
```bash
git remote add origin https://github.com/USERNAME/REPO_NAME.git
git branch -M main
git push -u origin main
```

### Step 4 — Deploy to GitHub Pages
```bash
npm run deploy
```
This builds the project and pushes the `build/` folder to the `gh-pages` branch.

### Step 5 — Enable GitHub Pages in repo settings
If the `gh-pages` branch isn't auto-detected, go to:
`https://github.com/USERNAME/REPO_NAME/settings/pages`
Set Source → Deploy from branch → `gh-pages` → `/ (root)`

### Step 6 — Report the URL
After a successful deploy, report the live URL to the user:
`https://USERNAME.github.io/REPO_NAME/`

Note: GitHub Pages can take 1–2 minutes to propagate after the first deploy.
