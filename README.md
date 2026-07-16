# stetsonblake.com

Personal homepage. Pure static HTML/CSS/JS, no build step, fonts bundled.

## Run

```
python3 -m http.server 8127
```

Then visit `http://localhost:8127` and `http://localhost:8127/friends/`.

## Structure

- `index.html` — homepage
- `friends/index.html` — [/friends](https://slashfriends.org) page; add entries to the `.list` block
- `assets/fonts/` — Archivo + IBM Plex Mono, bundled (same pairing as instantinstruments.com)

## Deploy — Cloudflare Pages

Either connect this repo in the Cloudflare dashboard (Pages → Create → connect
to Git, build command: none, output directory: `.`), or deploy directly with
Wrangler:

```
npx wrangler pages deploy .
```

`wrangler.toml` sets the project name and output directory.
