Scotch Eggs Website
===================

This is a small static website (single `index.html` plus images) ready to be deployed to Vercel or any static host.

How to push to GitHub (if you haven't already)

1. If you don't have a remote yet, create a new repo on GitHub (https://github.com/new) named `Scotch-Eggs-Website`.
2. In PowerShell, set the origin remote (replace with your repo URL if different):

   git remote add origin https://github.com/<your-username>/Scotch-Eggs-Website.git; git branch -M main; git push -u origin main

3. If `origin` already exists and points to the correct repo (you can check with `git remote -v`), simply push:

   git push -u origin main

Deploying to Vercel (recommended)

Option A — Import from GitHub (recommended):

- Go to https://vercel.com and sign in (GitHub account recommended).
- Click "New Project" → "Import Git Repository" and choose `Scotch-Eggs-Website`.
- Vercel auto-detects a static site. Leave defaults and click Deploy.

Option B — Deploy directly from your machine with the Vercel CLI:

1. Install Vercel CLI (requires Node.js):

   npm i -g vercel

2. From this project folder run:

   vercel --prod

Notes

- `index.html` is at the repository root which Vercel serves automatically for a static project.
- If you want clean URLs or single-page routing, see `vercel.json`.

Contact / Troubleshooting

If you run into authentication errors pushing to GitHub, make sure:

- You are logged in with a Git credential helper (Windows Credential Manager) or use a personal access token (PAT) as password for HTTPS.
- Or set up SSH keys and use an SSH remote URL: `git remote set-url origin git@github.com:<your-username>/Scotch-Eggs-Website.git`

If you'd like, I can attempt to push the repo for you (requires your GitHub credentials/CLI on your machine) or walk you through creating the GitHub repo from the web UI.
