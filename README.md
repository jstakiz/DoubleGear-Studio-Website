# Double Gear Studio · Website

Static website for Double Gear Studio and its first game, **BOT WAR**. Plain HTML/CSS/JS, no build step, bilingual (English default, Vietnamese toggle).

## Structure
- `index.html`: the whole one-page site (Studio, BOT WAR, Characters, Bosses, Arenas, Lab, Contact). Every visible string is a pair of `<span lang="en">` / `<span lang="vi">`.
- `assets/css/style.css`, `assets/css/fonts.css`: styles; fonts are self-hosted (VT323-BotWar from the game, Be Vietnam Pro, SIL OFL).
- `assets/js/main.js`: language switch (saved in `localStorage`), mobile menu, reveal-on-scroll.
- `assets/img/`: art copied from the BOT WAR Unity project (studio logo, game logo, character/boss portraits, arena previews).
- `assets/video/neon-rain.mp4`: hero background, converted from the marketing GIF.
- `botwar/privacy.html`, `botwar/terms.html`: copies of the Google Play privacy policy and terms from the game repo.

## Sources
- Text: BOT WAR store listing draft, character bios and bestiary (`Content.cs`, `Bestiary.cs`), arena lore, English localization (`en.txt`).
- Lab numbers: BOT WAR data-analysis project, build 1.12.16 (55,200 simulated battles, 26 experiments). Simulation only, not real-player data.

## Run locally
```bash
python3 -m http.server 8000
```

## Deploy
Works as-is on GitHub Pages (Settings → Pages → deploy from branch, root folder). `.nojekyll` is included.
