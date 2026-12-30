# SatsLab hub (satslab.cc)

The public project menu at <https://satslab.cc>. It links to the live SatsLab projects, each on its own hostname:

- [powerlaw.satslab.cc](https://powerlaw.satslab.cc): Bitcoin Power Law dashboard
- [kids.satslab.cc](https://kids.satslab.cc): Tiny Tap Games
- [race.satslab.cc](https://race.satslab.cc): SatsLab Hill Climb
- [hodl.satslab.cc](https://hodl.satslab.cc): HODL or Fold
- [mine.satslab.cc](https://mine.satslab.cc): Block Miner

Plain static files with no build step, no JavaScript and no requests to other origins.

| Path | What it is |
| --- | --- |
| `index.html` | The page: header, ticker, one commented block per project, footer |
| `style.css` | All styles. Colours and fonts are variables at the top |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Site icon, plus fallbacks for older browsers and iOS |
| `assets/project-*-720.webp`, `assets/project-*-1080.webp` | Card art in two sizes; the browser picks one |
| `assets/header-corridor.webp`, `assets/mark-bitcoin.webp` | Header background and coin |
| `assets/og-image.jpg` | 1200x630 picture shown in link previews |
| `assets/fonts/` | Self-hosted IBM Plex Sans (variable, 400 to 700) and IBM Plex Mono (500, 600), Latin subset, with their licence in `OFL.txt` |

The full-size original artwork (1280x720 JPEGs) is in the first commit, `ac464ca`.

The page works under a strict Content-Security-Policy (`default-src 'self'`, without `'unsafe-inline'`). To keep it that way, don't add inline `<style>` or `<script>` blocks, `style=""` attributes, or anything loaded from another site.

## Serving

On the Hetzner VPS, Caddy serves this site from `/var/www/satslab` (the `satslab.cc` block in `/etc/caddy/Caddyfile`; `www.satslab.cc` redirects to `satslab.cc`).

The first commit is an exact copy of the files that were live on 30 December 2026, from before this directory was under version control.

## Deploys

Nothing pulls this repo yet. The plan is to mirror the sibling sites ([satslab-race](https://github.com/stephanlivera/satslab-race), [tiny-tap-games](https://github.com/stephanlivera/tiny-tap-games)): a dedicated system user owns the checkout, and a systemd timer fast-forwards it from `origin/main` every 6 hours (ff-only, and it refuses a dirty tree or any branch other than `main`). Once that is set up, a push to `main` goes live within about 6 hours, or straight away if the pull service is started by hand.

Until then, changes to `/var/www/satslab` are made by hand on the server.

## Adding a project

1. Make the card art from a 16:9 image at least 1080 pixels wide (needs Python with Pillow):

   ```bash
   python3 - original.jpg newproject <<'EOF'
   import sys
   from PIL import Image
   source, name = sys.argv[1:]
   image = Image.open(source).convert("RGB")
   for width in (720, 1080):
       size = (width, width * 9 // 16)
       image.resize(size, Image.LANCZOS).save(f"assets/project-{name}-{width}.webp", quality=78, method=6)
   EOF
   ```

2. In `index.html`, copy one whole `<li class="card">` block with its `<!-- Project: ... -->` comment. Change the comment, the three image paths (`src` and both in `srcset`), kicker, title, link, description and hostname. Keep `alt=""` (the art is decorative) and, for any card but the first, `loading="lazy"`. If the subject sits at the left of the picture, add the class `card-art-left` so narrow layouts don't crop it out.
3. Update the project count and hosts list in the header ticker.
4. Update the descriptions in the `<head>` (`description`, `og:description`, `og:image:alt`) and the list at the top of this file.
5. `assets/og-image.jpg` shows the project cards, so replace it with a new 1200x630 image when the line-up changes.

## Local preview

```bash
python3 -m http.server 8080
# open http://localhost:8080/
```
