# AGENTS.md

## Project

TYPO3 development-environment template (infrastructure only). There is no TYPO3 source in this repo: `apps/` is gitignored and generated. `taskfiles/` is a git submodule (`koromerzhin/taskfiles`) — clone with `--recursive`.

## Prerequisites

- go-task (`task`), Node.js 24 (`.nvmrc`), Docker with Swarm initialized.
- `lampy` 6.1.1 checked out at `./lampy` (separate repo; CI fetches it).
- External Docker networks `proxylampy` and `serverlampy` (created by lampy).

## Setup

```sh
git clone --recursive git@github.com:hackariens/typo3.git
cd typo3
cp .env.example .env   # or: task env:init
npm install
```

## Run full stack (CI order)

```sh
task copysql
cd lampy && task exec && cd ..
task create:apps
task getpull-image
task getapacheconf   # extracts Apache conf from image into conf/apache2/ (gitignored)
task install-first    # composer install inside apps
task deploy
task waiting
```

`task exec` runs copysql + pull + getapacheconf + deploy + waiting but skips `create:apps`/`install-first` — only use once `apps/` exists.

## Lint

`task lint:all` = `lint:yml` + `lint:md` + `lint:action` + `lint:docker`.

- yml/md ignore `taskfiles,apps`; md also ignores `CHANGELOG.md`.
- `lint:action` requires `go` (installs actionlint).
- `lint:docker` runs `docker compose config` on `DOCKERCOMPOSEFILE` (default `docker-compose.yml`; this repo uses `docker-compose-lampy.yml` via `.env`).
- Run `npm install` first (npx `yaml-lint`, `markdownlint-cli`).

## Tests

Cypress e2e (`cypress/e2e/spec.cy.js`): `npx cypress run`. Requires deployed stack + `.env` (SERVERNAME). `cypress.config.js` injects `.env` into Cypress env. CI marks the step `continue-on-error: true`.

## Release

`release-it` requires branch `main`; `before:init` runs `git pull` + `task lint:all`. npm publish disabled.

## Git hooks

- `task hooks:install` activates `.githooks/` (pre-commit runs `task lint:all`; commit-msg enforces Conventional Commits).
- `npm install` also configures hooks via the `prepare` script.

## Gotchas

- Gitignored: `apps/`, `conf/apache2/`, `.env`, `node_modules/`.
- Node version mismatch possible: `.nvmrc` is 24; many locals have 22 — use nvm.
- DB init SQL `database_init/01_typo3.sql` is copied to `lampy/mariadb_init/` by `copysql`.
- DB creds in `docker-compose-lampy.yml`: user `typo3` / password `password`, db `typo3_bdd`.
- Don't edit the `taskfiles` submodule in place; bump it via git submodule.
