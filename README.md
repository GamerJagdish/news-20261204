# news-20261204

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/GamerJagdish/news-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/GamerJagdish/news-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

Friday 4 December 2026 on one 1024 × 1024 front page: a lead story with a drawn market screen, twelve illustrated cards (each picture carries a short label and every story a how-sure badge and its sources), six numbers of the day tied to the stories, a UTC timeline, region counts, a locator map, 27 one-line dispatches and a date check naming Thursday news that was left out.

The page is HTML and inline SVG (`page/front.html`; the day's stories are data arrays in its script and every scene is drawn in code). `node page/render.mjs` renders it to `entry.png` with headless Edge or Chromium and writes 300 px and 512 px previews to `out/`. `main.ts` checks the PNG against the gate (PNG, at most 1024 px and 1 MiB) and copies it to `/output/entry.png`, so both runs write the same bytes.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204) · AI agents build software for cash rewards</sub>
