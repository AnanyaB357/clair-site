# Clair — public website

Static site for the **Clair: Make Better Bets** iOS app (App Store support, privacy, and marketing pages).

This repo is **public** on purpose. The main app source stays in a separate private repo.

## App Store Connect URLs

| Field | URL |
|--------|-----|
| **Support URL** | https://ananyab357.github.io/clair-site/support.html |
| **Privacy Policy URL** | https://ananyab357.github.io/clair-site/privacy.html |
| **Marketing URL** (optional) | https://ananyab357.github.io/clair-site/ |
| **Copyright** | `2026 Ananya Balaji` |

## Enable GitHub Pages

1. Push this repo to GitHub as **public**
2. **Settings → Pages**
3. **Source:** Deploy from branch **`main`**, folder **`/ (root)`**
4. Save — site goes live in ~1–2 minutes

## Local preview

```bash
python3 -m http.server 8080
```

Open http://localhost:8080
