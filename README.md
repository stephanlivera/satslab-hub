# SatsLab hub (satslab.cc)

The public project menu at <https://satslab.cc>. It links to the live SatsLab projects, each on its own hostname:

- [powerlaw.satslab.cc](https://powerlaw.satslab.cc): Bitcoin Power Law dashboard
- [kids.satslab.cc](https://kids.satslab.cc): Tiny Tap Games
- [race.satslab.cc](https://race.satslab.cc): SatsLab Hill Climb

Plain static files: `index.html` (styles are inline), `favicon.svg` and `assets/`. There is no build step.

## Serving

On the Hetzner VPS, Caddy serves this site from `/var/www/satslab` (the `satslab.cc` block in `/etc/caddy/Caddyfile`; `www.satslab.cc` redirects to `satslab.cc`).

The first commit is an exact copy of the files that were live on 30 December 2026, from before this directory was under version control.

## Deploys

Nothing pulls this repo yet. The plan is to mirror the sibling sites ([satslab-race](https://github.com/stephanlivera/satslab-race), [tiny-tap-games](https://github.com/stephanlivera/tiny-tap-games)): a dedicated system user owns the checkout, and a systemd timer fast-forwards it from `origin/main` every 6 hours (ff-only, and it refuses a dirty tree or any branch other than `main`). Once that is set up, a push to `main` goes live within about 6 hours, or straight away if the pull service is started by hand.

Until then, changes to `/var/www/satslab` are made by hand on the server.

## Adding a project

Copy one `<a class="card">` block in `index.html`, change its link, image, kicker, title, description and hostname, add the image to `assets/`, and update the project count and hosts list in the header ticker.

## Local preview

```bash
python3 -m http.server 8080
# open http://localhost:8080/
```
