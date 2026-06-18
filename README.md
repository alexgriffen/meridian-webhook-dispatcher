# meridian-webhook-dispatcher

> Part of the [Meridian](https://github.com/alexgriffen/meridian) billing & revenue platform — split out as its own repository.

Async delivery of customer-facing webhooks with retries and a dead-letter queue.

**Type:** service · **Owner:** @platform-api

## Depends on

Imports the following Meridian packages (cross-repo edges):

- [`@meridian/db`](https://github.com/alexgriffen/meridian-db)
- [`@meridian/otel`](https://github.com/alexgriffen/meridian-otel)
- [`@meridian/shared-types`](https://github.com/alexgriffen/meridian-shared-types)

## Development

This repository is consumed as a git submodule of the [`meridian`](https://github.com/alexgriffen/meridian) umbrella repo,
which provides the pnpm workspace, Postgres, migrations, and docker-compose to run it end to end:

```bash
git clone --recurse-submodules https://github.com/alexgriffen/meridian
cd meridian && docker compose up --build
```
