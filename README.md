# Clumsy Horse Games

Small browser games published at clumsy.horse. Repo: github.com/clumsy-horse/clumsy-horse-games.

Each game lives in its own folder as a single self-contained `index.html` (no build step, no dependencies). Cloudflare Pages serves this repo as-is.

```
/                 index of games
/derive/          01 · Dérive
```

## Adding a game

1. Make a folder named for the game, with an `index.html` inside.
2. Add it to the list in the root `index.html`.
3. Push to `main`. Cloudflare Pages redeploys automatically.

## Embedding in WordPress

In a post, add a Custom HTML block:

```html
<iframe src="https://play.clumsy.horse/derive/" style="width:100%;height:900px;border:0" loading="lazy" title="Dérive"></iframe>
<p><a href="https://play.clumsy.horse/derive/">Play full screen →</a></p>
```

Games are served at play.clumsy.horse (Cloudflare Pages project `clumsy-horse-games`). The clumsy.horse homepage is a WordPress page (Divi blank template) embedding the current game.
