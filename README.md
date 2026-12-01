<!--
  Synthwave Sunset — Perspektif ızgara üstünde doğan güneş · her blok arası dalga, terminal yok

  Palette: bg #1a0b2e · ink #f7e8ff · accents #FF6B9D #FEC868 #C56CF0 #FF9E64

  No repository cards, contribution calendar, activity feed or contact row:
  GitHub renders every one of those outside this README already.
  The now-playing card uses theme=spotify-embed with mode=dark. `mode` is not in the
  service's documented parameter list but view.py reads it, and the embed template is
  the only one that branches on it — every other theme takes background_color instead,
  which this template hardcodes to white. It is the one way to get this shape without
  a white panel. bar_color does not reach the embed's progress bar; that stays Spotify
  green.

  The views counter is laobi rather than komarev: GitHub's camo proxy gets a hard 503
  from komarev.com on every request, so that badge only ever rendered as a broken
  image. laobi wants its colours URL-encoded with %23 — handed a bare hex it emits
  fill="1a0b2e", which is not a valid colour, and the badge silently falls back to black.

  The raster budget in validate_assets.py is deliberately kept even though no
  raster asset ships right now: the city GIF that prompted it is gone, but the
  ceiling is what stops the next unoptimised drop-in.

  The two stat cards are rendered nightly into cards/ by the workflow, not linked
  from a public github-readme-stats instance: those deployments have been paused
  or disabled one after another (the eight-theta mirror went 402 in 2026-12), and
  each time both cards went blank here. They are matched by aspect ratio, not by
  eye: the stats card renders at 467x195 and top-langs with card_width=395 at
  395x165, within 0.001 of the same ratio, so at equal display widths both render
  the same height and their top and bottom edges line up. disable_animations is
  on because the cards fade in from opacity 0 and carry no reduced-motion rule.

  Every animation rests in a readable state under prefers-reduced-motion and
  none uses <script>, which never runs inside the <img> GitHub renders these in.
-->

<img src="assets/header.svg" width="100%" alt="METEHAN ULUSOY">

<p align="center">
  <img src="assets/intro.svg" width="640" alt="">
</p>

<img src="assets/sep1.svg" width="100%" alt="">

<p align="center"><a href="https://open.spotify.com/user/hnvlh6g6uks1v2ipijfcfsbb9"><img width="460" src="https://spotify-github-profile.kittinanx.com/api/view?uid=hnvlh6g6uks1v2ipijfcfsbb9&cover_image=true&show_offline=false&interchange=false&theme=spotify-embed&mode=dark" alt="What I am listening to on Spotify right now"></a></p>

<img src="assets/sep1.svg" width="100%" alt="">

<p align="center">
  <img src="https://img.shields.io/badge/Python-1A0B2E?style=plastic&logo=python&logoColor=3776AB" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-1A0B2E?style=plastic&logo=typescript&logoColor=3178C6" alt="TypeScript">
  <img src="https://img.shields.io/badge/React-1A0B2E?style=plastic&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Next.js-1A0B2E?style=plastic&logo=nextdotjs&logoColor=FFFFFF" alt="Next.js">
  <img src="https://img.shields.io/badge/FastAPI-1A0B2E?style=plastic&logo=fastapi&logoColor=009688" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-1A0B2E?style=plastic&logo=postgresql&logoColor=4169E1" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Redis-1A0B2E?style=plastic&logo=redis&logoColor=DC382D" alt="Redis">
  <img src="https://img.shields.io/badge/Docker-1A0B2E?style=plastic&logo=docker&logoColor=2496ED" alt="Docker">
</p>

<img src="assets/sep1.svg" width="100%" alt="">

<p align="center">
  <img width="49.7%" src="cards/stats.svg" alt="Stars, commits, pull requests and issues">
  <img width="49.7%" src="cards/top-langs.svg" alt="Most used languages">
</p>

<p align="center"><img src="https://visitor-badge.laobi.icu/badge?page_id=metehanulusoy.metehanulusoy&left_text=PROFILE%20VIEWS&left_color=%231a0b2e&right_color=%23FF6B9D" alt="Profile views"></p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a0b2e,100:FF6B9D&height=120&section=footer&text=keep%20shipping&fontColor=ffffff&fontSize=24&animation=fadeIn" width="100%" alt="keep shipping">
