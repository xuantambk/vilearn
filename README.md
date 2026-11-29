# ViLearn — product site

Static product website for the ViLearn iPhone app, served by GitHub Pages at
**https://xuantambk.github.io/vilearn/**

| Page | Purpose |
|---|---|
| `index.html` | Product home page |
| `privacy.html` | Privacy Policy (App Store + Google OAuth branding) |
| `terms.html` | Terms of Use |
| `support.html` | Support / contact / account deletion |

Design follows the app's design system (Be Vietnam Pro, jade palette).
`assets/tokens.css` is generated in the app repo (`tools/gen_tokens.py`) — copy it over when tokens change.

Deploy: push to `main`; GitHub Pages serves the repository root (Settings → Pages → Deploy from branch → `main` / root).
