# skyejen / generalist-tech

AI engineering portfolio: agents and AI tools I've built end to end. Part of [skyejen.github.io](https://skyejen.github.io) and live at **https://skyejen.github.io/generalist-tech/**.

## Local development

This site shares a design system with my other repos via the `sj-theme` git submodule.

```bash
git clone https://github.com/skyejen/generalist-tech.git
cd generalist-tech
git submodule update --init            # pull in sj-theme
pip install "mkdocs-material>=9.7,<10" "pymdown-extensions>=10,<11" "mkdocs-redirects>=1.2,<2"
mkdocs serve                           # http://127.0.0.1:8004
```

## Structure

- `docs/portfolio/` — AI builds and write-ups
- `docs/sj-theme/` — shared theme (git submodule)
- `overrides/` — theme customisations

Deploys automatically to GitHub Pages on push to `main` (see `.github/workflows/deploy.yml`).
