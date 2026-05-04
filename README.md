# Chandar Gonti — Personal Portfolio

A single-file portfolio website. No build step, no dependencies, no framework — just clean HTML/CSS/JS that loads instantly and looks like a senior engineer made it.

## Design

- **Aesthetic:** Precision atelier — editorial serif typography paired with technical mono captions on a deep warm-black background, with an amber accent and subtle grain texture.
- **Typography:** Fraunces (display serif), Manrope (body sans), JetBrains Mono (technical captions).
- **Signature touches:** Animated cursor-light effect, kinetic type reveal in hero, scroll-triggered fade-ins, asymmetric grid background.
- **Tested on:** Chrome, Safari, Firefox, mobile viewports.

## Deploy to GitHub Pages (free, 5 minutes)

This is the cleanest option — your site goes live at `https://chandar-gonti.github.io`.

### Step 1: Create a special repository

1. Go to https://github.com/new
2. Repository name: **exactly** `chandar-gonti.github.io` (must match your username)
3. Public
4. Don't add a README, .gitignore, or license
5. Create repository

### Step 2: Push the file

```powershell
mkdir C:\Software_Github\chandar-gonti.github.io
cd C:\Software_Github\chandar-gonti.github.io
```

Copy `index.html` from this folder into `C:\Software_Github\chandar-gonti.github.io\`.

```powershell
git init
git add .
git commit -m "Initial commit: portfolio site"
git branch -M main
git remote add origin https://github.com/chandar-gonti/chandar-gonti.github.io.git
git push -u origin main
```

### Step 3: Enable Pages

1. Go to your new repo → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / `(root)`
4. Save

Wait 1–2 minutes. Your site is live at **https://chandar-gonti.github.io**.

## Alternative deployments

### Vercel (recommended for custom domains)

1. Sign up at vercel.com with your GitHub account
2. Click "Add New Project" → import the repo
3. Click Deploy
4. Done — site is live at `chandar-gonti.vercel.app`. Custom domain takes 2 more clicks.

### Netlify

1. Drag the entire portfolio folder onto netlify.com/drop
2. Done. Get a free `*.netlify.app` URL.

## Customization

All editable areas in `index.html`:

- **Hero tagline** — search for `building <em>distributed systems`
- **Project descriptions** — search for `<article class="project">`
- **Experience bullets** — search for `<ul class="exp-bullets">`
- **Stack categories** — search for `<div class="stack-grid`
- **Email & social** — search for `gontichandar995@gmail.com`

To change the accent color, edit `--accent` at the top of the `<style>` block. Try:
- `#a3e635` — electric green
- `#f43f5e` — rose
- `#06b6d4` — cyan
- `#f97316` — orange

## After deploying

Add the live URL to:
- **Resume header** (replace `github.com/chandar-gonti` with `chandar-gonti.github.io`)
- **LinkedIn → Contact info → Website**
- **GitHub profile → Edit profile → Add to website field**
- **Each repo's About section → Website field**

This turns your portfolio into the front door for every recruiter touchpoint.
