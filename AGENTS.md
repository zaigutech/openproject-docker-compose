# AGENTS.md

This repo is a fork of the upstream OpenProject Compose setup; keep the diff against upstream small.

Stack-wide rules and the Git workflow live in [../AGENTS.md](../AGENTS.md); read it first.

- Fork-owned files: `docker-compose.override.yml`, `docker-compose.prod.yml`, `docs/`.
- Of upstream's files only `docker-compose.yml` is changed; what each Compose file holds and what was changed: [deploy](docs/operations/deploy.md). Avoid edits next to lines upstream bumps often, such as the hocuspocus image.
- Development and production both read secrets and machine settings from `.env`; never hardcode a dev secret to make a start without `.env` work.
