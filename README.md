# Wood Athletic Co.

A one-page website for Wood Athletic Co., private one-to-one personal training. It's static HTML, CSS and JS
served by unprivileged nginx in Docker and published through the Cloudflare tunnel.

## Layout

- `frontend/index.html`: the page (hero, six programs, three-step method, client results, coaches,
  consultation form, closing footer).
- `frontend/assets/`: the design kit's CSS and JS the page loads, plus `assets/img/` (the photographs).
- `frontend/Dockerfile`, `nginx.conf`, `security-headers.conf`: the image. Only the files the page loads are
  copied in.
- `docker-compose.yml`: one service, `web`, container `rixus-frontend`, on the external `tunnel-net` network.
- `pipeline-run.sh` (git-ignored, kept on the server): the deploy.

## Run locally

```bash
docker network create tunnel-net        # once
docker compose up -d --build            # http://localhost:8090 (WEB_PORT in .env changes it)
```

Or open `frontend/index.html` through any static server, e.g. `python3 -m http.server -d frontend 8000`.

## Deploy

`./pipeline-run.sh` runs these steps in order:

1. Refuses to run with uncommitted changes (`ALLOW_DIRTY=1` overrides).
2. Pulls with `git-pull-project.sh`.
3. Builds the image while the current site stays up.
4. Removes **every container on the host**.
5. Starts `cloudflared` on `tunnel-net` with `TUNNEL_TOKEN`.
6. Starts this stack.
7. Waits until it is healthy, then requests `http://rixus-frontend:80` from inside `tunnel-net`.
8. Prunes dangling images and old build cache.

`TUNNEL_TOKEN` comes from the environment (e.g. `/etc/environment`), falling back to `TUNNEL_TOKEN=` in `.env`.

## Before launch

- **Consultation form:** it posts to `mailto:hello@woodathletic.example`, a placeholder. Set the form's
  `data-endpoint` to a form service URL (and add that host to `form-action` in `security-headers.conf`),
  or replace the address with the real inbox.
- **Photographs:** all are Unsplash stand-ins, credited in the footer. Replace them with the client's own
  photos of the coaches, clients and training space.
- **Canonical URL:** uncomment `<link rel="canonical">` in `index.html` once the domain is known.

## Security notes

- The container runs as uid 101, read-only, with every capability dropped and `no-new-privileges`. Memory,
  CPU and PIDs are capped.
- The port is published on `127.0.0.1` only. Public traffic arrives through the tunnel.
- The CSP allows scripts only from this origin plus the two inline head lines, pinned by SHA-256. If you edit
  those `<script>` lines in `index.html`, recompute the hashes in `security-headers.conf`.
- Fonts come from Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`). Nothing else is loaded from
  other origins.
- `.env` and `pipeline-run.sh` are git-ignored.
