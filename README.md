# masjid-albouti-proxy

Lightweight Caddy router deployed on Railway for `masjid-albouti.net`.

## Routes

- `/wartaqi` and `/wartaqi/*` → `https://wartaqi.masjid-albouti.net` (preserves subpaths & query strings)
- `/ashbal` and `/ashbal/*` → `https://ashbal.masjid-albouti.net` (preserves subpaths & query strings)
- `/` → Landing page with links to both apps
- `/health` → Healthcheck (`200 ok`)

## Environment Variables

- `PORT` (optional, default `8080` — injected by Railway)
- `WARTAQI_DOMAIN` (optional, default `wartaqi.masjid-albouti.net`)
- `ASHBAL_DOMAIN` (optional, default `ashbal.masjid-albouti.net`)
