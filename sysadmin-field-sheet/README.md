# Senior Sysadmin Field Sheet

A single-page, mobile-friendly cheat sheet for senior hybrid (on-prem + cloud) systems administration:
AD DS, DNS/DHCP, Entra Connect, Entra ID + Microsoft Graph PowerShell, Conditional Access, SSO apps,
ADFS, PKI/AD CS, Microsoft 365, VMware, Azure Local, Dell, Rubrik, Zerto, Linux and Security/SOC.

No build step, no dependencies. It's plain HTML/CSS/JS (fonts load from Google Fonts).

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site |
| `netlify.toml` | Netlify settings: publish the repo root, no build, security headers |
| `README.md` | This file |

## 1. Put it on GitHub

**Option A: GitHub website (no command line)**
1. Go to https://github.com/new, name the repo (e.g. `sysadmin-field-sheet`), choose Public or Private, click **Create repository**.
2. On the new repo page click **uploading an existing file**, drag in `index.html`, `netlify.toml` and `README.md`, then **Commit changes**.

**Option B: command line**
```bash
cd sysadmin-field-sheet
git init
git add .
git commit -m "Initial commit: sysadmin field sheet"
git branch -M main
git remote add origin https://github.com/<your-username>/sysadmin-field-sheet.git
git push -u origin main
```

## 2. Host it on Netlify

1. Sign in at https://app.netlify.com (you can sign in with GitHub).
2. **Add new site** > **Import an existing project** > **GitHub**, authorize Netlify, pick the repo.
3. Leave **Build command** empty and **Publish directory** as `.` (netlify.toml already sets these). Click **Deploy**.
4. Your site goes live at `https://<random-name>.netlify.app`. Rename it under **Site configuration > Change site name**.

Every push to `main` redeploys automatically.

Quick alternative with no GitHub: drag the folder onto https://app.netlify.com/drop.

## Optional

- **Custom domain**: Netlify > Domain management > Add a domain. HTTPS is issued automatically.
- **Keep it private**: Netlify password protection needs a paid plan. A free option is keeping the URL unshared and adding
  `<meta name="robots" content="noindex">` in the `<head>` of `index.html` so search engines skip it.
- **Local preview**: open `index.html` in a browser, or run `python3 -m http.server 8080` in this folder.

## Editing

All content is in `index.html`. Each topic is a `<section class="band sec" id="...">` block; the top map and
the nav bar link to those ids. The filter box searches section text, so new sections are picked up automatically.
