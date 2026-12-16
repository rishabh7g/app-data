# app-data

Static JSON data store published by Raspberry Pi backend services (`pi-data-hub`) and served over HTTPS via GitHub Pages for [`rishabh7g.github.io`](https://rishabh7g.github.io/).

## Live Base URL

`https://rishabh7g.github.io/app-data/`

## Layout

- `status/heartbeat.json` — Overall Raspberry Pi sync status and per-service health summaries.
- `predictions/` — Exported Kalshi & spot-price snapshots, market metadata, and accuracy scorecard (`health.json`, `markets.json`, `scorecard.json`, `markets/*.json`).
- `<future-app>/` — Additional namespaced JSON outputs as new services are added to `pi-data-hub`.
