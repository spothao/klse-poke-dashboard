# KLSE Poke Dashboard (retired)

> **Retired on 3 Dec 2026.** The image-based screensaver dashboard (`screensaver.png`
> and the static pages below) is no longer updated. KenLee's Boox Poke 5 now uses the
> **HTTPS Poke Dashboard web page** at **https://poke-dashboard.spothao.workers.dev/**,
> served by a Cloudflare Worker from the private MoneyLens repo behind a weekly login
> code. The `Generate screensaver` workflow (`.github/workflows/pages.yml`) has been
> removed, and MoneyLens no longer pushes `screensaver.png` here. The files below are
> kept for history only; nothing in this repo is live data any more.

## What this repo used to be

A static, high-contrast e-ink dashboard for a Boox Poke 5 (6-inch, 1072×1448). It is split into one-screen pages so nothing scrolls.

Live site: https://spothao.github.io/klse-poke-dashboard/

| Page | URL |
| --- | --- |
| Overview | https://spothao.github.io/klse-poke-dashboard/ |
| Comparison (1/3) | https://spothao.github.io/klse-poke-dashboard/compare.html |
| Comparison (2/3) | https://spothao.github.io/klse-poke-dashboard/compare-2.html |
| Comparison (3/3) | https://spothao.github.io/klse-poke-dashboard/compare-3.html |
| MoneyLens holdings | https://spothao.github.io/klse-poke-dashboard/moneylens.html |
| Screener holdings | https://spothao.github.io/klse-poke-dashboard/screener.html |
| Watchlist (1/2) | https://spothao.github.io/klse-poke-dashboard/watchlist.html |
| Watchlist (2/2) | https://spothao.github.io/klse-poke-dashboard/watchlist-2.html |
| **Screensaver image** | https://spothao.github.io/klse-poke-dashboard/screensaver.png |

Each page has large Prev / Home / Next buttons, a Last updated line in MYT, and reloads every 15 minutes. No JavaScript is required. Tables that would overflow a Poke screen are split (for example `watchlist-2.html`).

Prices come from Yahoo Finance (`CODE.KL`); if Yahoo is unavailable, the generator uses the ledger’s last close and marks it with `*`.

## Rebuild

```bash
python3 build.py
python3 generate_screensaver.py   # produces screensaver.png (requires Pillow)
```

`build.py` reads `/workspace/papertrade/ledger.json`, `/workspace/papertrade-screener/ledger.json`, and `comparison.md` if present, then writes the HTML pages.

`generate_screensaver.py` produces a black-on-white `screensaver.png` suitable for the Poke 5. Termux can download it with:

```bash
curl -L -o /sdcard/Pictures/screensaver.png \
  https://raw.githubusercontent.com/spothao/klse-poke-dashboard/main/screensaver.png
```

To check that every page fits 360×480, 400×530, and 1072×1448 CSS pixels:

```bash
node measure_viewports.mjs index.html compare.html compare-2.html compare-3.html moneylens.html screener.html watchlist.html watchlist-2.html
```

To rebuild and push any change to the HTML pages:

```bash
./publish.sh
```

Do not commit credentials or ledger files.

`comparison.md` holds the Friday weekly write-up (plain paragraphs under a date heading). `build.py` renders it on the comparison summary page.

To publish after a rebuild when `gh` is not logged in, follow [README-publish.md](README-publish.md).
