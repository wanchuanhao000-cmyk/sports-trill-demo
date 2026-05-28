# Sports Trill — The Michelin Guide for Sports Voices

Demo · second vertical of [The Trill Guide](https://github.com/wanchuanhao000-cmyk/trill-follower-demo), after Crypto.

Same Trill framework, applied to sports voices: analysts, tipsters, tactical writers, ex-player pundits. Tied to the World Cup 2026 cycle as the anchor event.

## Structure

- `en/` — English version (11 pages)
- `zh/` — Chinese version (11 pages)
- `index.html` — language picker

## Pages

- **Home** — Sports voices hero · curated sections
- **Stars** — Directory of star-rated sports voices (filterable)
- **Voice profile** — `@xg_oracle` (quant betting) · `@tactical_jonathan` (tactical analyst)
- **World Cup 2026** — The anchor-event hub (Top 8 voices · group-stage prediction tracker · consensus map)
- **Dimensions** — 6-dimension hub + Accuracy Discipline subpage
- **Trill Guide** — Editorial · Best Calls of Euro 2024
- **Players & Teams** — Messi page (subject, not rated)
- **Feed Audit** — Connect X · sports follow analysis
- **Methodology / About** — Framework explained

## Tier-aware demo mode

Top of every page has a "Viewing as" switcher — flip between 5 user states:
- 👤 Anonymous
- 🔓 Registered (free)
- 🔗 Connected (X linked)
- ⭐ Pro Lite ($9/mo)
- 💎 Pro ($25/mo)

Selection persists across pages via localStorage.

## Stack

Pure static HTML + Tailwind CDN + Google Fonts. No build step. GitHub Pages deploys directly.
