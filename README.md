# I2C Device Directory

[![CI](https://github.com/romkey/I2C-Directory/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/romkey/I2C-Directory/actions/workflows/ci.yml?query=branch%3Amaster)
[![Docker build](https://github.com/romkey/I2C-Directory/actions/workflows/docker.yml/badge.svg?branch=master)](https://github.com/romkey/I2C-Directory/actions/workflows/docker.yml?query=branch%3Amaster)
[![Lint](https://github.com/romkey/I2C-Directory/actions/workflows/lint.yml/badge.svg?branch=master)](https://github.com/romkey/I2C-Directory/actions/workflows/lint.yml?query=branch%3Amaster)
![Ruby 4.0](https://img.shields.io/badge/Ruby-4.0-blue)
![Rails 8.1](https://img.shields.io/badge/Rails-8.1-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

The Internet I2C Device Directory ([i2cdevices.org](https://i2cdevices.org)) — a
searchable catalog of I2C/TwoWire devices and their bus addresses.

## Stack

- **Ruby** 4.0.10, **Rails** 8.1
- **PostgreSQL** 19, **Redis** 8
- **Sidekiq** 8 for background jobs (datasheet/driver suggestion scanners, mail)
- **Propshaft** asset pipeline with **cssbundling-rails** (Bootstrap 5.3 via Sass),
  **importmap-rails**, **Turbo** and **Stimulus**
- **Devise** for authentication, **pagy** for pagination
- Bootstrap Icons for iconography

## Local development

Everything runs in Docker. The compose files namespace their containers,
networks, and volumes so multiple stacks can coexist.

```bash
# Start the dev stack (Postgres, Redis, web, css watcher, Sidekiq)
docker compose -f docker-compose.dev.yml up

# App is served at http://localhost:3000
```

The `web` service builds CSS, runs `db:prepare`, and starts Puma. The `css`
service watches `app/assets/stylesheets` and rebuilds Bootstrap on change.

Copy `.env.example` to `.env` to provide optional configuration (mail, Google
Custom Search API keys for the suggestion jobs, etc.).

### Tests

```bash
docker compose -f docker-compose.test.yml run --rm test
```

### Linting (RuboCop, omakase style)

```bash
# Build the lint image once
docker compose -f docker-compose.lint.build.yml build

# Run RuboCop
docker compose -f docker-compose.lint.yml run --rm rubocop
```

You can also run RuboCop, Brakeman, and the tests with the bundled binstubs
(`bin/rubocop`, `bin/brakeman`, `bin/rails test`) inside any Ruby 4.0 environment.

## Production image

A multi-stage `Dockerfile` builds a slim, non-root production image with assets
precompiled:

```bash
docker build --target production -t i2c-directory:latest \
  --build-arg APP_VERSION="$(cat VERSION)" .
```

CI publishes the same image to `ghcr.io/romkey/i2c-directory`, so the server never
needs to build it.

## Running on your own server

The server needs Docker, a PostgreSQL database, a TLS-terminating reverse proxy,
and two files: `docker-compose.production.yml` and a `.env` next to it.
The compose file runs `web`, `sidekiq`, and `redis`.

```bash
# .env
DATABASE_URL=postgres://user:password@host.docker.internal:5432/i2capp_production
SECRET_KEY_BASE=   # generate with: openssl rand -hex 64
PORT=3000          # host port the reverse proxy forwards to
IMAGE_TAG=latest   # or a version / sha-xxxxxxx tag to pin or roll back
```

`host.docker.internal` reaches a PostgreSQL running on the Docker host itself. See
`.env.example` for the optional mail (Mailgun) and Google Custom Search settings.

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

Run the same two commands to deploy an update. `web` runs `db:prepare` on start, so
migrations are applied automatically.

If the GHCR package is private, first run `docker login ghcr.io` on the server with
a token that has the `read:packages` scope.

The proxy must forward the original `Host` header: the app only answers to
`i2cdevices.org` and its subdomains, and assumes TLS is handled in front of it.
`/up` is a health check that works with any host name.

### Moving the data from Heroku

Restore the database before starting the app for the first time:

```bash
heroku maintenance:on --app <app>
heroku pg:backups:capture --app <app>
heroku pg:backups:download --app <app>   # writes latest.dump
pg_restore --no-owner --no-acl -d "<new database URL>" latest.dump
```

Copy the mail and search API settings from `heroku config`. If mail uses Heroku's
Mailgun add-on, set up a Mailgun account of your own first, because the add-on's
credentials go away with the Heroku app.

## Continuous integration

GitHub Actions provides three workflows:

- `ci.yml` — Brakeman, bundler-audit, and the test suite (Postgres 19 + Redis 8)
- `lint.yml` — RuboCop
- `docker.yml` — builds the production image, boots it against Postgres and Redis
  as a smoke test, then pushes it to GHCR. Tags: `latest` on `master`/`main`,
  `staging` on `staging`, version tags on `v*`, and `sha-xxxxxxx` for every build.
  Pull requests are built and tested but not pushed.

## Deployment & versioning

See `.cursor/rules/deployment-rules.mdc`. In short: feature/fix branches target
`staging`; production is promoted via a `staging` → `main` PR. The canonical
version lives in `VERSION` and is exposed to the app as `APP_VERSION`.
