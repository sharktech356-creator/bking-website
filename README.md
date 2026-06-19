# Bking — Landing Site

A single-page static intro site for the Bking AI trading agent. No build step, no framework — just `index.html` + `logo.png`.

## Preview locally
Double-click `index.html`, or open it in your browser. That's it.

## Deploy on Vercel (free)

### Option A — drag & drop (fastest)
1. Go to **https://vercel.com** and sign in (use GitHub).
2. Click **Add New… → Project → Deploy** and **drag this `website` folder** into the upload box.
3. Vercel detects it as a static site automatically. Click **Deploy**.
4. You get a live URL like `https://bking.vercel.app`.

### Option B — from GitHub (auto-updates)
1. Push this repo to GitHub (already done: `sharktech356-creator/bking`).
2. On Vercel: **Add New… → Project → Import** the `bking` repo.
3. Under **Root Directory**, click **Edit** and select **`website`**.
4. Framework preset: **Other** (it's plain HTML). Click **Deploy**.
5. Every future push auto-redeploys the site.

## Before you go live — fill in your real links
Search `index.html` for `TODO` and replace:
- **X / Twitter** — currently `https://x.com/` → your real agent handle once the account exists.
- (Optional) add a **Telegram** link in the footer.

GitHub and DoraHacks links are already correct.

## Custom domain (optional)
In Vercel → Project → **Settings → Domains**, add a domain you own (e.g. a cheap `.xyz` or `.ai`). Vercel handles HTTPS automatically.
