# hupfauer.one

Hugo + PaperMod, built and pushed to web-01 by GitHub Actions on every push to `main`.

## New post

    hugo new posts/<slug>.md

Edit, set `draft: false`, commit, push to `main`. Live within about a minute
(see the **deploy** run under Actions).

## Apps

Support and privacy pages for apps live under `/apps/`. Add an app by copying `data/apps/driftholm.yaml`
to `data/apps/<name>.yaml`; it gets `/apps/<name>/support/` and `/apps/<name>/privacy/`.

## Local preview

    hugo server -D

## Deployment

`.github/workflows/deploy.yml` builds with a pinned Hugo image (`HUGO_IMAGE`, digest-pinned)
and rsyncs `public/` to `blog@web-01.hupfauer.one` with `--delete`. It can also be run by hand
(Actions → deploy → Run workflow).

- Secrets `BLOG_DEPLOY_KEY` and `WEB01_KNOWN_HOSTS` live in the `production` environment,
  which only `main` may use. Pull requests never see them.
- On the server the key is forced to `rrsync -wo /srv/site`: it can only write into the site
  directory, nothing else. The server side (user `blog`, Caddy, redirects) is managed in the
  private repo `mhupfauer/web-01`.
- `--delete` removes files the build no longer produces. When you rename a post's slug, add a
  redirect for the old URL in web-01's `caddy/Caddyfile` (or a Hugo `aliases:` entry in the post).
- Files in `static/audio/` are deployed as-is; `*.script.txt` stays local (gitignored).
