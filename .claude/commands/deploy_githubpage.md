Deploy the current project to GitHub Pages. Follow these steps carefully:

## Step 0 — Create the GitHub repository (first time only)
If the remote repository does not yet exist on GitHub:
1. Go to https://github.com/new
2. Set **Repository name** to match the repo name in `package.json` / `vite.config.ts` base (e.g. `claude_code_treasure_game`)
3. Set visibility to **Public**
4. Leave all init options (README, .gitignore, license) **unchecked** — push an existing repo
5. Click **Create repository**
6. Confirm the remote is set: `git remote -v` should show the correct `origin` URL

## Step 1 — Verify prerequisites
- Confirm `gh-pages` is listed in devDependencies in `package.json`. If missing, run `npm install --save-dev gh-pages`.
- Confirm `vite.config.ts` has a `base` field set to `/<repo-name>/` (e.g. `base: '/claude_code_treasure_game/'`). If missing, add it.
- Confirm the `package.json` scripts contain a `predeploy` and `deploy` entry. If missing, add them (see Step 2).

## Step 2 — Add deploy scripts to package.json (if not present)
Edit `package.json` so the `scripts` block includes:
```json
"predeploy": "npm run build",
"deploy": "gh-pages -d build"
```

## Step 3 — Install dependencies
Run:
```bash
npm install
```

## Step 4 — Build & deploy
Run:
```bash
npm run deploy
```
This will:
1. Automatically run `npm run build` (predeploy) to produce the `build/` directory.
2. Push the `build/` directory to the `gh-pages` branch on the `origin` remote.

## Step 5 — Enable GitHub Pages (first time only)
If GitHub Pages has never been enabled for this repo:
1. Go to the GitHub repo → **Settings** → **Pages**.
2. Under **Source**, select **Deploy from a branch**.
3. Choose the `gh-pages` branch and `/ (root)`.
4. Click **Save**.

## Step 6 — Report the live URL
After deployment succeeds, report the live URL in the format:
```
https://<github-username>.github.io/<repo-name>/
```
For this project: `https://cool154320-crypto.github.io/claude_code_treasure_game/`

## Notes
- The `base` in `vite.config.ts` must exactly match `/<repo-name>/` or assets will 404.
- The build output directory must match the `gh-pages -d` flag (this project uses `build`).
- GitHub Pages can take 1–3 minutes to go live after the first deployment.
