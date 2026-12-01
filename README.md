# GRiMMM Apps: support and privacy pages

Static site served by GitHub Pages (no build step, no Jekyll).

- `index.html`: GRiMMM Apps homepage (one card per game)
- `<game>/privacy/` and `<game>/support/`: each game's pages
- `app-ads.txt`: AdMob authorization; must stay at the site root
- `assets/style.css`: shared styling

## Adding a game (for example BLOOM)

1. Copy `stargaze/` to `bloom/` and update the text in `bloom/privacy/index.html` and `bloom/support/index.html`.
2. Add a card for it in `index.html`.
3. If it uses another ad network, add that network's line to `app-ads.txt`. One AdMob line covers every app in the same AdMob account.
