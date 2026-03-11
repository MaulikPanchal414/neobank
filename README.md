# NeoBank — Personal Finance Tracker

## Deploy to Vercel in 2 minutes

### Option A — Vercel Dashboard (easiest, no code)
1. Go to [vercel.com](https://vercel.com) → Sign up / Log in
2. Click **"Add New Project"**
3. Click **"Import Git Repository"** → or use **"Upload"** if you just have the folder
4. Select this folder → click **Deploy**
5. Done! You get a live URL like `https://neobank-yourname.vercel.app`

### Option B — Vercel CLI
```bash
npm install -g vercel
cd neobank-vercel
vercel
```
Follow the prompts → deployed in seconds.

### Option C — GitHub + Vercel (best for updates)
1. Push this folder to a GitHub repo
2. Go to vercel.com → Import that repo
3. Every `git push` auto-deploys 🚀

## Files
- `index.html` — the entire app (HTML + CSS + JS, zero dependencies)
- `vercel.json` — Vercel routing config
